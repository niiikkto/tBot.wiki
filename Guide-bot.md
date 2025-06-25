Конечно! Вот подробный разбор кода из файла `bot.py` для размещения на GitHub Wiki:

---

# Подробный разбор кода `bot.py`

## Оглавление
- [Общее описание](#общее-описание)
- [Импорт библиотек и настройка окружения](#импорт-библиотек-и-настройка-окружения)
- [Инициализация бота и переменных](#инициализация-бота-и-переменных)
- [Обработка команды `/start` и регистрация пользователя](#обработка-команды-start-и-регистрация-пользователя)
- [Функция регистрации имени пользователя](#функция-регистрации-имени-пользователя)
- [Главный обработчик сообщений](#главный-обработчик-сообщений)
- [Обработка пользовательских запросов](#обработка-пользовательских-запросов)
- [Взаимодействие с OpenRouter API](#взаимодействие-с-openrouter-api)
- [Работа с таблицей API-ключей](#работа-с-таблицей-api-ключей)
- [Запуск бота](#запуск-бота)

---

## Общее описание

`bot.py` — основной скрипт Telegram-бота для подбора фильмов, игр и книг по ключевым словам с помощью искусственного интеллекта (OpenRouter API). Бот поддерживает регистрацию пользователей и хранит их данные в базе SQLite.

---

## Импорт библиотек и настройка окружения

```python
import telebot
from telebot import types
import sqlite3
import requests
import os
from dotenv import load_dotenv
```
- **telebot, types** — работа с Telegram Bot API.
- **sqlite3** — взаимодействие с локальной базой данных.
- **requests** — HTTP-запросы к внешним API.
- **os, dotenv** — работа с переменными окружения.

```python
load_dotenv()
TELEGRAM_BOT_TOKEN = os.getenv("TELEGRAM_BOT_TOKEN")
OPENROUTER_API_KEY = os.getenv("OPENROUTER_API_KEY")
```
- Загружаются переменные окружения из файла `.env`.

---

## Инициализация бота и переменных

```python
bot = telebot.TeleBot(TELEGRAM_BOT_TOKEN)
user_data = {}
```
- Создаётся экземпляр бота.
- `user_data` — временное хранилище данных пользователя между шагами регистрации.

---

## Обработка команды `/start` и регистрация пользователя

```python
@bot.message_handler(commands=['start'])
def send_welcome(message):
    # Создание таблиц users и api, если их нет
    ...
    bot.send_message(message.chat.id, f"Привет, {message.from_user.first_name}! \nДавай зарегистрируемся. \nВведите имя:")
    bot.register_next_step_handler(message, name)
```
- При старте создаются таблицы `users` и `api` (если их нет).
- Пользователь получает приветствие и приглашение к регистрации.

---

## Функция регистрации имени пользователя

```python
def name(message):
    user_data[message.chat.id] = {'name': message.text.strip()}
    user_data[message.chat.id]['user_name'] = message.from_user.username
    ...
    # Проверка на уникальность user_name
    cursor.execute('SELECT id FROM users WHERE user_name = ?', (username,))
    result = cursor.fetchone()
    if result:
        bot.send_message(message.chat.id, "Вы уже зарегистрированы!")
    else:
        cursor.execute('INSERT INTO users (name, user_name) VALUES (?, ?)', (name, username))
        ...
        bot.send_message(message.chat.id, "Пользователь зарегистрирован!")
    ...
    # Отправка клавиатуры с кнопками
    ...
    bot.register_next_step_handler(message, on_click)
```
- Сохраняет имя и username пользователя.
- Проверяет, зарегистрирован ли пользователь.
- Добавляет нового пользователя в базу, если его нет.
- Отправляет клавиатуру с основными функциями.

---

## Главный обработчик сообщений

```python
@bot.message_handler()
def on_click(message):
    if message.text == 'Поиск фильмов':
        ...
        bot.register_next_step_handler(message, lambda msg: handle_query(msg, message.text))
    elif message.text == 'Поиск игр':
        ...
    elif message.text == 'Поиск книг':
        ...
    else:
        help_text = "Я бот с искусственным интеллектом..."
        bot.send_message(message.chat.id, help_text)
```
- Обрабатывает нажатия на кнопки.
- В зависимости от выбора пользователя, предлагает ввести ключевые слова для поиска фильмов, игр или книг.
- Для любого другого текста отправляет справку.

---

## Обработка пользовательских запросов

```python
def handle_query(message, query_type):
    try:
        bot.send_chat_action(message.chat.id, 'typing')
        # Формирование промпта для ИИ
        if query_type == 'Поиск фильмов':
            prompt = ...
        elif query_type == 'Поиск игр':
            prompt = ...
        elif query_type == 'Поиск книг':
            prompt = ...
        else:
            prompt = message.text
        response = query_openrouter(prompt)
        bot.reply_to(message, response)
    except Exception as e:
        ...
```
- Формирует промпт для ИИ в зависимости от типа запроса.
- Получает ответ от OpenRouter API.
- Отправляет результат пользователю.

---

## Взаимодействие с OpenRouter API

```python
def query_openrouter(prompt):
    url = "https://openrouter.ai/api/v1/chat/completions"
    headers = {
        "Authorization": f"Bearer {OPENROUTER_API_KEY}",
        "Content-Type": "application/json"
    }
    payload = {
        "model": "google/gemini-2.0-flash-001",
        "messages": [
            {"role": "system", "content": "..."},
            {"role": "user", "content": prompt}
        ],
        "temperature": 0.7,
        "max_tokens": 1000
    }
    try:
        response = requests.post(url, headers=headers, json=payload)
        response.raise_for_status()
        return response.json()["choices"][0]["message"]["content"]
    except Exception as e:
        ...
```
- Формирует и отправляет POST-запрос к OpenRouter API.
- Возвращает сгенерированный ИИ ответ.
- Обрабатывает ошибки (например, неверный API-ключ).

---

## Работа с таблицей API-ключей

```python
def insert_api_key(api_key):
    conn = sqlite3.connect('db/database.db', check_same_thread=False)
    cursor = conn.cursor()
    cursor.execute('INSERT INTO api (Api_key) VALUES (?)', (api_key,))
    conn.commit()
    cursor.close()
    conn.close()

# --- Вставка ключа в таблицу api ---
insert_api_key('sk-or-v1-...')
```
- Функция для добавления API-ключа в таблицу `api`.
- Вызывается при запуске скрипта (можно убрать или доработать для предотвращения дубликатов).

---

## Запуск бота

```python
print('Бот запущен!')
print(os.path.abspath('db/database.db'))
bot.polling(none_stop=True)
```
- Выводит информацию о запуске и пути к базе данных.
- Запускает бесконечный цикл обработки сообщений.

---

## Итог

- **bot.py** реализует Telegram-бота с регистрацией пользователей, поиском фильмов/игр/книг по ключевым словам и интеграцией с ИИ через OpenRouter API.
- Все данные пользователей и ключей хранятся в SQLite.
- Код легко расширяем и поддерживает обработку ошибок.

---

> Для вопросов и предложений — см. [README.md](../README.md) или обращайтесь к автору!
