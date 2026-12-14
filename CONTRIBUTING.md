 1. Стиль кода

 Отступы и форматирование
- Python: 4 пробела, максимальная длина строки 100 символов
- TypeScript/JavaScript: 4 пробела, максимальная длина строки 120 символов
- SQL: 2 пробела для вложенных запросов
- Кодировка всех файлов: UTF-8, перенос строк: LF

 Инструменты форматирования
- Python: Black (форматирование), isort (сортировка импортов), flake8
- TypeScript: Prettier + ESLint

 2. Именование

 Файлы и директории
- Все имена файлов и папок в snake_case: order_service.py, time_slot_model.py
- Директории тоже в snake_case: app/services/, tests/unit/

 Переменные и функции
- Python: snake_case для переменных и функций (get_order_by_id, slot_capacity)
- TypeScript: camelCase для переменных и функций (getOrderById, slotCapacity)
- Классы в обоих языках: PascalCase (OrderService, TimeSlotValidator)
- Константы: UPPER_SNAKE_CASE (MAX_ORDERS_PER_SLOT = 200, SPONTANEOUS_DISH_PERCENTAGE = 0.20)

 База данных
- Таблицы: множественное число, snake_case (orders, order_items, time_slots, dishes)
- Поля: snake_case (created_at, slot_time, total_amount, is_available)
- Индексы: idx_название_таблицы_название_поля (idx_orders_slot_time)
- Внешние ключи: fk_название_таблицы_ссылка (fk_order_items_order_id)

 API-эндпоинты
- RESTful стиль, множественное число для ресурсов: /api/v1/orders, /api/v1/users, /api/v1/time-slots
- Версионирование через префикс /api/v1/
- Действия через глаголы в подмаршрутах: POST /api/v1/orders/{id}/confirm, POST /api/v1/orders/{id}/cancel

 Git-ветки
- feature/название-фичи: feature/slot-ordering, feature/qr-scanner, feature/ai-demand-analysis
- bugfix/название-бага: bugfix/fix-slot-overbooking
- hotfix/название: hotfix/terminal-offline-mode
- refactor/название: refactor/database-query-optimization

3. Коммиты
Используем Conventional Commits. Формат: тип(scope): описание на русском или английском.
Типы: feat (новая фича), fix (баг), docs (документация), refactor (рефакторинг), test (тесты), chore (зависимости).

Базовый класс AppError, от которого наследуются:
- ValidationError — некорректные данные на входе (email без @, пароль короче 8 символов)
- SlotNotAvailableError — слот заполнен (кухня физически не может собрать больше 200 заказов)
- DishOutOfStockError — блюдо закончилось, предложить альтернативу
- InsufficientBalanceError — на виртуальном кошельке меньше, чем сумма заказа
- OrderNotFoundError — заказ не найден по ID
- TerminalOfflineError — терминал QR-сканера не подключён к сети
- SubscriptionExpiredError — подписка на обеды истекла

Логирование
- Уровни: DEBUG, INFO, WARNING, ERROR, CRITICAL
- INFO — штатные операции: создание заказа, оплата, выдача по бейджу
- WARNING — нештатные, но обрабатываемые ситуации: попытка заказать на заполненный слот, сканирование повреждённого QR-кода
- ERROR — сбои, требующие вмешательства: падение платёжного шлюза, потеря связи с БД
- CRITICAL — терминалы столовой полностью недоступны, нужен резервный процесс выдачи по фамилии и номеру телефона
- Логи пишутся в файл app.log и в stdout, формат: время — модуль — уровень — сообщение

5. Pull Request

Правила
- PR создаётся из feature-ветки в develop
- Максимальный размер одного PR — 400 строк изменений
- Обязательны минимум 2 подтверждения от членов команды
- Все тесты в CI должны быть зелёными перед мержем
- В описании PR указываются: что сделано, какие сценарии протестированы (Happy Path, Negative, Edge Case), связанные задачи


6. Структура проекта

app/api/v1 — контроллеры эндпоинтов (orders.py, users.py, payments.py, time_slots.py)
app/models — SQLAlchemy-модели (order.py, dish.py, time_slot.py, subscription.py)
app/schemas — Pydantic-схемы для валидации запросов и ответов
app/services — бизнес-логика (order_service.py, wallet_service.py, ai_demand_service.py)
app/core — конфигурация, безопасность, настройки
app/exceptions — кастомные классы ошибок
tests/unit — модульные тесты
tests/integration — интеграционные тесты
tests/e2e — сквозные сценарии
