# upgrade_is_github_gui

Небольшая GUI-утилита на OneScript для типовых операций при работе с расширениями 1С.

- клонирование Git-репозитория (в том числе приватного через токен);
- загрузка расширения из XML в базу 1С;
- загрузка из XML + проверка + обновление + выгрузка `.cfe`.

Проект построен вокруг формы в `main.os`, а бизнес-логика вынесена в модули из `Modules`.

## Что делает приложение

В форме доступны 4 независимых действия (чекбоксы):

- `Выполнить Clone git`  
  Вызывает `GitClone.Основная(...)` и выполняет `git clone -b <ветка>`.
- `Обновить расширение из XML и выгрузить cfe`  
  Вызывает `ScriptsForConfiguration.ОбновитьИзXMLИВыгрузитьРасширение(...)`.
- `Обновить расширение из XML`  
  Вызывает `ScriptsForConfiguration.ЗагрузитьРасширениеИзФайлов(...)`.
- `Выгрузить расширение в файл .cfe`  
  Вызывает `ScriptsForConfiguration.ВыгрузитьРасширениеВФайл(...)`.

Если не заполнены обязательные поля, показываются диалоги ошибок из `Modules/gui/ErrorsForm.os`.

Если отмечено несколько действий, они выполняются последовательно.  
Итоговый статус считается успешным только если **все** выбранные действия завершились успешно.

## Структура

- `main.os` — создание формы, поля ввода, кнопка `Выполнить`, маршрутизация по выбранным действиям.
- `Modules/GitClone.os` — клонирование репозитория.
- `Modules/ScriptsForConfiguration.os` — операции с расширением через `v8runner`.
- `Modules/gui/ErrorsForm.os` — предупреждающие диалоги для пользователя.
- `Modules/log.os` — простое логирование в файл и в консоль.
- `run_cli.os` — CLI-точка входа для запуска без GUI.

## Требования

- [OneScript (oscript)](https://oscript.io/)
- Git в `PATH`
- Библиотеки OneScript:
  - `gui`
  - `v8runner`
- Доступная платформа 1С (в проекте сейчас используется `8.3.27`)

## Запуск

Из корня проекта:

```bash
oscript main.os
```

После запуска откроется форма, где нужно:

1. отметить нужные действия (чекбоксы);
2. заполнить соответствующие поля;
3. нажать `Выполнить`.

### CLI-режим (для macOS/Linux без GUI)

Если модуль `gui` недоступен, используйте:

```bash
oscript run_cli.os --help
```

Пример клонирования:

```bash
oscript run_cli.os --clone --repo https://github.com/user/repo.git --target-path /tmp/repo --branch main
```

Примеры использования CLI:

```bash
# 1) Только clone публичного репозитория
oscript run_cli.os --clone \
  --repo https://github.com/user/repo.git \
  --target-path /tmp/repo \
  --branch main

# 2) Clone приватного репозитория с токеном
oscript run_cli.os --clone \
  --repo https://github.com/user/private-repo.git \
  --target-path /tmp/private-repo \
  --branch develop \
  --github-token ghp_xxxxxxxxxxxxxxxxxxxx

# 3) Только обновление расширения из XML
oscript run_cli.os --update \
  --xml-path /tmp/xml-extension \
  --extension-name Монитор \
  --base-path /FC:/path/to/base \
  --base-user "Администратор" \
  --base-password "" \
  --platform-version 8.3.27

# 4) Только выгрузка расширения в .cfe
oscript run_cli.os --export \
  --output-path /tmp/cfe \
  --extension-name Монитор \
  --base-path /FC:/path/to/base \
  --base-user "Администратор" \
  --base-password "" \
  --platform-version 8.3.27

# 5) Обновить из XML и сразу выгрузить .cfe
oscript run_cli.os --update-and-export \
  --xml-path /tmp/xml-extension \
  --output-path /tmp/cfe \
  --extension-name Монитор \
  --base-path /FC:/path/to/base \
  --base-user "Администратор" \
  --base-password "" \
  --platform-version 8.3.27

# 6) Комбинированный запуск нескольких действий за один вызов
oscript run_cli.os --clone --update-and-export \
  --repo https://github.com/user/repo.git \
  --target-path /tmp/repo \
  --branch main \
  --xml-path /tmp/repo/src/xml \
  --output-path /tmp/cfe \
  --extension-name Монитор \
  --base-path /FC:/path/to/base \
  --base-user "Администратор" \
  --base-password "" \
  --platform-version 8.3.27
```

## Логирование

Логи пишутся в каталог `logs/`:

- файл за день: `logs/app_YYYY-MM-DD.log`
- дополнительно сообщения дублируются в консоль (`Сообщить`)

Формат строки:

`yyyy-MM-dd HH:mm:ss | <УРОВЕНЬ> | <ИСТОЧНИК> | <СООБЩЕНИЕ>`

Уровни: `ИНФО`, `ПРЕДУПРЕЖДЕНИЕ`, `ОШИБКА`.

## Примечания по настройке 1С

Контекст конфигуратора задается в форме приложения:

- путь к базе (`/F` или `/FC`);
- пользователь;
- пароль (опционально);
- версия платформы.

Значения по умолчанию можно изменить перед запуском сценариев.

## Примечания по Git

- Для приватного репозитория заполните поле `Git токен`.
- Для токена ожидается `https`-URL репозитория.
- При пустой ветке используется `main`.
