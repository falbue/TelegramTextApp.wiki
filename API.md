# API и внутренняя структура

Опишите интерфейсы и важные модули проекта.

## Основные модули
- `TelegramTextApp/TTA.py` — основной входной скрипт
- `TelegramTextApp/update_bot.py` — обновления и обработчики
- `TelegramTextApp/inline_mode.py` — поддержка inline
- `TelegramTextApp/setup_menu.py` — установка меню
- `TelegramTextApp/utils/` — утилиты: `database.py`, `logger.py`, `utils.py`

## Публичные методы (если применимо)
Перечислите функции/классы, которые могут быть использованы внешним кодом и их контракт (вход/выход).

Пример:

- send_message(chat_id: int, text: str) -> bool — отправляет сообщение, возвращает успех/неудача

(Заполните детально, если есть API для остальных библиотек/сервисов.)