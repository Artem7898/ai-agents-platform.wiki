# Безопасность, полномочия и жизненный цикл данных

**Русский** | [English](https://github.com/Artem7898/ai-agents-platform/wiki/Security-and-Data-EN)

Платформа сочетает аутентификацию, объектные проверки, ограничение выполнения и отдельные каналы хранения содержимого и диагностических metadata. Эти меры не устанавливают автоматически безопасность конкретного хостинга: TLS, MFA, сеть, ключи, backups и допуск клиентских данных проверяются на целевом стенде.

Связанные разделы: [конфигурация и секреты](https://github.com/Artem7898/ai-agents-platform/wiki/Configuration-and-Secrets), [API](https://github.com/Artem7898/ai-agents-platform/wiki/API-Reference), [эксплуатация](https://github.com/Artem7898/ai-agents-platform/wiki/Operations-and-Recovery) и [проверенные результаты](https://github.com/Artem7898/ai-agents-platform/wiki/Testing-and-Evidence).

## Сообщить об уязвимости

Отправьте приватное сообщение на русском или английском по контакту сопровождающего
из [политики безопасности](https://github.com/Artem7898/ai-agents-platform/blob/main/SECURITY.md).
Укажите коммит или digest образа, затронутый компонент, относящиеся к случаю
настройки и краткое описание последствий. Пока согласуется публикация, сохраняйте
детали в приватной переписке. Исключите учётные данные и данные клиентов.

## Идентичность и область доступа

| Поверхность | Идентичность и граница |
| --- | --- |
| Token API `/api/v1/`, `/api/v2/` | `Authorization: Token …`, активный Django-пользователь; ambient browser cookies не заменяют token |
| Browser console `/console/` | Django session, CSRF для изменяющих запросов; API-token и LLM-ключи не передаются JavaScript |
| Определения и обычные run views | Обычный пользователь ограничен владельцем; staff имеет административный доступ по правилам соответствующего API |
| Triage review | Владелец либо явное назначение и активное членство; staff shortcut отсутствует |
| Management commands | Доверенный административный хост с доступом к БД; `--owner`/`--operator` не являются удалённой аутентификацией |
| Локальный helpdesk ingress | Серверный source, HMAC исходных bytes, ограниченный возраст подписи; payload не выбирает owner, workflow или URL |

Успешная смена пароля в консоли отзывает действующий API-токен аккаунта и делает
остальные браузерные сеансы недействительными. Текущий сеанс сохраняется.
Для дальнейшего доступа API-клиенту нужен новый токен. [Аутентификация консоли](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/console.md#sign-in-and-permissions)

В явно включённом локальном пилоте новый пользователь создаётся неактивным
и ожидает активации. Локальное подтверждение может активировать только
подходящую ожидающую регистрацию. Снятие флага **Active** у действующего
пользователя в Django Admin отзывает выданные локальные токены подтверждения
и сброса пароля. Для отмены регистрации уже неактивного пользователя выберите
**Disable selected users and revoke local account tokens** в списке пользователей.
Старую неактивную учётную запись сначала проверьте и явно включите. Затем
пользователь может войти и запросить новый токен подтверждения. Успешный
локальный сброс пароля также отзывает существующие браузерные сеансы и API-токен.
[Администрирование локальных аккаунтов (EN)](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/local-saas.md)

Владелец уже принадлежащего пользователю Agent/Workflow не переносится обычным сохранением модели. Для исторических/imported изменений владельца чтение run дополнительно проверяет frozen billing owner. Идентификатор другого объекта нельзя считать полномочием на его чтение или изменение.

Каждый инструмент проверяется по frozen-узлу, текущему владельцу и активности учётной записи. Если узел связан с агентом, дополнительно проверяются его активность и обе allow-list: frozen и текущие `tool_ids`. Для server-owned `tool_exec` без агента разрешение задаёт точный `tool_id` frozen-узла, а не список агента. Проверяются и явный `tool_exec`, и предложенный моделью Tool Call. Перед LLM-резервированием и физическим dispatch выполняется свежая проверка полномочий executable-узла. Повторы транспорта проходят её заново.

Отзыв до отправки блокирует вызов. Он не отменяет запрос, уже пересёкший сетевую границу. Проверки, lease и fencing не дают универсальную гарантию exactly-once во внешнем сервисе.

## Ограничения входа и бюджета

| Параметр | Значение по умолчанию | Назначение |
| --- | --- | --- |
| `EXECUTION_MAX_BODY_BYTES` | `65536` | Предел command body и сериализованного JSON в сервисе |
| `EXECUTION_BODY_TIMEOUT_SECONDS` | `10` | Ограничение чтения ASGI-body до разбора/dispatch |
| `EXECUTION_RATE_LIMIT` | `60` | Принятые новые run за 60 секунд на владельца |
| `EXECUTION_MAX_PENDING_RUNS` | `100` | Сумма запусков владельца в состояниях `pending`, `running`, `waiting_human` и `waiting_access` |

Admission выполняется в транзакции создания run/outbox с PostgreSQL-блокировкой owner row: разные workflow одного клиента используют общий предел. Idempotent replay обрабатывается до нового admission. Лимиты принятых run не заменяют ingress-защиту от неаутентифицированного flood и отдельные [LLM-квоты](https://github.com/Artem7898/ai-agents-platform/wiki/Billing-and-Quotas). Для WSGI deadline чтения задаёт сервер.

Операторы могут отзывать инструменты через `TOOL_DISABLED_OWNER_IDS` / `TOOL_DISABLED_IDS`. Локальный helpdesk дополнительно имеет текущие source/write-флаги. Эти значения задаёт сервер; модель не выбирает их в аргументах.

## SQL и PostgreSQL

Значения пользовательских фильтров проходят через ORM как данные. Параметризация SQL и проверка доступности строки решают разные задачи и проверяются разными сценариями. Публичные поля и операторы должны соответствовать фиксированным серверным контрактам.

CI запускает `scripts/audit_sql.py src config`: AST gate отслеживает `raw`, `RawSQL`, `extra`, cursor calls и ряд aliases, отклоняет динамический SQL и непараметризованные placeholders. Статический gate не доказывает отсутствие всех SQL-инъекций и не заменяет review динамических импортов/вспомогательных функций.

Для установки предусмотрены отдельные migration/runtime-роли и read-only отчёт о правах. Runtime не должен быть superuser, владельцем схем/таблиц или иметь DDL/эскалацию. На свежей изолированной PostgreSQL выполнены CRUD/sequence и отрицательные DDL-тесты; действительные права целевой установки проверяются отдельно.

```bash
uv run --frozen python manage.py deployment_security_report \
  --process-label web --fail-on-unsafe-role
```

Повторите команду в окружении worker с его учётными данными приложения.
В готовом образе выполняйте эти management-команды напрямую через
`python manage.py`. PID относится к самой команде, а `--process-label` задаёт
оператор. Фактические версии web и worker проверяет контейнерный smoke-тест.
[Роли БД](https://github.com/Artem7898/ai-agents-platform/blob/main/deploy/postgres/README.md) · [Эксплуатация](https://github.com/Artem7898/ai-agents-platform/wiki/Operations-and-Recovery)

## Содержимое и диагностика

| Хранилище/канал | Что в нём допускается |
| --- | --- |
| Run/checkpoint/frozen snapshots | Рабочее содержимое, необходимое для восстановления; доступ по правам владельца/ресурса |
| Owner-authorized event API | Рабочие события и разрешённые snapshots; это не обезличенный operational export |
| Diagnostic logging | Зарегистрированный event code, непрозрачные IDs, known states, trace/span IDs, ограниченные счётчики |
| Metadata-only export | IDs, статус, event type/sequence и timestamps без ticket/prompt/body/context |
| Квитанции/deduplication identity | Стабильная идентичность операции и подтверждение первого результата, сохраняемые по отдельной политике |

Положительный список logging исключает произвольный текст, headers, exception messages, traceback locals и неизвестные поля. LLM/tool spans не добавляют automatic exception body; ошибка LLM сохраняет статус без описания. Tracing выключен по умолчанию. Внешний collector или независимо установленный auto-instrumentation agent требует собственного аудита настроек захвата.

Новый V2 triage и локальный ingress сохраняют только bounded `ticket_id`, `subject`, `text`, маскируя распознанные email/телефонные шаблоны до создания run. Regex не является полным DLP: имена, адреса, специальные идентификаторы и секреты требуют клиентской политики. Старые V1 и произвольные пользовательские prompts автоматически не переписываются.

## Диагностический экспорт

Команда создаёт новый файл и не перезаписывает существующий. На POSIX используются права `0600`; права файлов Windows задаются механизмами ОС.

```bash
read -r -p 'UUID существующего run: ' DIAGNOSTIC_RUN_ID
read -r -p 'Путь нового диагностического JSON: ' DIAGNOSTIC_OUTPUT
uv run --frozen python manage.py export_run_diagnostics \
  --run-id "$DIAGNOSTIC_RUN_ID" --event-limit 100 --output "$DIAGNOSTIC_OUTPUT"
```

Это административный доступ к БД с хоста, а не публичный endpoint. Не заменяйте им неконтролируемый dump событий/окружения.

## Retention: сначала dry run

Политика не включается автоматически. Выберите срок с владельцем данных; пример не задаёт обязательного срока хранения.

```bash
read -r -p 'Числовой owner ID: ' RETENTION_OWNER_ID
read -r -p 'Согласованный срок хранения в днях: ' RETENTION_DAYS
uv run --frozen python manage.py retain_run_content \
  --retention-days "$RETENTION_DAYS" --owner-id "$RETENTION_OWNER_ID" --limit 100
```

После проверки результата применение требует отдельного флага и существующего активного staff-оператора:

```bash
read -r -p 'Staff-оператор для согласованного удаления: ' RETENTION_OPERATOR
uv run --frozen python manage.py retain_run_content \
  --retention-days "$RETENTION_DAYS" --owner-id "$RETENTION_OWNER_ID" \
  --limit 100 --apply --operator "$RETENTION_OPERATOR"
```

Команда ограничивает batch максимумом 1000, блокирует и повторно проверяет run, транзакционно очищает содержимое завершённых записей и создаёт append-only `ContentErasure` tombstone. Защищены:

- активные/ожидающие run, execution token и любой lease;
- pending/processing команды;
- LLM-резервы с неразрешённым расходом;
- внешние операции, чей исход не `accepted`.

Сохраняются IDs, dedup keys, event metadata, финансовый учёт и неизменяемые квитанции/операционные ledgers. Повтор старой команды после удаления содержимого не создаёт новый run под занятым ключом; если сравнить payload уже невозможно, replay отклоняется.

Scope операции — **`run_content_only`**. Она не удаляет provider payloads, внешний helpdesk/индекс, cache, существующие экспорты и backups. После восстановления старого backup нужно отдельно применить журнал последующих удалений; его репликацию эта команда не обеспечивает.

## Допуск в production

Перед клиентскими данными согласуйте карту обработки, место LLM-инференса, разрешённые поля и сроки каждой копии. Проверьте приватную сеть PostgreSQL/Redis, TLS, доверенный proxy, HTTPS origins, secure cookies, MFA привилегированных аккаунтов, шифрование и restore drill. Django admin сам по себе MFA не даёт.

```bash
uv run --frozen python manage.py check --deploy --settings=config.settings.prod
```

Общий Redis нужен production login limits; runtime admission дополнительно использует PostgreSQL. `security.W021` о preload согласуется для конкретного домена, а не выключается ради чистого вывода. Изолированный успешный `check --deploy` не проверяет фактические TLS, Redis connection, MFA или RPO/RTO.

[Проверки полномочий инструментов](https://github.com/Artem7898/ai-agents-platform/blob/main/src/agents/tool_access.py) ·
[Лимиты запуска](https://github.com/Artem7898/ai-agents-platform/blob/main/src/api/limits.py) ·
[Защита и хранение данных](https://github.com/Artem7898/ai-agents-platform/blob/main/src/core/privacy.py) ·
[Приёмка стенда](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/security-operations.md) ·
[Границы реализации](https://github.com/Artem7898/ai-agents-platform/wiki/Roadmap-and-Limitations)
