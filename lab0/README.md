# Лабораторная работа №0 – Свой сервис (Notes)

## 1. Задача
Собрать приложение, состоящее из трех частей:
- **Бэкенд**: любой язык (выбран Python + FastAPI). Должен уметь писать в БД и читать из неe.
- **Фронтенд**: простая страница (форма + список), которая ходит в бэкенд.
- **База данных**: отдельный сетевой сервис (выбран PostgreSQL). SQLite не используется.

**Результат**: приложение поднимается локально, запись, добавленная через фронт, сохраняется в БД и остается после перезагрузки страницы.

## 2. Архитектура решения

```text
Браузер (HTML/JS)
      | HTTP (fetch)
      V
Бэкенд (FastAPI, порт 8000)
      | TCP / SQL
      V
База данных (PostgreSQL, порт 5432)
```

- **Фронтенд**: HTML + JS + TailwindCSS (подключен через CDN). Отдается самим FastAPI по адресу `/`.
- **Бэкенд**: FastAPI. Реализованы эндпоинты `/api/notes` (GET, POST, DELETE), `/health` (проверка БД) и `/docs` (Swagger UI).
- **БД**: PostgreSQL 16, установлен как отдельная служба Windows. Общение с бэкендом по протоколу TCP (localhost:5432). Таблица `notes` создается автоматически при старте приложения.

## 3. Инструкция по запуску

### Требования
- Python 3.10+
- Установленный PostgreSQL 16 (запущен как служба)

### Шаг 1. Подготовка базы данных
Откройте `psql` (SQL Shell) под пользователем `postgres` и выполните:
```sql
CREATE USER appuser WITH PASSWORD 'apppassword';
CREATE DATABASE appdb OWNER appuser;
```

### Шаг 2. Настройка окружения
В папке `lab0` выполните:
```bash
python -m venv .venv
source .venv/Scripts/activate     # Для Windows (Git Bash)
# или .venv/bin/activate          # Для Linux/macOS

pip install -r requirements.txt
```

### Шаг 3. Настройка переменных окружения
Создайте файл `.env` в папке `lab0` (на основе `.env.example`) со следующими данными:
```env
DB_HOST=localhost
DB_PORT=5432
DB_NAME=appdb
DB_USER=appuser
DB_PASSWORD=apppassword
```

### Шаг 4. Запуск
```bash
uvicorn main:app --reload --port 8000
```
Приложение доступно по адресу: http://localhost:8000

## 4. Проверка работоспособности

## 4. Проверка работоспособности

| Действие | Ожидаемый результат | Доказательство |
| :--- | :--- | :--- |
| Открыть http://localhost:8000 | Отображается форма и список записей | ![Главная](screenshots/main.png) |
| Добавить запись и нажать F5 | Запись осталась на экране, так как сохранилась в БД | ![Главная](screenshots/main1.png) |
| Выполнить в терминале `psql -U appuser -d appdb -c "SELECT * FROM notes;"` | В консоли видны строки из таблицы `notes` | ![БД](screenshots/db.png) |
| Открыть http://localhost:8000/docs | Работает Swagger UI с описанием API | ![Swagger](screenshots/docs.png) |

## 5. Список эндпоинтов API

| Метод | URL | Описание |
| :--- | :--- | :--- |
| `GET` | `/` | Отдает HTML-страницу фронтенда |
| `GET` | `/api/notes` | Получить список всех записей из БД |
| `POST` | `/api/notes` | Добавить новую запись (принимает JSON `{"text": "..."}`) |
| `DELETE` | `/api/notes/{id}` | Удалить запись по ее ID |
| `GET` | `/health` | Healthcheck: проверяет подключение к PostgreSQL |
| `GET` | `/docs` | Автоматическая документация API (Swagger UI) |