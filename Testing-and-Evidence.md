# Тесты, воспроизводимость и доказательства

**Русский** | [English](https://github.com/Artem7898/ai-agents-platform/wiki/Testing-and-Evidence-EN)

Проверки разделяют корректность контракта, восстановление workflow, наблюдения тестового провайдера и качество настоящей модели. Один успешный mock-прогон не подтверждает свойства реального email/helpdesk или понимание языка моделью.

Текущая документированная ревизия — merge `ff181cf1ea900f51a93cc7a115f04151a128d160`. Ниже описаны уже опубликованные измерения конкретных коммитов и способ получить новые. Подготовка Wiki сама по себе не считается повторным прогоном приложения.

## Зафиксированные результаты

| Область | Результат и точная привязка |
| --- | --- |
| Python | 1747 passed, 0 failures/errors/skips; PostgreSQL и все включённые Chromium checks; чистый `acf434ecfcc8a1184b951d585ee0b0c59918bb6d` |
| Frontend | 44 passed; production build, TypeScript и форматирование прошли в том же пакете приёмки |
| Статические проверки | Ruff, Pyright без ошибок/предупреждений, AST SQL gate и отсутствие незаписанных миграций |
| Wheel | Изолированная установка базового пакета и cloud extras; bytes 206 source-файлов совпали с wheel |
| Runtime image | `sha256:f30814dac079aa7ec9706ff5940a2831a790800a131ab9a842fc74bbb3a006cd`; web/worker PID 1 с Django 5.2.20, DRF 3.18.2, Python 3.12.16 |
| Native Windows | 9 configuration/runtime tests, PowerShell success/failure controls, web/worker imports; на `266e042eb11c0833ab007f571fc6097f2db28199` также artifact hashes и evaluator CLI после checkout |
| Исходники Windows | `.gitattributes` сохраняет LF для hash-sensitive evidence и evaluation JSON; проверен `core.autocrlf=true` |

Python-прогон содержит 223 предупреждения WhiteNoise об отсутствии тестового `STATIC_ROOT`; функциональные/browser/asset checks прошли. Native runner — Windows Server 2025, не ручная приёмка Windows 11 с Docker Desktop.

Основной [verification.json](https://github.com/Artem7898/ai-agents-platform/blob/ff181cf1ea900f51a93cc7a115f04151a128d160/docs/evidence/security-roadmap/verification.json) фиксирует версии, длительность и границы. [Windows CI](https://github.com/Artem7898/ai-agents-platform/actions/runs/48218944161) и [Linux/security CI](https://github.com/Artem7898/ai-agents-platform/actions/runs/48218944167) относятся к последующей Windows-правке. Новые UUID, время и hashes при новом прогоне будут другими.

## Уровни проверки

| Уровень | Что проверяется | Чего из него не следует |
| --- | --- | --- |
| Unit | Схемы, инварианты, ограничения, парсеры и verifier | Блокировки PostgreSQL или настоящий сервис |
| Integration + PostgreSQL | Транзакции, дедупликация, конкурентность, lease/fencing, разрешения, миграции | Поведение непроверенного vendor API |
| Chromium | Вход, формы, навигация, решения/конфликты и mobile viewport | Результат реальной модели |
| Process-kill harness | Реальный SIGKILL собственного worker, истечение lease и восстановление | Все типы crash/сети/провайдеров |
| Provider-side receiver | Запросы/квитанции вне PostgreSQL приложения и отрицательный контроль дублей | Подтверждение реальной email-доставки |
| Model evaluation | Метрики переданных predictions/labels и provenance | Истинность самостоятельно объявленного digest/разметки или качество вне выборки |

## Повторить функциональные проверки

Используйте checkout выбранного SHA, Python 3.12+, Node.js 24 и отдельную PostgreSQL. `DATABASE_URL` должен указывать на тестовую БД; роли pytest нужны права для её изолированного создания. Не направляйте тесты в production.

```bash
uv sync --frozen --all-extras
npm --prefix frontend ci
npm --prefix frontend test
npm --prefix frontend run format:check
npm --prefix frontend run build
npm --prefix frontend exec -- playwright install --with-deps chromium
uv run --frozen --all-extras ruff check .
uv run --frozen --all-extras python scripts/audit_sql.py src config
uv run --frozen --all-extras pyright
DJANGO_SETTINGS_MODULE=config.settings.test \
  uv run --frozen --all-extras python manage.py makemigrations --check --dry-run
```

Для полного Linux-прогона с browser checks и новым каталогом отчётов:

```bash
mkdir -p demo-evidence
DJANGO_SETTINGS_MODULE=config.settings.test CONSOLE_BROWSER_TESTS=1 \
  uv run --frozen --all-extras pytest \
  --basetemp=demo-evidence/pytest --junitxml=demo-evidence/pytest-results.xml
uv build --wheel
uv run --frozen --all-extras python scripts/wheel_smoke.py
```

`--basetemp` очищается pytest; выбирайте только специально выделенный каталог. Сначала зафиксируйте исходники: proof сравнивает Git SHA, tracked patch и допустимые untracked source до/после исполнения. Изменение файлов во время сбора делает результат неприемлемым. Docker runtime не содержит Git; Git/proof-команды выполняются из host checkout.

## V1 triage crash proof

Сценарий требует PostgreSQL, `OUTBOX_LEASE_SECONDS=15`, V1 scenario и изолированной БД без конкурирующего общего worker. На Linux/WSL supervisor:

1. Получает рекомендацию и сохраняет scripted human decision.
2. Дожидается commit квитанции sink, удерживающего HTTP-ответ.
3. Подтверждает незавершённый save checkpoint и завершает только свой worker через SIGKILL.
4. Читает реальный lease, ждёт его истечения и запускает замену для того же `run_id`.
5. Проверяет вторую обработку той же команды, исходную квитанцию и одну строку назначения.

DB-статусы/lease вручную не редактируются. В отдельном V1 отрицательном случае destination rows равны нулю. С базовой demo-конфигурацией из [triage](https://github.com/Artem7898/ai-agents-platform/wiki/Triage-Guide) создайте отдельный V1 scenario. Proof запускает собственный временный HTTP sink; уже созданный V2-файл не подходит:

```bash
set -euo pipefail
read -r -p 'Имя существующего активного владельца: ' PROOF_OPERATOR
mkdir -p deploy/triage/reports
PROOF_SESSION="$(mktemp -d deploy/triage/reports/proof-XXXXXX)"
uv run --frozen python manage.py triage_demo seed \
  --operator "$PROOF_OPERATOR" --base-url http://127.0.0.1:11435/v1 \
  --model qwen2.5:3b --schema-version 1 --output "$PROOF_SESSION/seed"
uv run --frozen python manage.py triage_demo proof \
  --operator "$PROOF_OPERATOR" --scenario "$PROOF_SESSION/seed/scenario.json" \
  --output "$PROOF_SESSION/proof"
```

Выполняйте второй шаг только после успешного seed. `--mock-provider` явно обозначает Ollama protocol fixture; scripted decisions не считаются работой реального оператора. V2 legacy proof-командой не проверяется.

## Независимый приёмник внешних эффектов

Пять recovery-сценариев используют HTTP-приёмник со SQLite вне PostgreSQL приложения: accepted → crash → reconcile; delayed empty/unknown наблюдения; авторитетное непринятие и проверенный retry; отрицательный контроль, действительно наблюдающий два эффекта.

Для свежего пакета выберите новый абсолютный путь, затем:

```bash
read -r -p 'Новый абсолютный каталог доказательств: ' EFFECTS_PROOF_DIR
DJANGO_SETTINGS_MODULE=config.settings.test \
  uv run --frozen --all-extras python manage.py prove_effects_recovery \
  --output "$EFFECTS_PROOF_DIR" --timeout 180
python scripts/verify_effects_evidence.py "$EFFECTS_PROOF_DIR"
```

Verifier использует stdlib без Django, БД и сети. Проверяются bounded regular files/paths, hashes, case/JUnit totals, идентичности, списки фактических requests/receipts, история переходов, SIGKILL/lease/restart и hash worker log. Согласованного manifest недостаточно, если наблюдения противоречат ему.

Если digest manifest получен через отдельный доверенный канал, закрепите его:

```bash
read -r -p 'Доверенный SHA-256 manifest: ' EFFECTS_MANIFEST_SHA256
python scripts/verify_effects_evidence.py "$EFFECTS_PROOF_DIR" \
  --expected-manifest-sha256 "$EFFECTS_MANIFEST_SHA256"
```

Независимость приёмника означает отдельное хранилище наблюдений. Неподписанный пакет по-прежнему создаёт оператор теста; hashes не устанавливают его личность и не дают внешнюю аттестацию.

## Проверить опубликованные hashes

Команда выполняется из checkout и не запускает приложение:

```bash
python - <<'PY'
import hashlib, json
from pathlib import Path
root = Path('docs/evidence/security-roadmap')
for name, expected in json.loads((root / 'checksums.json').read_text()).items():
    assert hashlib.sha256((root / name).read_bytes()).hexdigest() == expected, name
print('Artifact hashes match')
PY
```

Сохраняйте исходные bytes и LF. Несовпадение требует выяснения причины, а не пересчёта manifest ради зелёного результата.

## Зависимости и сканирование

Зафиксировано: `pip-audit` 2.10.1 — 101 registry pin, 0 advisories; npm и source secret scan — 0 findings. Git-версия `django-nova` и локальный код не покрыты базой PyPI и требуют review. Secret scan проверяет текущее дерево эвристическими правилами, не всю историю Git.

Финальный runtime прошёл Trivy 0.77.0: 0 HIGH / 0 CRITICAL, включая unfixed в записанной базе. Trivy DB SHA-256: `eff2b3060cad82e7d5574d7567c9eb7e7ad84b3071c736a2be91e2b20b71665f`. Это не отсутствие всех возможных уязвимостей. Build/donor images не объявлены чистыми; runtime сохраняет APK inventory скопированных native libraries. В Alpine проверен корректный Python fallback CRC32C, скорость не измерялась.

Новый scan относится к точному image ID и актуальной базе advisory. Команды воспроизведения — в [dependency guide](https://github.com/Artem7898/ai-agents-platform/blob/ff181cf1ea900f51a93cc7a115f04151a128d160/docs/security-dependency-checks.md); полный [пакет приёмки](https://github.com/Artem7898/ai-agents-platform/blob/ff181cf1ea900f51a93cc7a115f04151a128d160/docs/evidence/security-roadmap/README.md) содержит inventory и результаты.

## Что остаётся внешней приёмкой

Настоящий helpdesk/email, качество конкретных весов, клиентская выборка, экономия времени оператора, TLS/MFA, Redis connectivity, шифрование и backup restore/RPO/RTO не подтверждаются этим пакетом. Продолжение — в [границах реализации](https://github.com/Artem7898/ai-agents-platform/wiki/Roadmap-and-Limitations) и [эксплуатации](https://github.com/Artem7898/ai-agents-platform/wiki/Operations-and-Recovery).
