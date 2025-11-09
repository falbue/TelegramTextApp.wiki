# Конфигурация

Опишите параметры конфигурации, примеры `.env` и `template_config.json`.

## Основные параметры
- TELEGRAM_TOKEN — токен бота
- DATABASE_URL — (если используется) строка подключения к БД
- LOG_LEVEL — уровень логирования (INFO/DEBUG)

## Пример .env

```
TELEGRAM_TOKEN=ваш_токен
LOG_LEVEL=INFO
```

## `TelegramTextApp/template_config.json`

Опишите здесь поля и их назначение. Пример:

```json
{
  "bot_name": "TelegramTextApp",
  "inline_mode": true,
  "templates": {
    "default": "template.txt"
  }
}
```

## Где менять
- `TelegramTextApp/config.py` — точки входа для чтения конфига
- `template_config.json` — шаблон конфигурации, который можно переопределять

Добавьте сюда примеры, специфичные для вашего проекта (пути к файлам, форматы шаблонов и т.д.).