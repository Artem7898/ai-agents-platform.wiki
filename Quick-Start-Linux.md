# Быстрый старт: Linux

**Русский** | [English](https://github.com/Artem7898/ai-agents-platform/wiki/Quick-Start-Linux-EN)

Этот сценарий запускает PostgreSQL в отдельном Docker Compose, а web и worker —
в Python-окружении рабочей копии. Он предназначен для локальной разработки и
вымышленных данных. Настройка production описана в [Эксплуатации](https://github.com/Artem7898/ai-agents-platform/wiki/Operations-and-Recovery).

## Требования

| Компонент | Требование |
| --- | --- |
| Python | 3.12; `uv` может установить интерпретатор |
| uv | Работа с зафиксированным `uv.lock` |
| Node.js | Ветка 24 и npm для сборки консоли |
| PostgreSQL | Для блокировок очереди и восстановления нужен PostgreSQL |
| Docker | Docker Engine и Compose v2 с `up --wait` |
| Git | Получение исходников и идентификация версии |

Проверьте установку: `git --version`, `uv --version`, `node --version`,
`docker version`, `docker compose version`. Реальный LLM не требуется для входа
в интерфейс и выполнения workflow из одного условия.

## 1. Рабочая копия и зависимости

```bash
git clone https://github.com/Artem7898/ai-agents-platform.git
cd ai-agents-platform
if [ ! -f .env ]; then install -m 600 .env.example .env; fi
uv python install 3.12
uv sync --frozen --extra dev --python 3.12
npm --prefix frontend ci
npm --prefix frontend run build
```

Существующий `.env` сохраняется. До продолжения проверьте, к какой среде он
относится. Для AWS/GCP Secret Manager установите соответствующие extras по
[инструкции конфигурации](https://github.com/Artem7898/ai-agents-platform/wiki/Configuration-and-Secrets). Для обычного локального
запуска они не обязательны.

## 2. Изолированный PostgreSQL

Ниже используется готовый локальный Compose из `deploy/triage`: только сервис
PostgreSQL, порт `55433`, БД `triage`. Название БД не ограничивает возможности
приложения. Сервис Ollama этим вызовом не запускается.

```bash
docker compose -f deploy/triage/compose.yaml up -d --wait postgres
export DJANGO_SETTINGS_MODULE=config.settings.dev_postgres
export DATABASE_URL='postgresql://triage:local-triage-only@127.0.0.1:55433/triage'
uv run --frozen python manage.py check
uv run --frozen python manage.py migrate --noinput
uv run --frozen python manage.py collectstatic --noinput
uv run --frozen python manage.py createsuperuser
```

Пароль в этом примере — публичная локальная настройка Compose; для сервера
нужны отдельные credentials и [раздельные права БД](https://github.com/Artem7898/ai-agents-platform/wiki/Security-and-Data).
Запомните фактическое имя созданного Django-пользователя. Доступ к консоли
выполняется по его имени и паролю.

Переменные окружения имеют приоритет над `.env`. **Повторите обе строки `export`
в каждом терминале web/worker**, чтобы процессы использовали одну БД. Если хотите
сохранить выбор между сеансами, измените эти два параметра в своём локальном
`.env`, затем согласованно перезапустите процессы.

## 3. Отдельные web и worker

Первый терминал, из корня репозитория:

```bash
export DJANGO_SETTINGS_MODULE=config.settings.dev_postgres
export DATABASE_URL='postgresql://triage:local-triage-only@127.0.0.1:55433/triage'
uv run --frozen uvicorn config.asgi:application --host 127.0.0.1 --port 8010
```

Второй терминал:

```bash
export DJANGO_SETTINGS_MODULE=config.settings.dev_postgres
export DATABASE_URL='postgresql://triage:local-triage-only@127.0.0.1:55433/triage'
uv run --frozen python manage.py runworker
```

Web сохраняет команды и обслуживает API. Worker потребляет outbox и исполняет
граф. Один запущенный web не подтверждает работоспособность обработки очереди.

```bash
curl --fail http://127.0.0.1:8010/health/
curl --fail http://127.0.0.1:8010/ready/
```

`/health/` проверяет ответ web, `/ready/` — доступность БД. Они не являются
heartbeat worker. Откройте `http://127.0.0.1:8010/console/` и войдите созданным
Django-пользователем. API Token для браузерного входа не нужен.

## 4. Первый workflow без модели

В третьем терминале с теми же переменными окружения создайте безопасное условие:

```bash
read -r -p 'Имя созданного Django-пользователя: ' PLATFORM_OPERATOR
export PLATFORM_OPERATOR
uv run --frozen python manage.py shell <<'PY'
import os
from django.contrib.auth import get_user_model
from src.workflows.models import Workflow

owner = get_user_model().objects.get(
    username=os.environ['PLATFORM_OPERATOR'], is_active=True,
)
flow, _ = Workflow.objects.get_or_create(
    owner=owner, name='First safe workflow', version=1,
    defaults={
        'nodes': [{'id': 'check', 'kind': 'condition',
                   'config': {'condition': {'path': 'input.enabled', 'op': 'truthy'}}}],
        'edges': [],
    },
)
print('Workflow UUID:', flow.pk)
PY
```

В консоли выберите **New run**, workflow `First safe workflow` и вход
`{"enabled":true}`. На странице Runs / Traces проверьте завершённый запуск,
результат условия и события. Это проверяет путь web → БД → worker без LLM,
облачных платежей или внешней записи. Дальше используйте
[сценарий классификации](https://github.com/Artem7898/ai-agents-platform/wiki/Triage-Guide) или [Token API](https://github.com/Artem7898/ai-agents-platform/wiki/API-Reference).

## Порты и остановка

| Вариант | Web | PostgreSQL | Ollama |
| --- | --- | --- | --- |
| Этот сценарий | `8010` | `55433` | Не запущен |
| Корневой `compose.yaml` | `8000` | `5432` | Не задан |
| Полный Compose triage | Отдельный web | `55433` | `11435` |

При `Address already in use` проверьте слушателей: `ss -ltnp`. Выберите свободный
порт и согласуйте его со строкой подключения; не завершайте неизвестные процессы.
Для текущего web можно выбрать `--port 8011`. Остановите свой web/worker через
Ctrl+C; инфраструктуру — `docker compose -f deploy/triage/compose.yaml stop`.
Volumes сохраняются. Подробности — [Диагностика](https://github.com/Artem7898/ai-agents-platform/wiki/Troubleshooting).

## Исходники

- [README и поддерживаемые команды](https://github.com/Artem7898/ai-agents-platform/blob/ff181cf1ea900f51a93cc7a115f04151a128d160/README.md).
- [Изолированная инфраструктура](https://github.com/Artem7898/ai-agents-platform/blob/ff181cf1ea900f51a93cc7a115f04151a128d160/deploy/triage/compose.yaml).
- [Шаблон конфигурации](https://github.com/Artem7898/ai-agents-platform/blob/ff181cf1ea900f51a93cc7a115f04151a128d160/.env.example).
