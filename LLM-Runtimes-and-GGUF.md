# LLM runtimes и переносимый GGUF

**Русский** | [English](https://github.com/Artem7898/ai-agents-platform/wiki/LLM-Runtimes-and-GGUF-EN)

Платформа использует официальный асинхронный `openai.AsyncOpenAI`. Совместимый транспорт позволяет направлять запросы в OpenAI, Ollama или операторский OpenAI-compatible endpoint. Это не делает все модели эквивалентными по JSON Schema, инструментам, качеству и цене.

## Managed runtime

`LLMRuntime` связывает владельца, endpoint, разрешённые модели и возможности. Агенты выбирают его через `runtime_id`. Администрирование `/api/v1/runtimes/` доступно staff; обычный пользователь читает только свои runtimes и не может назначить чужой UUID.

| Поле API | Назначение |
| --- | --- |
| `owner` | Владелец runtime; при создании по умолчанию staff-создатель. |
| `name` | Имя конфигурации. |
| `profile` | `openai`, `ollama` или `openai_compatible`. |
| `base_url` | Точный канонический endpoint из серверного allowlist. |
| `secret_ref` | Write-only alias; значение ключа в API не передаётся. |
| `allowed_models` | Непустой список точных имён без повторов. |
| `capabilities` | Явные декларации поддержки функций. |
| `enabled` | Live допуск последующих вызовов. |
| `revision` | Версия конфигурации, увеличивается сервером. |

Default allowlist содержит только `https://api.openai.com/v1`. Cloud-профили требуют HTTPS и alias; HTTP допустим только для явно разрешённого Ollama. Credentials в URL, query/fragment и redirects не разрешаются. См. [Конфигурацию](https://github.com/Artem7898/ai-agents-platform/wiki/Configuration-and-Secrets).

## Пример локального Ollama

Модель должна быть уже установлена и доступна из **сети worker**. В локальном процессе это может быть `http://127.0.0.1:11435/v1`; внутри Compose `localhost` означает сам контейнер, поэтому обычно нужен service hostname, например `http://ollama:11434/v1`.

Сначала добавьте выбранный точный URL в `LLM_ALLOWED_BASE_URLS` и перезапустите процессы. Затем staff создаёт runtime. Формат тела для локального endpoint:

```json
{
  "name":"Local multilingual model",
  "profile":"ollama",
  "base_url":"http://127.0.0.1:11435/v1",
  "secret_ref":null,
  "allowed_models":["qwen2.5:3b"],
  "capabilities":{
    "tools":false,"strict_tools":false,"structured_outputs":false,
    "streaming":false,"usage":false,"temperature":false,
    "token_limit_parameter":"max_tokens"
  },
  "enabled":true
}
```

Без `owner` runtime принадлежит staff-создателю. Для другого существующего владельца добавьте его фактический числовой ID. Назначьте возвращённый `id` через `PATCH /api/v1/agents/{agent_id}/` с `runtime_id` и установите `model_name` из `allowed_models`. Все UUID берутся из ответов API, не из примеров.

Этот пример сознательно не объявляет модель проверенной. Для готового triage используйте [его seed/probe](https://github.com/Artem7898/ai-agents-platform/wiki/Triage-Guide), который проверяет требуемую JSON-схему до допуска runtime.

## Возможности проверяются отдельно

| Capability | Что разрешает |
| --- | --- |
| `tools` | Запрос с определениями инструментов. |
| `strict_tools` | Строгие tool schemas; требует `tools=true`. |
| `structured_outputs` | JSON Schema structured result. |
| `streaming` | Потоковый API-вызов. |
| `usage` | Декларацию token-usage reporting. |
| `temperature` | Включение температуры агента в wire request. |
| `token_limit_parameter` | `max_completion_tokens` для OpenAI по умолчанию; `max_tokens` для остальных. |

Все boolean capabilities по умолчанию выключены. Требование tools/structured output/streaming при выключенной возможности останавливается до HTTP; нет молчаливого переключения провайдера или замены JSON обычным текстом. `usage=true` не устанавливает квоту. Отсутствующие счётчики остаются unknown/null.

Разрешённые инструменты определяет `tool_ids` агента и текущая серверная проверка, а не capability провайдера. Frozen run сохраняет исходные модель, endpoint и schema version. Отключение live runtime, пользователя или прав агента блокирует последующие запросы; уже отправленный запрос нельзя отозвать.

## Что означает GGUF

GGUF — формат весов. Языки, формат ответа и tool calling зависят от модели, chat template, квантования, контекста и server build. Название вроде `latest` недостаточно для воспроизводимости.

В `deploy/gguf` подготовлены CPU llama.cpp, optional NVIDIA override, TLS proxy, verifier и bounded probe/benchmark. Создание runtime не загружает веса, не арендует GPU и не запускает облако. Реальный облачный пилот и измеренный бюджет в этой версии не подтверждены.

Артефакт хранится вне Git. Manifest фиксирует:

| Группа | Обязательная идентичность |
| --- | --- |
| Формат | `schema_version: 1`, `model_file: model.gguf`. |
| Версия | Версионированный `model_alias`, SHA-256, точный `size_bytes`. |
| Происхождение | HTTPS source URL, immutable 40/64-hex revision. |
| Условия | License identifier/URL, quantization, context size. |
| Вход модели | `chat_template: embedded`, объявленные language tags. |

Пример manifest в репозитории содержит незаполненные поля и намеренно не проходит проверку. Checksum устанавливает идентичность байтов, но не права на распространение и не качество модели.

## Последовательность GGUF-пилота

1. Выбрать лицензированные веса, язык и нагрузку; проверить manifest на локальном файле.
2. Подготовить отдельный secret-file, UID/GID и каталоги; заполнить `deploy/gguf/.env`.
3. Проверить Compose `config --quiet`, затем выполнить контролируемое `up -d --force-recreate`, включая verifier.
4. Подтвердить загрузку модели, TLS, отказ отсутствующему/неверному ключу и authenticated completion.
5. Отдельно проверить требуемые tools и structured output; включить только прошедшие capabilities.
6. Добавить exact HTTPS endpoint и alias в платформу; выполнить workflow через настоящий worker и проверить ledger/квоты.

Основная локальная конфигурация публикует TLS на loopback `8443`; inference остаётся в закрытой Docker-сети. GPU override требует отдельно проверенных driver/toolkit. Cloud TLS override требует своего DNS, сертификатов, firewall и решения о стоимости.

Полные проверенные команды, обязательные параметры и ключевые файлы: [инструкция GGUF](https://github.com/Artem7898/ai-agents-platform/blob/ff181cf1ea900f51a93cc7a115f04151a128d160/docs/cloud-gguf.md). Bare `docker compose restart` не повторяет preflight; используйте описанную контролируемую процедуру.

## Измерения и ротация

Запишите SHA весов, source revision, alias, context, template и server image вместе с результатами. Request wall latency включает обработку prompt и накладные расходы; это не отдельная скорость decoding или first token. Без usage, цены инстанса или оплаченного времени оставляйте показатель unknown.

Вес файла не равен требуемой памяти: добавляются KV cache, context, параллельность и buffers. Цена GPU зависит также от startup/idle, дисков, трафика и тарификации провайдера. Сравнение облачного token tariff с GPU без этих входов некорректно.

llama.cpp читает принятые API-ключи при старте. Для ротации с overlap сервер временно принимает старый и новый ключ; после controlled redeploy и probe обновляется Secret Manager, ожидаются TTL/активные запросы, затем прежний ключ удаляется ещё одним redeploy. Остановка локального Compose не выключает отдельно арендованный VM и не прекращает его оплату.

## Источники

- [Runtime schema и capabilities](https://github.com/Artem7898/ai-agents-platform/blob/ff181cf1ea900f51a93cc7a115f04151a128d160/src/runtimes/schemas.py).
- [Live endpoint policy](https://github.com/Artem7898/ai-agents-platform/blob/ff181cf1ea900f51a93cc7a115f04151a128d160/src/runtimes/policies.py).
- [Snapshot и права runtime](https://github.com/Artem7898/ai-agents-platform/blob/ff181cf1ea900f51a93cc7a115f04151a128d160/docs/llm-runtimes.md).

Связанные разделы: [Секреты](https://github.com/Artem7898/ai-agents-platform/wiki/Configuration-and-Secrets) · [Квоты и биллинг](https://github.com/Artem7898/ai-agents-platform/wiki/Billing-and-Quotas) · [Ограничения](https://github.com/Artem7898/ai-agents-platform/wiki/Roadmap-and-Limitations).
