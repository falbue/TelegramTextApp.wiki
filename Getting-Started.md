# Быстрый старт

Короткая инструкция для запуска проекта локально.

## Предпосылки
- Python 3.8+ (или версия, указанная в `requirements.txt`)
- pip
- (опционально) virtualenv / venv

## Шаги
1. Клонируйте репозиторий:

```powershell
git clone https://github.com/falpin/TelegramTextApp.git
cd TelegramTextApp
```

2. Установите зависимости:

```powershell
python -m venv .venv; .\.venv\Scripts\Activate.ps1; pip install -r requirements.txt
```

3. Скопируйте пример конфигурации и настройте токен бота:

```powershell
cp examples\inputs\.env .env
# или редактируйте TelegramTextApp/template_config.json и TelegramTextApp/config.py
```

4. Запустите пример (примерный файл):

```powershell
python examples\inputs\main.py
```

## Что дальше
- Посмотрите `Usage.md` для более подробных сценариев.
- Примеры находятся в папке `examples/`.