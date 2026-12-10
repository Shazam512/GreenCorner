# 🏡 Зеленый Уголок — Веб-сайт агентства недвижимости

Веб-приложение для подбора, покупки и аренды жилой недвижимости. Сайт позволяет пользователям ознакомиться с каталогом доступных объектов, зарегистрировать личный кабинет и записаться на онлайн- или офлайн-консультацию со специалистом.

## ✨ Основные возможности

* **Главная страница (`index.html`)** — информация о компании, миссии и преимуществах работы.
* **Каталог недвижимости (`services.html`)** — разделы с объектами по категориям:
  * *Дома* (современные, загородные, энергоэффективные).
  * *Квартиры* (в центре города, с балконом, с готовым ремонтом).
  * *Аренда жилья* (краткосрочная и долгосрочная аренда квартир, домов и студий).
* **Система аккаунтов (`registration.html`, `login.html`)** — регистрация новых пользователей и авторизация с использованием PHP-сессий и безопасного хеширования паролей.
* **Запись на консультацию (`consultation.html`)** — выбор удобной даты и времени для встречи с экспертом.
* **Адаптивный дизайн (`style.css`)** — корректное отображение интерфейса на десктопных и мобильных устройствах.

## 🛠 Технологический стек

* **Frontend:** HTML5, CSS3 (Flexbox, Media Queries)
* **Backend:** PHP 7.4+ (MySQLi, Prepared Statements, Sessions)
* **База данных:** MySQL / MariaDB

## 📂 Структура проекта

```text
├── index.html          # Главная страница
├── services.html       # Каталог домов, квартир и объектов аренды
├── registration.html   # Страница регистрации
├── login.html          # Страница авторизации
├── consultation.html   # Форма записи на консультацию
├── register.php        # Обработчик регистрации пользователей
├── login.php           # Обработчик входа и инициализации сессии
├── schedule.php        # Обработчик сохранения записи на консультацию
├── style.css           # Таблица стилей и адаптивная верстка
└── fon/                # Директория с изображениями объектов и фоном
```

## 🚀 Установка и запуск локально

1. **Клонируйте репозиторий:**
   ```bash
   git clone https://github.com
   ```

2. **Настройте веб-сервер:**
   Переместите файлы проекта в корневую директорию вашего локального сервера (например, `htdocs` в XAMPP, `www` в OpenServer или `/var/www/html`).

3. **Создайте базу данных и таблицы:**
   Выполните следующий SQL-запрос в вашей СУБД (например, через phpMyAdmin):
   ```sql
   CREATE DATABASE real_estate_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   USE real_estate_db;

   CREATE TABLE users (
       id INT AUTO_INCREMENT PRIMARY KEY,
       name VARCHAR(100) NOT NULL,
       email VARCHAR(150) NOT NULL UNIQUE,
       password VARCHAR(255) NOT NULL,
       created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
   );

   CREATE TABLE consultations (
       id INT AUTO_INCREMENT PRIMARY KEY,
       consultation_date DATETIME NOT NULL,
       created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
   );
   ```

4. **Настройте подключение к БД:**
   Укажите актуальные параметры подключения (`host`, `username`, `password`, `database`) в файлах `login.php`, `register.php` и `schedule.php`.

5. **Запустите проект:**
   Откройте в браузере `http://localhost/путь-к-папке/index.html`.
