# AI Agents Platform — техническая документация

**Русский** | [English](https://github.com/Artem7898/ai-agents-platform/wiki/Home-EN)

**AI Agents Platform** — платформа исполнения AI workflow с сохраняемым
состоянием, фоновым worker и контролируемым вызовом инструментов. Web-приложение
принимает команды и показывает результаты; отдельный worker выполняет граф,
сохраняет checkpoint и продолжает тот же запуск после допустимого восстановления.

Документация предназначена для разработчиков интеграций, операторов и инженеров
эксплуатации. Она описывает реализованные механизмы, процедуру запуска и условия,
которые ещё нужно проверить на конкретном стенде.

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
| Workflow | Валидируемый DAG, условия, лимиты, frozen snapshots | [Движок](https://github.com/Artem7898/ai-agents-platform/wiki/Workflow-Engine) |
| Фоновое выполнение | PostgreSQL outbox, lease, fencing и checkpoint | [Восстановление](https://github.com/Artem7898/ai-agents-platform/wiki/Operations-and-Recovery) |
| LLM | AsyncOpenAI, управляемые runtime и проверка возможностей | [LLM и GGUF](https://github.com/Artem7898/ai-agents-platform/wiki/LLM-Runtimes-and-GGUF) |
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

В репозитории есть воспроизводимые тесты PostgreSQL, браузера и аварийного
восстановления. Опубликованный security-пакет фиксирует 1747 Python- и 44
frontend-теста на конкретной ревизии; Windows проверяется отдельным CI.
Это результаты определённых проверок, а не измерение доступности вашего сервиса.

Настоящие email/helpdesk и автоматическое платёжное списание не подключены.
GGUF описан переносимой конфигурацией; реальный облачный пилот требует отдельной
модели, инфраструктуры и бюджета. Локальные повторы команд не дают универсальной
гарантии exactly-once во внешней системе. Полный документный ACL, межсистемное
удаление данных и приёмка production описаны как отдельные работы.

## Исходники и демонстрация

[![AgentOps: проверка заявки оператором](https://raw.githubusercontent.com/Artem7898/ai-agents-platform/ff181cf1ea900f51a93cc7a115f04151a128d160/docs/presentations/agentops-guide-ru/preview.png)](https://github.com/Artem7898/ai-agents-platform/blob/ff181cf1ea900f51a93cc7a115f04151a128d160/docs/agentops-video-guide.md)

Кадр из учебной записи: вымышленные данные, ответы LLM симулируются. Нажмите на
изображение, чтобы открыть видеоинструкцию создания агента и обработки заявки.

- [Репозиторий](https://github.com/Artem7898/ai-agents-platform).
- [Документация проверенной ревизии](https://github.com/Artem7898/ai-agents-platform/tree/ff181cf1ea900f51a93cc7a115f04151a128d160/docs).
- [Видео AgentOps с русскими субтитрами](https://github.com/Artem7898/ai-agents-platform/blob/ff181cf1ea900f51a93cc7a115f04151a128d160/docs/agentops-video-guide.md): ответы LLM в записи явно симулируются, приложение и восстановление настоящие.
- [Короткая демонстрация проекта](https://youtu.be/JJQbyxYIONE).
- Автор проекта и текущей документации: [Artem7898](https://github.com/Artem7898).

Состояние кода сверено с `main`, коммитом
[`ff181cf1ea900f51a93cc7a115f04151a128d160`](https://github.com/Artem7898/ai-agents-platform/commit/ff181cf1ea900f51a93cc7a115f04151a128d160),
9 декабря 2026 года. Для изменения продукта сначала проверяйте исходники и CI
новой ревизии, затем обновляйте соответствующую страницу Wiki.
