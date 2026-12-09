# Установка на Windows 11

**Русский** | [English](https://github.com/Artem7898/ai-agents-platform/wiki/Installation-Windows-11-EN)

Поддерживаемый локальный вариант: Python web и worker работают нативно в
Windows; PostgreSQL, Redis и Ollama — в Linux-контейнерах Docker Desktop с WSL2.
Это среда разработки и демонстрации. Публичный сервер требует отдельной
[эксплуатационной приёмки](https://github.com/Artem7898/ai-agents-platform/wiki/Operations-and-Recovery).

## Что проверено

Native Windows CI проверяет PowerShell, установку locked-зависимостей, 9 тестов
конфигурации/runtime, импорт web/worker, сохранение hashes после checkout и
запуск многоязычного оценщика. В записанном прогоне использовался Windows Server
2025 runner, Python 3.12.15 и Django 5.2.20. Это не ручная приёмка конкретного
Windows 11 компьютера, Docker Desktop или GPU-драйвера.

## 1. Подготовка компьютера

Нужны обновлённая Windows 11, аппаратная виртуализация, WSL2, Docker Desktop
с **Linux containers**, Git for Windows, PowerShell 7, Node.js 24 и uv.

При использовании winget проверьте предлагаемых издателей и лицензии:

```powershell
winget install --exact --id Git.Git
winget install --exact --id Microsoft.PowerShell
winget install --exact --id OpenJS.NodeJS.LTS
winget install --exact --id astral-sh.uv
winget install --exact --id Docker.DockerDesktop
```

Откройте новый PowerShell 7 после установки и запустите Docker Desktop:

```powershell
git --version
uv --version
node --version
npm --version
docker version
docker compose version
```

Требуется Node **24**. Если пакет `OpenJS.NodeJS.LTS` уже устанавливает другую
LTS-ветку, выберите официальный дистрибутив Node 24. Compose должен поддерживать
`up --wait`. Доступной RAM должно хватать одновременно для БД и модели;
скачивание весов ещё не подтверждает возможность инференса.

## 2. Установка из исходников

```powershell
git clone https://github.com/Artem7898/ai-agents-platform.git
Set-Location ai-agents-platform
pwsh -NoProfile -ExecutionPolicy Bypass -File .\scripts\windows\Setup.ps1
.\.venv\Scripts\python.exe manage.py createsuperuser
```

`ExecutionPolicy Bypass` относится только к данному процессу запуска просмотренного
скрипта. Системная политика не изменяется. Setup:

1. Сохраняет существующий `.env` либо создаёт новый с уникальными локальными
   паролями и ACL для текущего пользователя.
2. Устанавливает Python 3.12 и зависимости через `uv sync --frozen --extra dev`.
3. Устанавливает npm-зависимости и собирает интерфейс.
4. Поднимает локальные PostgreSQL/Redis/Ollama, выполняет проверки, миграции и
   `collectstatic`.
5. Записывает `deploy/windows/reports/runtime-manifest.json`.

Существующий `.env` не переписывается. Если он описывает другую БД или среду,
проверьте параметры **до Setup**: выбранное подключение будет использоваться
командой миграций. Не направляйте локальный установщик на production.

Параметры `-SkipInfrastructure` и `-SkipFrontend` предназначены для уже
подготовленных сервисов/сборки. Они не создают замену пропущенным компонентам.
Для опциональных AWS/GCP SDK см. [Конфигурация](https://github.com/Artem7898/ai-agents-platform/wiki/Configuration-and-Secrets).

## 3. Запуск отдельных процессов

Первый терминал, из корня рабочей копии:

```powershell
pwsh -NoProfile -ExecutionPolicy Bypass -File .\scripts\windows\Start.ps1 -Service Web
```

Второй терминал, та же рабочая копия и конфигурация:

```powershell
pwsh -NoProfile -ExecutionPolicy Bypass -File .\scripts\windows\Start.ps1 -Service Worker
```

Проверка конфигурации и уже запущенного web:

```powershell
pwsh -NoProfile -ExecutionPolicy Bypass -File .\scripts\windows\Start.ps1 -Service Check
Invoke-RestMethod http://127.0.0.1:8010/ready/
```

Откройте `http://127.0.0.1:8010/console/` и войдите Django-пользователем.
[Экран triage](https://github.com/Artem7898/ai-agents-platform/wiki/Triage-Guide) расположен по `/console/triage/` после включения
демонстрации и подготовки workflow. `http://127.0.0.1:11436/v1` — API Ollama,
а не страница интерфейса; ответ 404 на его корневой путь не означает сбой модели.

## Совпадение версий

Start сравнивает текущие Git SHA, hash исходников и `uv.lock`, версии Python и
Django с manifest, созданным Setup. После обновления кода, интерпретатора,
зависимостей или bundle остановите **оба** процесса и повторите Setup.
Системные переменные окружения имеют приоритет над `.env`; не запускайте web и
worker с различающимися overrides.

Файлы evidence и JSON fixtures закреплены как LF в `.gitattributes`. Это
сохраняет fingerprints при `core.autocrlf=true`; не преобразовывайте переносы
строк этих файлов вручную.

## Модель и ограничения демонстрации

```powershell
docker compose --env-file .env -f deploy/windows/compose.yaml exec -T ollama ollama pull qwen2.5:3b
```

Для вымышленных заявок задайте в локальном `.env` `DEMO_TRIAGE_ENABLED=true`,
перезапустите web/worker и следуйте [Triage Guide](https://github.com/Artem7898/ai-agents-platform/wiki/Triage-Guide) с endpoint
`http://127.0.0.1:11436/v1`. Используйте фактическое имя оператора и обязательный
structured-output probe. Модель `7b` может не поместиться в доступную память.

В PowerShell переменные задаются как `$env:DEMO_TRIAGE_ENABLED = 'true'`, а перенос
строки — обратной кавычкой. Bash `export`, `timeout`, `kill -9` и путь
`.venv/bin/python` в нативном Windows не работают. Доказательный POSIX SIGKILL
сценарий запускайте в Linux/WSL2. `Stop-Process` не подтверждает прохождение
Linux crash-harness.

## Порты и остановка

| Сервис | Локальный порт |
| --- | --- |
| Web | `8010` |
| PostgreSQL | `55434` |
| Redis | `56380` |
| Ollama | `11436` |

При конфликте web-порта:

```powershell
Get-NetTCPConnection -LocalPort 8010 -ErrorAction SilentlyContinue
pwsh -NoProfile -ExecutionPolicy Bypass -File .\scripts\windows\Start.ps1 -Service Web -Port 8011
```

Ctrl+C останавливает соответствующий процесс. Для остановки инфраструктуры:

```powershell
docker compose --env-file .env -f deploy/windows/compose.yaml stop
```

Volumes БД и моделей сохраняются. Не используйте `down -v` как способ исправить
ошибку запуска: эта команда удаляет данные.

## Исходники

- [Setup/Start и manifest](https://github.com/Artem7898/ai-agents-platform/tree/ff181cf1ea900f51a93cc7a115f04151a128d160/scripts/windows).
- [Windows Compose](https://github.com/Artem7898/ai-agents-platform/blob/ff181cf1ea900f51a93cc7a115f04151a128d160/deploy/windows/compose.yaml).
- [Windows CI](https://github.com/Artem7898/ai-agents-platform/blob/ff181cf1ea900f51a93cc7a115f04151a128d160/.github/workflows/windows.yml).
