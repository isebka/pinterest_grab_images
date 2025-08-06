# Pinterest_grab_images

Утилита на Python для автоматического сбора изображений из вашего аккаунта Pinterest с помощью cookies.

[![Python](https://img.shields.io/badge/python-3.7%2B-blue)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

## Содержание

- [Описание](#описание)
- [Возможности](#возможности)
- [Требования](#требования)
- [Установка](#установка)
- [Конфигурация cookies](#конфигурация-cookies)
- [Использование](#использование)
- [Структура проекта](#структура-проекта)
- [Лицензия](#лицензия)

## Описание

Скрипт автоматически открывает Pinterest в безголовом режиме, применяет ваши cookies, прокручивает ленту и сохраняет уникальные изображения в папку `images/`. Подходит для резервного копирования ваших пинов или сбора вдохновения.

## Возможности

- Поддержка headless-режима через Playwright
- Загрузка уникальных изображений с разрешением 736×1308
- Лёгкая интеграция через JSON-файл cookies

## Требования

- Python 3.7 или выше
- Установленные пакеты:
  - `playwright`
  - `requests` (для вспомогательных утилит)

## Установка

1. Клонируйте репозиторий:
   ```bash
   git clone https://github.com/isebka/pinterest_grab_images.git
   cd pinterest_grab_images
   ```
2. Установите зависимости:
   ```bash
   pip install playwright requests
   ```
3. Установите браузеры для Playwright (один раз):
   ```bash
   playwright install
   ```

## Конфигурация cookies

Создайте или экспортируйте файл `cookies.json` в корне проекта со структурой:
```json
[
  {
    "name": "session_id",
    "value": "...",
    "domain": ".pinterest.com",
    "path": "/"
  }
]
```

## Использование

```bash
python main.py
```

После запуска все изображения сохранятся в папке `images/`.

## Структура проекта

```
REPO_ROOT/
├── main.py         # Основной скрипт сбора изображений
├── cookies.json    # Ваш файл cookies для доступа к Pinterest
├── images/         # Скачанные изображения
├── README.md       # Документация проекта
└── LICENSE         # Лицензия MIT
```

## Лицензия

Проект распространяется под лицензией MIT. Подробности в файле `LICENSE`.
