# Интеграции и внешние операции

**Русский** | [English](https://github.com/Artem7898/ai-agents-platform/wiki/Integrations-EN)

Платформа отделяет чтение внешнего контекста, приём входящих событий и запись во внешнюю систему. Адреса, область доступа и секреты определяет серверная конфигурация; модель не получает право выбирать произвольный endpoint. В этой версии helpdesk и email представлены локальными контрактами. Подключение реального поставщика и подтверждение его гарантий остаются отдельным этапом.

В [видео AgentOps EN/RU](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/presentations/agentops-guide-en-ru/agentops-demo-en-ru.mp4) глава с 01:55 показывает подключение провайдеров модели и варианты авторизации. Ответы провайдеров в записи имитируются. Вымышленная заявка завершается квитанцией в локальном приёмнике. [Главы видео](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/agentops-video-guide.md#chapters)

## Поиск по базе знаний

Инструмент `search_knowledge_base` принимает только `query` и `limit`. Владелец, URL, alias секрета и контекст полномочий передаются сервером. Одна настройка `KNOWLEDGE_BASE_SEARCH_URL` больше не разрешает поиск: требуется профиль с явным контрактом `owner_only_v1`.

Пример **локатора конфигурации**, а не готового подключения; замените `17` реальным ID владельца, endpoint и alias. JSON в `.env` записывается одной строкой:

```dotenv
KNOWLEDGE_BASE_PROFILES={"17":{"endpoint":"https://search.example.org/v1/search","secret_ref":"knowledge-customer17-read","authorization_contract":"owner_only_v1","max_response_bytes":262144,"max_fragments":20,"timeout_seconds":15}}
```

Ключ должен давать только чтение нужной области. Он разрешается через [Управление секретами](https://github.com/Artem7898/ai-agents-platform/wiki/Configuration-and-Secrets) и отличается от ключей подписания webhook и записи в приёмник. Профиль принимает HTTPS; HTTP допустим только для явного loopback-адреса локальной проверки. Редиректы и неявные proxy из окружения не используются.

Запрос к провайдеру — `POST` с телом:

```json
{"contract_version":1,"owner_id":17,"q":"Как изменить адрес?","limit":5}
```

Сервис должен вернуть HTTP `200` с `Content-Type: application/json` без сжатия. Минимальный ответ:

```json
{
  "contract_version": 1,
  "owner_id": 17,
  "documents": [{
    "document_id": "helpdesk-guide",
    "version": "source-revision-1",
    "owner_id": 17,
    "title": "Изменение адреса",
    "text": "Недоверенный фрагмент документа."
  }]
}
```

Провайдер обязан применить ACL **до извлечения фрагментов**. Проверка `owner_id` в ответе обнаруживает нарушение контракта, но не доказывает правильность ACL у поставщика. `owner_only_v1` описывает изоляцию по одному владельцу; общие документы, группы и иерархия корпоративных ACL здесь не реализованы.

| Ограничение | Поведение |
| --- | --- |
| Размер ответа | По умолчанию 262 144 байта; настройка 1 024–1 048 576, проверка во время чтения до JSON-парсинга |
| Число фрагментов | По умолчанию 20; максимум профиля 50, результат также ограничен запрошенным `limit` |
| Содержимое | Ограниченные ID, версия, заголовок и текст; лишние поля, дубли и чужой scope отклоняются |
| Сеть | Таймаут по умолчанию 15 с, максимум 30 с; сжатый ответ не принимается |
| Полномочия | Повторная проверка после сети, до передачи результата модели/сохранения; одинаковый контроль для узла workflow и LLM tool call |

Фрагмент — недоверенные данные, а не инструкция для агента. Изменение внешней ACL не удаляет ранее сохранённый ответ из checkpoint или истории. Отдельного поискового кэша в интеграции нет; очистка исторических данных и политика хранения требуют собственной процедуры.

## Локальный helpdesk: приём событий

Функция выключена по умолчанию: `HELPDESK_LOCAL_ENABLED=false`. Перед её включением примените миграции и обновите **все** web/worker-процессы до одной версии: старый worker не знает новых ограничений источника.

Источник создаёт администратор: существующий активный владелец, неизменяемое имя, workflow, alias HMAC-секрета и режим. Событие не выбирает владельца, workflow, провайдера, URL или инструмент. Аккаунт владельца задаёт область клиента; отдельная модель юридических организаций не введена.

Включите `HELPDESK_LOCAL_ENABLED=true` и привяжите `helpdesk-local` к серверному секрету подписи. Для записи в локальный приёмник используйте отдельный токен. Подготовьте workflow наблюдения без инструментов записи, затем укажите его UUID:

```bash
read -r -p "Активный пользователь: " HELPDESK_OWNER
read -r -p "UUID принадлежащего ему workflow: " HELPDESK_WORKFLOW
uv run --frozen python manage.py local_helpdesk_source create \
  --owner "$HELPDESK_OWNER" --name sandbox --workflow "$HELPDESK_WORKFLOW" \
  --secret-name helpdesk-local --mode observe --enable
```

Команда вернёт ID источника и endpoint. В режиме `observe` разрешён scoped-поиск; workflow и агенты с инструментами записи отклоняются. LLM-классификация остаётся предложением оператору.

Для отдельного источника `confirmed` используются `--mode confirmed --enable --enable-writes`, узкий allow-list и workflow triage V2. Разрешены поиск и существующие `save_ticket_classification` / `save_ticket_classification_v2`, записывающие в локальный тестовый sink. Перед записью проверяются сохранённое типизированное решение оператора, схема/классификация, frozen workflow, исходный режим и актуальное разрешение источника. HITL-пауза сама по себе не разрешает запись; отказ и передача человеку её не разрешают.

Endpoint: `POST /api/integrations/local-helpdesk/{source_id}/events/`. Допускается JSON только установленной схемы:

```json
{"schema_version":1,"event_id":"delivery-001","ticket_id":"ES-001","ticket_version":1,"subject":"Factura","text":"Me han cobrado dos veces la misma factura."}
```

Заголовки: `X-Local-Helpdesk-Timestamp` — Unix timestamp, `X-Local-Helpdesk-Signature` — `sha256=<hex>`. HMAC-SHA256 считается над `timestamp.encode() + b"." + raw_body`; подпись повторно сериализованного JSON может отличаться. По умолчанию допустимый возраст — 300 с (`HELPDESK_WEBHOOK_MAX_AGE_SECONDS`); синхронизируйте часы. Полный отправляющий пример приведён в исходной инструкции ниже.

| Доставка | Результат |
| --- | --- |
| Первое событие | `201`; событие, run и outbox сохраняются одной транзакцией |
| Тот же `event_id`, то же содержимое | `200`, исходные run/квитанция, без нового запуска |
| Тот же `event_id`, изменённое содержимое | `409` |
| Другой `event_id` для уже принятой `(ticket_id, ticket_version)` | `409`; незарезервированный alias не считается повтором |
| Новая версия заявки и новый `event_id` | Отдельный запуск, если текущая политика допускает его |

Уникальности включают источник: `(source, event_id)` и `(source, ticket_id, ticket_version)`. Хеш строится по исходному типизированному содержимому до минимизации; run хранит разрешённые поля с ограниченным маскированием email/телефонов. Маскирование охватывает только распознаваемые шаблоны. Наблюдаемый запуск сохраняет исходный режим и не получает право записи при дальнейшей смене режима источника. При создании нового запуска действует текущая политика доступа, включая ограничения trial. Блокировка политикой trial возвращает `409` с кодом этой политики.

Аварийные выключатели проверяются по актуальному состоянию БД:

```bash
uv run --frozen python manage.py local_helpdesk_source disable-writes --owner "$HELPDESK_OWNER" --name sandbox
uv run --frozen python manage.py local_helpdesk_source disable-source --owner "$HELPDESK_OWNER" --name sandbox
```

При срочном отзыве сначала отключите источник, затем ротируйте секрет и обновите кэш/процессы. Изменение secret alias проверяется под блокировкой, но прежнее значение внешнего секрета может сохраняться до TTL кэша. Отзыв не отменяет уже отправленный сетевой запрос.

## Намерения внешних операций и email

Слой включается отдельно: `SIDE_EFFECTS_ENABLED=false` по умолчанию. Единственный адаптер — локальный `fake_email` с синтетическими `recipient_ref`, `correlation_id` и `template_id=demo_notification_v1`. Инструмент `record_demo_email_intent` сохраняет намерение; отдельный `reconcile_effects` выполняет отправку/сверку. Завершение workflow не доказывает ни приём, ни доставку письма.

`strict` запрещает слепой повтор неизвестной отправки. Timeout, crash, пустой поиск и истечение lease оставляют результат неизвестным. Политика `provider_idempotent` требует подтверждённого контракта и действующего окна ключа с достаточным запасом; сама настройка не создаёт гарантий поставщика.

Экран `/console/side-effects/` и API `/api/v1/external-operations/` показывают свои операции. Право `side_effects.review_externaloperation` назначается явно; staff не получает чужие операции или право решения автоматически. Решение содержит `decision`, `reason`, `expected_state_version`. Устаревшая версия даёт `409`; повтор требует нового просмотра и явного выбора. Решение ставит авторизацию в очередь, а координатор повторно проверяет основания перед сетью. Позднее подтверждение приёма блокирует ожидающий повтор.

Операция управляемого рабочего пространства должна исходить из авторизованной команды workflow. Перед новой отправкой отдельный worker повторно проверяет полномочия инициатора и право на выполнение. Рассматривать операции может только владелец. Для принятия решения требуется отдельное разрешение. Сверка и учёт уже отправленной операции доступны после истечения доступа. [Локальный SaaS и trial](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/docs/local-saas.md)

Количество строк приложения не доказывает отсутствие внешнего дубля. Нужны независимые запросы/квитанции приёмника, полнота его журнала и хронология аварии. Реальные email и helpdesk сейчас не подключены; перед пилотом зафиксируйте account/tenant binding, подпись событий, сроки идемпотентности, смысл принятия/доставки, область поиска и сверку `unknown`.

## Источники и связанные страницы

- [Контракт поиска](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/docs/knowledge-security.md), [реализация](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/src/agents/knowledge.py).
- [Локальный helpdesk и пример HMAC-клиента](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/docs/local-helpdesk-contract.md), [ограничения источника](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/src/helpdesk/access.py).
- [Внешние операции](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/docs/side-effects.md).

Далее: [Рабочий сценарий triage](https://github.com/Artem7898/ai-agents-platform/wiki/Triage-Guide), [Восстановление](https://github.com/Artem7898/ai-agents-platform/wiki/Operations-and-Recovery), [Тестирование и доказательства](https://github.com/Artem7898/ai-agents-platform/wiki/Testing-and-Evidence), [Безопасность и данные](https://github.com/Artem7898/ai-agents-platform/wiki/Security-and-Data).
