# Классификация заявок и работа оператора

**Русский** | [English](https://github.com/Artem7898/ai-agents-platform/wiki/Triage-Guide-EN)

Triage — готовый сценарий на общем workflow engine: локальная модель предлагает решение по вымышленной заявке, оператор его проверяет, а разрешённый инструмент сохраняет подтверждённый результат в тестовом HTTP-приёмнике. Категория модели сама по себе не разрешает запись.

Эта страница описывает реализацию в проверенной ревизии `main`, указанной на [главной странице](https://github.com/Artem7898/ai-agents-platform/wiki/Home-RU). Для установки окружения используйте [Linux](https://github.com/Artem7898/ai-agents-platform/wiki/Quick-Start-Linux) или [Windows 11](https://github.com/Artem7898/ai-agents-platform/wiki/Installation-Windows-11).

## Видео AgentOps с субтитрами EN/RU

[![Кадр из видео AgentOps с английскими и русскими субтитрами](https://raw.githubusercontent.com/Artem7898/ai-agents-platform/main/docs/presentations/agentops-guide-en-ru/preview.jpg)](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/presentations/agentops-guide-en-ru/agentops-demo-en-ru.mp4)

[Открыть MP4 (9:34)](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/presentations/agentops-guide-en-ru/agentops-demo-en-ru.mp4) · [Главы видео](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/agentops-video-guide.md#chapters)

В записи показаны локальная регистрация, пробный период, настройка подключений и агента, лимиты workflow и обработка вымышленной заявки. Сначала используется управляемое рабочее пространство клиента, затем отдельный legacy-аккаунт администратора. Интерфейс, PostgreSQL, worker и локальный приёмник работают в записи. Оператор меняет имитированную рекомендацию с `Acceso` на `Facturación`, и запуск завершается одной локальной квитанцией.

Запись без звука. Английские субтитры выбраны по умолчанию. Чтобы включить русские, откройте MP4 в плеере с поддержкой встроенных дорожек. Ответы модели, диагностика подключений и данные об использовании имитируются. Реальная модель, облачные вызовы, внешняя авторизация, письма и платежи в записи не проверялись. Сценарий со сбоем worker описан отдельно в разделе «Запись и восстановление».

## Сценарий и категории

```mermaid
flowchart LR
    A["Заявка: ticket_id, subject, text"] --> B["classify: структурированный JSON"]
    B --> C["approval: решение оператора"]
    C --> D{"approved равно true?"}
    D -->|Да| E["save_ticket: проверка и локальная квитанция"]
    D -->|Нет| F["Завершение без записи"]
```

| Категория | Предмет обращения |
| --- | --- |
| `Facturación` | Счета, платежи, повторное списание, возврат |
| `Acceso` | Вход, пароль, аутентификация, блокировка аккаунта |
| `Soporte técnico` | Ошибки и неработающие функции |
| `Otros` | Остальные обращения |

Например, «Me han cobrado dos veces la misma factura» относится к `Facturación`. Эталонная разметка хранится отдельно от входа модели. Поддержка испанского, английского и русского зависит от выбранных весов и проверяется отдельно от корректности JSON.

## Что создаёт seed

`triage_demo seed` создаёт managed Ollama runtime, активного агента без разрешённых инструментов и новую версию workflow `classify → approval → approved → save_ticket`. У агента `temperature=0`; сохраняющий инструмент доступен отдельному server-owned узлу графа.

Сначала runtime выключен. Команда читает версию Ollama и digest модели, выполняет реальный structured-output probe выбранной схемы и строго проверяет ответ. Только успешная проверка включает runtime. Ошибка оставляет его выключенным и записывает `probe-failure.json`; веса автоматически не загружаются, mock незаметно не подставляется.

Повторный seed создаёт новую версию, сохраняя определения существующих запусков. UUID runtime, agent и workflow можно затем увидеть в административных API и интерфейсе. Создавать копию агента вручную для этого сценария не требуется; общий способ создания описан в [архитектуре](https://github.com/Artem7898/ai-agents-platform/wiki/Architecture) и [API](https://github.com/Artem7898/ai-agents-platform/wiki/API-Reference).

## Подготовка локального сценария

Нужны существующий активный Django-пользователь, PostgreSQL и уже загруженная модель Ollama. Web и worker должны читать одну конфигурацию и одну БД. Для изолированной демонстрации предусмотрен `deploy/triage/compose.yaml`: PostgreSQL на `55433`, Ollama на `11435`.

```bash
docker compose -f deploy/triage/compose.yaml up -d --wait
docker compose -f deploy/triage/compose.yaml exec -T ollama ollama pull qwen2.5:3b
```

`qwen2.5:3b` — пример кандидата. Объём RAM зависит от квантования и контекста; успешная загрузка весов не означает, что модель помещается в доступную память. При сообщении `model requires more system memory` уменьшите модель либо выделите память. Повторный `pull` той же модели эту причину не устраняет.

Настройте общий защищённый `.env` по [примеру конфигурации](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/deploy/triage/.env.example), сохраняя существующий файл и доступ к нужной БД:

| Параметр | Для изолированной демонстрации |
| --- | --- |
| `DJANGO_SETTINGS_MODULE` | `config.settings.dev_postgres` |
| `DATABASE_URL` | Реальная локальная PostgreSQL этой демонстрации |
| `DEMO_TRIAGE_ENABLED` | `true` |
| `LLM_ALLOWED_BASE_URLS` | `["http://127.0.0.1:11435/v1"]` |
| `DEMO_TRIAGE_SINK_URL` | `http://127.0.0.1:8010/api/demo/triage/sink/` |
| `DEMO_TRIAGE_SINK_TOKEN` | Один случайный тестовый секрет для обоих процессов |
| `BILLING_ENABLED` | `false` |
| `OUTBOX_LEASE_SECONDS` | `15` для короткого crash proof |

Не копируйте значение-заглушку токена из примера в работающую установку. Не генерируйте разные sink-токены для web и worker. Порядок хранения секретов — в [конфигурации](https://github.com/Artem7898/ai-agents-platform/wiki/Configuration-and-Secrets).

## Создание и запуск V2

Команды ниже — Bash из корня checkout. Сценарий создаётся только при успешном seed; новый каталог предотвращает смешивание доказательств разных запусков.

```bash
set -euo pipefail
read -r -p 'Имя существующего активного Django-пользователя: ' TRIAGE_OPERATOR
export TRIAGE_OPERATOR
uv run --frozen python manage.py migrate
mkdir -p deploy/triage/reports
TRIAGE_SESSION="$(mktemp -d deploy/triage/reports/session-XXXXXX)"

uv run --frozen python manage.py triage_demo seed \
  --operator "$TRIAGE_OPERATOR" \
  --base-url http://127.0.0.1:11435/v1 --model qwen2.5:3b \
  --schema-version 2 --output "$TRIAGE_SESSION/seed"

uv run --frozen python manage.py triage_demo start \
  --operator "$TRIAGE_OPERATOR" --scenario "$TRIAGE_SESSION/seed/scenario.json" \
  --ticket ES-001 --output "$TRIAGE_SESSION/review"

TRIAGE_RUN_ID="$(uv run --frozen python -c \
  'import json,sys; print(json.load(open(sys.argv[1]))["id"])' \
  "$TRIAGE_SESSION/review/run.json")"
printf 'Создан запуск: %s\n' "$TRIAGE_RUN_ID"
```

`start` обрабатывает только созданный run до `waiting_human` и не подтверждает его автоматически. Не используйте текст `RUN_UUID` вместо UUID из результата. В случае ошибки seed следующий шаг выполнять нельзя.

Соберите ресурсы консоли по инструкции для вашей системы. Затем в отдельном терминале с тем же `.env` запустите web:

```bash
uv run --frozen uvicorn config.asgi:application --host 127.0.0.1 --port 8010
```

Откройте `http://127.0.0.1:8010/console/triage/` под выбранным пользователем. Адрес Ollama `/v1` является API-префиксом; браузерный `404` на нём не заменяет проверку интерфейса платформы.

Изучите рекомендацию, выберите итоговую категорию или отрицательный исход и отправьте явное решение. После этого в исходном терминале обработайте именно этот run:

```bash
uv run --frozen python manage.py triage_demo_worker --run-id "$TRIAGE_RUN_ID"
```

## Контракты решений

| Версия | Выход модели | Решение человека и запись |
| --- | --- | --- |
| V1 | `category`, `reason` | `ConfirmedCategoryV1` требует строго `approved=true` и категорию |
| V2 | `outcome`, `category`, `reason` | `confirm` разрешает проверяемую запись; `handoff`/`reject` требуют `approved=false`, `category=null` и обоснование |

В V2 модель может вернуть `classify`, `handoff` или `reject`. Все варианты проходят человеческое рассмотрение. Оператор вправе явно классифицировать заявку, которую модель передала человеку.

В интерфейсе доступны подтверждение/коррекция и V2-действия `Derivar a atención humana` / `Rechazar sin guardar`. Отрицательное решение завершает текущий демонстрационный run и пропускает save-узел. Handoff фиксирует исход для ручного процесса; отдельную очередь другого helpdesk или автоматическую доставку следующему оператору он не создаёт.

Для frozen V1 сохранён отдельный внутренний owner-only путь строгого отказа `approved=false`: он ведёт по прежней ветке без записи. Он не расширяет `ConfirmedCategoryV1`, публичную форму или делегированные V1-права. Строка `"false"` и число `0` не являются таким решением.

## Очередь и команда

Очередь содержит только ожидающие решения и сортируется по последнему переходу в `waiting_human`, затем по UUID. Для старых запусков без такого события используется `created_at`. Завершённые запуски доступны в истории. Подписанный курсор связан с пользователем и областью выборки. При неизменных состояниях страницы не пропускают и не повторяют записи. Права проверяются заново на каждой странице.

Владелец видит свои triage-запуски. Для другого оператора нужны активное членство в команде и активное назначение конкретного run; `is_staff` сам по себе triage-доступа не даёт. Делегирование не открывает конфигурацию workflow/runtime и биллинг.

Для выдачи прав с доверенного административного хоста используйте существующие активные учётные записи. `create-team` возвращает JSON с полем `id`; введите этот UUID в следующем запросе:

```bash
uv run --frozen python manage.py triage_access create-team \
  --owner "$TRIAGE_OPERATOR" --name 'Equipo de soporte'
read -r -p 'UUID созданной команды: ' TRIAGE_TEAM_ID
read -r -p 'Имя существующего оператора команды: ' TRIAGE_TEAM_OPERATOR
uv run --frozen python manage.py triage_access grant \
  --owner "$TRIAGE_OPERATOR" --team "$TRIAGE_TEAM_ID" --user "$TRIAGE_TEAM_OPERATOR"
uv run --frozen python manage.py triage_access assign \
  --owner "$TRIAGE_OPERATOR" --team "$TRIAGE_TEAM_ID" \
  --run-id "$TRIAGE_RUN_ID" --user "$TRIAGE_TEAM_OPERATOR"
```

Для отзыва выполните `triage_access revoke` с теми же `--owner`, `--team`, `--user`. При назначении без `--user` решение доступно активным членам указанной команды. Полная [инструкция очереди](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/docs/triage-operator-queue.md) описывает scope и конфликты решений.

Решение сохраняет actor, run/command/assignment ID и hash входа в одной транзакции с командой. Worker заново проверяет право и точный ввод. Отозванная до обработки команда не возобновляет run. После отзыва требуется новое явное решение и новый ключ команды.

## Запись и восстановление

Сохраняющий адаптер сверяет frozen-граф, результат модели и сохранённое одобрение; один `true` от вызывающего не заменяет эти проверки. Ключ операции `<run_id>:save_ticket:tool` принадлежит серверному контексту. Приёмник атомарно сохраняет первую квитанцию; повтор с тем же содержимым возвращает её, изменённый payload отклоняется.

Команда `triage_demo proof` проверяет восстановление V1 отдельно от видеопоказа и запуска V2 выше. Для неё нужны Linux/WSL, PostgreSQL, `OUTBOX_LEASE_SECONDS=15` и база без общего worker, который мог бы обработать команды проверки. Приёмник успевает сохранить квитанцию до `SIGKILL` дочернего worker. После фактического истечения lease новый worker подбирает исходную команду того же запуска. Приёмник возвращает первую квитанцию, и в нём остаётся одна строка. Для команды `proof` подготовьте отдельный сценарий V1. Проверка с `--mock-provider` оценивает протокол и восстановление, а качество весов проверяется отдельным прогоном с реальной моделью. [Шаги проверки V1](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/docs/triage-demo.md#repeatable-proof) · [Тесты и доказательства](https://github.com/Artem7898/ai-agents-platform/wiki/Testing-and-Evidence)

## Качество модели

`evaluate_triage` оценивает переданные predictions и отдельные labels, не вызывает LLM. Синтетические 12 ES/EN/RU примеров проверяют оценщик; они не подтверждают macro-F1 реальной модели или экономию времени оператора. Для пилота нужны согласованные обезличенные данные, независимые треды, точный digest весов, prompt/schema fingerprints и реальные парные тайминги.

Исходники: [сценарий](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/src/triage/scenario.py), [схемы](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/src/triage/schemas.py), [инструмент записи](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/src/triage/tools.py). См. также [интеграции](https://github.com/Artem7898/ai-agents-platform/wiki/Integrations) и [ограничения](https://github.com/Artem7898/ai-agents-platform/wiki/Roadmap-and-Limitations).
