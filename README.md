# Конференции.РФ

Учебный проект портала бронирования помещений для конференций. Пользователи могут оставлять заявки на аренду помещений, администратор — управлять заявками и помещениями.

## Запуск
```bash
php -S localhost:8000 -t public
Открыть в браузере: http://localhost:8000

---

### Структура проекта
conferences/
├── public/ ← корень сайта (доступен из браузера)
│ ├── index.php ← главная страница
│ ├── css/style.css
│ ├── js/
│ └── img/
├── src/ ← классы приложения (namespace App)
│ ├── bootstrap.php ← автозагрузка, сессия, функция e()
│ └── Db.php ← класс подключения к БД
├── views/ ← шаблоны страниц
│ ├── header.php
│ └── footer.php
├── config/
│ ├── local.php ← параметры подключения (НЕ в Git)
│ └── local.example.php ← образец
├── sql/
│ ├── schema.sql ← создание таблиц
│ ├── seed.sql ← начальные данные справочников
│ └── beauty.sql ← доп. задание: салон красоты
├── bin/
│ └── create_admin.php ← скрипт создания администратора
├── docs/
│ ├── db-design.md ← проектирование БД
│ ├── sql-checks.md ← проверочные запросы
│ └── er.png ← ER-диаграмма
├── README.md
└── .gitignore

## База данных
### Таблицы
roles — справочник ролей (user, admin)
users — пользователи портала
rooms — справочник помещений
payment_methods — способы оплаты
statuses — статусы заявок
bookings — заявки на бронирование
reviews — отзывы о мероприятиях

### Связи
users.role_id → roles.id
bookings.user_id → users.id
bookings.room_id → rooms.id
bookings.payment_method_id → payment_methods.id
bookings.status_id → statuses.id
reviews.booking_id → bookings.id (1:1)

## Проверка окружения
Первый запуск public/index.php проверяет версию PHP, наличие драйвера pdo_mysql и подключение к базе данных. Если страница открывается и показывает «База данных доступна» — окружение настроено верно.

### Тестирование
1 - Изменить пароль в config/local.php на неверный
2 - Обновить страницу — должно появиться короткое сообщение об ошибке без деталей подключения
3 - Вернуть правильный пароль

### Проверка экранирования
1 - INSERT INTO rooms (name) VALUES ('<b>Тест</b>');
2 - На главной странице текст <b>Тест</b> должен отображаться как обычный текст, а не как жирный.
3 - DELETE FROM rooms WHERE name = '<b>Тест</b>';