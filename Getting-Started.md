# Быстрый старт

Короткая инструкция для запуска проекта локально.

## Предпосылки
- Python 3.8+ (или версия, указанная в `requirements.txt`)
- pip
- (опционально) virtualenv / venv

## Шаги
1. Клонируйте репозиторий:

```powershell
git clone https://github.com/falbue/TelegramTextApp.git
cd TelegramTextApp
```

2. Установите зависимости:

```powershell
python -m venv .venv; .\.venv\Scripts\Activate.ps1; pip install -r requirements.txt
```

3. Скопируйте пример конфигурации и настройте токен бота:

4. Запустите пример

```powershell
python examples\inputs\main.py
```

## Что дальше
- Примеры находятся в папке `examples/`.