# AI Agents Platform — техническая документация

[English](https://github.com/Artem7898/ai-agents-platform/wiki/Home) · **Русский**

**AI Agents Platform** — платформа исполнения AI workflow с сохраняемым
состоянием, фоновым worker и контролируемым вызовом инструментов. Web-приложение
принимает команды и показывает результаты; отдельный worker выполняет граф,
сохраняет checkpoint и продолжает тот же запуск после допустимого восстановления.

Документация предназначена для разработчиков интеграций, операторов и инженеров
эксплуатации. Она описывает реализованные механизмы, процедуру запуска и условия,
которые ещё нужно проверить на конкретном стенде.

[Подробно о возможностях платформы](https://github.com/Artem7898/ai-agents-platform/wiki/Platform-Capabilities) — от настройки рабочего пространства и агента до исполнения сценария и проверки результатов.

## С чего начать

| Задача | Страница |
| --- | --- |
| Запустить приложение на Linux | [Быстрый старт Linux](https://github.com/Artem7898/ai-agents-platform/wiki/Quick-Start-Linux) |
| Установить на Windows 11 | [Установка Windows](https://github.com/Artem7898/ai-agents-platform/wiki/Installation-Windows-11) |
| Создать агента и пройти согласование заявки | [Практический сценарий triage](https://github.com/Artem7898/ai-agents-platform/wiki/Triage-Guide) |
| Понять устройство платформы | [Архитектура](https://github.com/Artem7898/ai-agents-platform/wiki/Architecture) и [Движок workflow](https://github.com/Artem7898/ai-agents-platform/wiki/Workflow-Engine) |
| Интегрироваться по HTTP | [Справочник API](https://github.com/Artem7898/ai-agents-platform/wiki/API-Reference) |
| Подготовить эксплуатацию и восстановление | [Эксплуатация](https://github.com/Artem7898/ai-agents-platform/wiki/Operations-and-Recovery) |
| Проверить границы готовности | [Статус и направления развития](https://github.com/Artem7898/ai-agents-platform/wiki/Roadmap-and-Limitations) |

## Основной сценарий

```text
Обращение → предложение категории от LLM → решение оператора
          → проверка полномочий и подтверждения → локальная запись
```

Демонстрация использует вымышленные испаноязычные заявки. Поддержка других языков
и качество классификации зависят от выбранной модели. Для настоящего Ollama
runtime требуется скачать модель и пройти проверку выбранной JSON-схемы;
автоматические тесты с фиктивным провайдером не измеряют качество её весов.

При подтверждении сохраняется решение. В V2 отказ и передача человеку являются
отдельными исходами и не разрешают запись в тестовый приёмник. Ожидающие заявки
показаны отдельной очередью; права другого оператора выдаются явным назначением.

## Возможности

| Область | Реализованный механизм | Документация |
| --- | --- | --- |
| Веб-консоль | Редактирование агентов и сценариев, просмотр запусков, согласования и эксплуатационные показатели | [Консоль](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/console.md) |
| Рабочие пространства и пробный доступ | Опциональная локальная регистрация, роли рабочих пространств и 14-дневный пробный период | [Локальный SaaS](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/local-saas-ru.md) |
| Workflow | Валидируемый DAG, условия, лимиты, frozen snapshots | [Движок](https://github.com/Artem7898/ai-agents-platform/wiki/Workflow-Engine) |
| Фоновое выполнение | PostgreSQL outbox, lease, fencing и checkpoint | [Восстановление](https://github.com/Artem7898/ai-agents-platform/wiki/Operations-and-Recovery) |
| LLM | AsyncOpenAI, управляемые runtime и проверка возможностей | [LLM и GGUF](https://github.com/Artem7898/ai-agents-platform/wiki/LLM-Runtimes-and-GGUF) |
| Подключения провайдеров | Ключ владельца, поддерживаемая авторизация аккаунта, проверка моделей и явная резервная маршрутизация | [Подключения провайдеров](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/provider-connections-ru.md) |
| Секреты | Серверные alias, Vault/AWS/GCP, обновление по TTL | [Настройки и секреты](https://github.com/Artem7898/ai-agents-platform/wiki/Configuration-and-Secrets) |
| Оператор | Согласование, V1/V2, очередь, команды и отзыв прав | [Triage](https://github.com/Artem7898/ai-agents-platform/wiki/Triage-Guide) |
| Интеграции | Scoped поиск и подписанный локальный helpdesk-контракт | [Интеграции](https://github.com/Artem7898/ai-agents-platform/wiki/Integrations) |
| Расходы | Журнал попыток LLM, резервирование, квоты и внутренний биллинг | [Квоты и биллинг](https://github.com/Artem7898/ai-agents-platform/wiki/Billing-and-Quotas) |
| Защита данных | Проверки полномочий, минимизация, metadata-only диагностика | [Безопасность](https://github.com/Artem7898/ai-agents-platform/wiki/Security-and-Data) |
| Доказательства | Аварийные сценарии, независимый приёмник и verifier | [Тестирование](https://github.com/Artem7898/ai-agents-platform/wiki/Testing-and-Evidence) |

## Стек

| Компонент | Назначение |
| --- | --- |
| Python 3.12+ | Backend и worker |
| Django 5.2 LTS / Django REST Framework | Модели, административный интерфейс, CRUD и сессии |
| FastAPI / Uvicorn | Асинхронный API команд и ASGI |
| django-nova / Pydantic | Типизированные контракты и интеграция доменных моделей |
| PostgreSQL | Рабочая БД, очередь команд, состояния и журналы |
| React / TypeScript / Vite, Node.js 24 | Консоль AgentOps и сборка frontend |
| Redis | Общий cache для production-ограничений входа |
| Ollama или OpenAI-совместимый endpoint | Отдельный сервис инференса |

Точные версии определяет `uv.lock`, а зависимости frontend — `package-lock.json`.
Нижние границы исправленных пакетов: Django 5.2.20 и DRF 3.18.2.
Не заменяйте frozen-установку произвольным обновлением зависимостей при
воспроизведении приёмочного сценария.

## Интерфейс и адреса

Для native-запуска в этой Wiki используется `http://127.0.0.1:8010`.

| Путь | Назначение |
| --- | --- |
| `/console/` | Консоль AgentOps; вход по Django-сессии |
| `/console/triage/` | Операторская очередь при включённом демо |
| `/console/side-effects/` | Проверка внешних операций при включённой функции |
| `/admin/` | Администрирование Django |
| `/health/` и `/ready/` | Liveness и доступность БД |
| `/api/v1/` | Token API определений и журналов |
| `/api/v2/` | Token API запуска, продолжения и событий |

Ollama `/v1` — адрес API инференса, не пользовательская страница. Стандартный
Compose приложения использует внешний порт `8000`; dedicated triage и Windows
infra имеют собственные порты. Конкретные команды приведены в инструкциях запуска.

## Статус и границы

В репозитории есть проверки PostgreSQL, браузера и аварийного восстановления.
[Руководство по доказательствам](https://github.com/Artem7898/ai-agents-platform/wiki/Testing-and-Evidence) связывает опубликованные
результаты с исходными ревизиями. Доступность и готовность конкретного стенда
проверяются отдельно.

Настоящие email/helpdesk и автоматическое платёжное списание не подключены.
GGUF описан переносимой конфигурацией; реальный облачный пилот требует отдельной
модели, инфраструктуры и бюджета. Локальные повторы команд не дают универсальной
гарантии exactly-once во внешней системе. Полный документный ACL, межсистемное
удаление данных и приёмка production описаны как отдельные работы.

## Исходники и демонстрация

[![Кадр из видео AgentOps](https://raw.githubusercontent.com/Artem7898/ai-agents-platform/main/docs/presentations/agentops-guide-en-ru/preview.jpg)](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/presentations/agentops-guide-en-ru/agentops-demo-en-ru.mp4)

В ролике длиной 9:34 доступны английские и русские субтитры. Он показывает локальную регистрацию, настройку подключения, агента и сценария, а также обработку заявки с участием оператора. Данные вымышлены, ответы моделей и провайдеров имитируются. [Инструкция и главы](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/agentops-video-guide.md#просмотр-на-русском)

- [Репозиторий](https://github.com/Artem7898/ai-agents-platform) · [README на русском](https://github.com/Artem7898/ai-agents-platform/blob/main/README_RU.md) · [Политика безопасности](https://github.com/Artem7898/ai-agents-platform/blob/main/SECURITY.md)
- [Ранняя короткая демонстрация](https://youtu.be/JJQbyxYIONE) · [Автор](https://github.com/Artem7898)

Главная страница и обзор функций сверены с ревизией приложения [`7b75451`](https://github.com/Artem7898/ai-agents-platform/commit/7b7545196d1ec2823e6872d01e84a5ecaba7010d) 11 декабря 2026 года.
