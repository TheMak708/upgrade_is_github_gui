# upgrade_is_github_gui

Утилита на OneScript для типовых операций с расширениями 1С.

Проект поддерживает два равноправных режима:

- `run_gui.os` — работа через форму (windows);
- `run_cli.os` — запуск через командную строку (удобно для macOS/Linux и автоматизации).

## Возможности

- клонирование Git-репозитория (включая приватные через токен);
- загрузка расширения из XML в базу 1С;
- загрузка из XML + проверка + обновление + выгрузка `.cfe`;
- выгрузка расширения в `.cfe`.

Если выбрано несколько действий, они выполняются последовательно.  
Общий результат считается успешным только если **все** выбранные действия завершились успешно.

## Структура проекта

- `run_gui.os` — GUI-точка входа;
- `run_cli.os` — CLI-точка входа;
- `Modules/GitClone.os` — Git-операции и валидация параметров;
- `Modules/ScriptsForConfiguration.os` — операции с конфигурацией 1С через `v8runner`;
- `Modules/gui/ErrorsForm.os` — диалоги ошибок заполнения полей и выбора пользователя GUI;
- `Modules/log.os` — логирование в консоль и файл.

## Требования

- [OneScript (oscript)](https://oscript.io/)
- Git в `PATH`
- библиотеки OneScript:
  - `gui` (нужна только для GUI-режима);
  - `v8runner`;
- доступная платформа 1С (по умолчанию используется `8.3.27`).

## Запуск GUI

Из корня проекта:

```bash
oscript run_gui.os
```

В форме доступны действия:

- `Выполнить Clone git`
- `Обновить расширение из XML и выгрузить cfe`
- `Обновить расширение из XML`
- `Выгрузить расширение в файл .cfe`

## Запуск CLI

Команды — одно слово без префикса `--`. Параметры по-прежнему в виде `--имя значение`.

Обзор:

```bash
oscript run_cli.os --help
```

Пример вывода справки по определенной команде (oscript run_cli.os <команда> --help):

```bash
oscript run_cli.os clone --help
```

Без аргументов выводится одна строка с подсказкой открыть `--help`.

Поддерживаемые команды:

- `clone`
- `updateexport` (загрузка из XML + выгрузка `.cfe`)
- `update`
- `export`

Основные параметры:

- Git: `--repo`, `--target-path`, `--branch`, `--github-token`
- 1С: `--xml-path`, `--output-path`, `--extension-name`, `--base-path`, `--base-user`, `--base-password`, `--platform-version`

Примеры:

```bash
# 1) Clone публичного репозитория
oscript run_cli.os clone \
  --repo https://github.com/user/repo.git \
  --target-path /tmp/repo \
  --branch main

# 2) Clone приватного репозитория
oscript run_cli.os clone \
  --repo https://github.com/user/private-repo.git \
  --target-path /tmp/private-repo \
  --branch develop \
  --github-token ghp_xxxxxxxxxxxxxxxxxxxx

# 3) Обновление расширения из XML
oscript run_cli.os update \
  --xml-path /tmp/xml-extension \
  --extension-name Монитор \
  --base-path /F:/path/to/base \
  --base-user "Администратор" \
  --base-password "" \
  --platform-version 8.3.27

# 4) Выгрузка расширения в .cfe
oscript run_cli.os export \
  --output-path /tmp/cfe \
  --extension-name Монитор \
  --base-path /F:/path/to/base \
  --base-user "Администратор" \
  --base-password "" \
  --platform-version 8.3.27

# 5) Обновить из XML и сразу выгрузить .cfe
oscript run_cli.os updateexport \
  --xml-path /tmp/xml-extension \
  --output-path /tmp/cfe \
  --extension-name Монитор \
  --base-path /F:/path/to/base \
  --base-user "Администратор" \
  --base-password "" \
  --platform-version 8.3.27
```

## Логирование

Логи пишутся в `logs/`:

- файл за день: `logs/app_YYYY-MM-DD.log`;
- сообщения дублируются в консоль (`Сообщить`).

Формат записи:

`yyyy-MM-dd HH:mm:ss | <УРОВЕНЬ> | <ИСТОЧНИК> | <СООБЩЕНИЕ>`

Уровни: `ИНФО`, `ПРЕДУПРЕЖДЕНИЕ`, `ОШИБКА`.

## Примечания

- Для токена ожидается `https`-URL репозитория.
- При пустой ветке используется `main`.
