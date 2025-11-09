# Установка

Подробные инструкции по установке и управлению зависимостями.

## Зависимости
Зависимости перечислены в `requirements.txt` и/или в `setup.py`.

## Установка в виртуальном окружении

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## Установка из пакета (локально)

```powershell
pip install -e .
```

## Docker (если есть Dockerfile)

Если проект содержит Dockerfile, опишите здесь команды сборки и запуска контейнера.

```powershell
docker build -t telegramtextapp:latest .
docker run --env-file .env telegramtextapp:latest
```

(Если в репозитории нет Dockerfile — удалите этот раздел.)
