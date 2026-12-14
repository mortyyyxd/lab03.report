# Лабораторна робота 03. Модифікація даних та транзакції

**Студент:** Пахольчук Максим, група ІПЗ-33
**Рівень складності:** 3 (високий)
**СУБД:** PostgreSQL (Docker-контейнер)
**База даних:** `library_lab3` (система управління бібліотекою)

## 0. Підготовка середовища

```bash
# Запуск PostgreSQL у Docker
docker run --name pg-lab3 -e POSTGRES_PASSWORD=secret -p 5432:5432 -d postgres:16

# Підключення
docker exec -it pg-lab3 psql -U postgres
```

```sql
CREATE DATABASE library_lab3;
\c library_lab3
```

> **Зауваження до коду з методички, виправлені у звіті:**
> 1. `LASTVAL()` повертає останнє значення **будь-якої** послідовності в сесії. Після вставки книги він поверне `book_id`, а не `author_id`. Тому скрізь, де потрібен ID автора, використано `currval('authors_author_id_seq')` або `RETURNING`.
> 2. `UPDATE books b SET b.available_copies ...` і `DELETE l FROM ... INNER JOIN` це синтаксис MySQL. У PostgreSQL використовується `UPDATE ... FROM` (без псевдоніма в `SET`) та `DELETE ... USING`.
> 3. У методичці два тригери називаються `books_audit_trigger` на одній таблиці (спроба створити другий дасть помилку), тому використано одну узагальнену функцію аудиту.
> 4. Функції тригерів зроблено `SECURITY DEFINER`, щоб користувачі з обмеженими правами (рівень 3) могли змінювати `books`, не маючи прямого доступу до таблиць аудиту.

---

## 1. Рівень 1

### 1.1 Структура бази даних

```sql
-- Автори
CREATE TABLE authors (
    author_id  SERIAL PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name  VARCHAR(50) NOT NULL,
    birth_year INTEGER CHECK (birth_year >= 1000 AND birth_year <= EXTRACT(YEAR FROM CURRENT_DATE)),
    country    VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Книги
CREATE TABLE books (
    book_id          SERIAL PRIMARY KEY,
    isbn             VARCHAR(17) UNIQUE NOT NULL,
    title            VARCHAR(200) NOT NULL,
    author_id        INTEGER NOT NULL,
    publication_year INTEGER CHECK (publication_year >= 1450),
    genre            VARCHAR(50),
    total_copies     INTEGER DEFAULT 1 CHECK (total_copies >= 0),
    available_copies INTEGER DEFAULT 1 CHECK (available_copies >= 0),
    created_at       TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (author_id) REFERENCES authors(author_id) ON DELETE RESTRICT,
    CHECK (available_copies <= total_copies)
);

-- Читачі
CREATE TABLE readers (
    reader_id           SERIAL PRIMARY KEY,
    first_name          VARCHAR(50) NOT NULL,
    last_name           VARCHAR(50) NOT NULL,
    email               VARCHAR(100) UNIQUE NOT NULL,
    phone               VARCHAR(20),
    library_card_number VARCHAR(20) UNIQUE NOT NULL,
    registration_date   DATE DEFAULT CURRENT_DATE,
    status              VARCHAR(20) DEFAULT 'Active' CHECK (status IN ('Active', 'Blocked', 'Inactive'))
);

-- Видачі книг
CREATE TABLE lendings (
    lending_id   SERIAL PRIMARY KEY,
    book_id      INTEGER NOT NULL,
    reader_id    INTEGER NOT NULL,
    lending_date DATE DEFAULT CURRENT_DATE,
    due_date     DATE NOT NULL,
    return_date  DATE,
    FOREIGN KEY (book_id)   REFERENCES books(book_id)     ON DELETE RESTRICT,
    FOREIGN KEY (reader_id) REFERENCES readers(reader_id) ON DELETE RESTRICT,
    CHECK (due_date > lending_date),
    CHECK (return_date IS NULL OR return_date >= lending_date)
);
```

**Обґрунтування обмежень:**

| Обмеження | Де | Навіщо |
|---|---|---|
| `PRIMARY KEY` | усі таблиці | унікальна ідентифікація запису |
| `FOREIGN KEY ... RESTRICT` | `books→authors`, `lendings→books/readers` | не можна видалити автора з книгами або книгу з історією видач |
| `UNIQUE` | `isbn`, `email`, `library_card_number` | заборона дублікатів |
| `CHECK` | роки, кількість примірників, статус, дати | відсікання нісенітних значень (відємні копії, повернення раніше видачі) |
| `NOT NULL` | імена, ISBN, назва, `due_date` | обов'язкові дані |

### 1.2 Додавання даних (INSERT)

```sql
INSERT INTO authors (first_name, last_name, birth_year, country) VALUES
    ('Тарас',    'Шевченко',     1814, 'Україна'),
    ('Іван',     'Франко',       1856, 'Україна'),
    ('Леся',     'Українка',     1871, 'Україна'),
    ('Михайло',  'Коцюбинський', 1864, 'Україна'),
    ('Панас',    'Мирний',       1849, 'Україна');

INSERT INTO books (isbn, title, author_id, publication_year, genre, total_copies, available_copies) VALUES
    ('978-966-03-4561-2', 'Кобзар',                           1, 1840, 'Поезія',          10, 8),
    ('978-966-03-4562-9', 'Захар Беркут',                     2, 1883, 'Історична проза',  5, 4),
    ('978-966-03-4563-6', 'Лісова пісня',                     3, 1911, 'Драма',            7, 7),
    ('978-966-03-4564-3', 'Тіні забутих предків',             4, 1911, 'Повість',          6, 5),
    ('978-966-03-4565-0', 'Хіба ревуть воли, як ясла повні',  5, 1880, 'Повість',          4, 4);

INSERT INTO readers (first_name, last_name, email, phone, library_card_number) VALUES
    ('Олена',  'Петренко',  'olena.petrenko@email.com',   '+380501234567', 'LIB-2024-001'),
    ('Андрій', 'Коваленко', 'andrii.kovalenko@email.com', '+380502345678', 'LIB-2024-002'),
    ('Марія',  'Сидоренко', 'maria.sydorenko@email.com',  '+380503456789', 'LIB-2024-003'),
    ('Іван',   'Мельник',   'ivan.melnyk@email.com',      '+380504567890', 'LIB-2024-004');
```

**Перевірка роботи обмежень (кожен запит має завершитися помилкою):**

```sql
-- UNIQUE: дублікат ISBN
INSERT INTO books (isbn, title, author_id) VALUES ('978-966-03-4561-2', 'Дублікат', 1);
-- ERROR: duplicate key value violates unique constraint "books_isbn_key"

-- FOREIGN KEY: неіснуючий автор
INSERT INTO books (isbn, title, author_id) VALUES ('978-966-03-9999-9', 'Без автора', 999);
-- ERROR: violates foreign key constraint "books_author_id_fkey"

-- CHECK: доступних копій більше, ніж усього
INSERT INTO books (isbn, title, author_id, total_copies, available_copies)
VALUES ('978-966-03-9998-2', 'Помилка копій', 1, 2, 5);
-- ERROR: violates check constraint "books_check"

-- CHECK: некоректний статус читача
INSERT INTO readers (first_name, last_name, email, library_card_number, status)
VALUES ('Тест', 'Тестовий', 't@t.com', 'LIB-X', 'Deleted');
-- ERROR: violates check constraint "readers_status_check"
```

### 1.3 Безпечне оновлення (UPDATE)

```sql
-- 1) Спочатку SELECT з тією самою умовою: що саме буде змінено
SELECT book_id, title, available_copies FROM books WHERE book_id = 1;

-- 2) UPDATE з WHERE і захисним умовою available_copies > 0, RETURNING показує результат одразу
UPDATE books
SET available_copies = available_copies - 1
WHERE book_id = 1 AND available_copies > 0
RETURNING book_id, title, available_copies;

-- 3) Оновлення кількох полів читача
UPDATE readers
SET email = 'olena.new@email.com', phone = '+380509999999'
WHERE reader_id = 1
RETURNING reader_id, email, phone;

-- 4) Оновлення через підзапит: класичні автори (народжені до 1860) -> жанр "Класика"
SELECT book_id, title FROM books
WHERE author_id IN (SELECT author_id FROM authors WHERE birth_year < 1860);

UPDATE books
SET genre = 'Класика'
WHERE author_id IN (SELECT author_id FROM authors WHERE birth_year < 1860)
  AND genre IN ('Поезія', 'Історична проза')
RETURNING book_id, title, genre;
```

### 1.4 Простa транзакція: видача книги

```sql
BEGIN;

INSERT INTO lendings (book_id, reader_id, due_date)
VALUES (2, 1, CURRENT_DATE + INTERVAL '14 days');

UPDATE books
SET available_copies = available_copies - 1
WHERE book_id = 2 AND available_copies > 0;

-- Перевірка до підтвердження
SELECT * FROM lendings WHERE lending_id = currval('lendings_lending_id_seq');
SELECT book_id, available_copies FROM books WHERE book_id = 2;

COMMIT;
```

Обидві зміни (запис про видачу і зменшення лічильника) або фіксуються разом, або не фіксуються взагалі (**атомарність**).

### 1.5 Демонстрація ROLLBACK

**Приклад 1: ручний відкат**

```sql
BEGIN;
DELETE FROM lendings;                      -- «випадково» видалили все
SELECT COUNT(*) FROM lendings;             -- 0
ROLLBACK;                                  -- змінили рішення
SELECT COUNT(*) FROM lendings;             -- дані повернулися
```

**Приклад 2: відкат після помилки, атомарність у дії**

```sql
BEGIN;

UPDATE books SET available_copies = available_copies - 1 WHERE book_id = 3;   -- успішно

-- Помилка: due_date раніше за lending_date порушує CHECK
INSERT INTO lendings (book_id, reader_id, lending_date, due_date)
VALUES (3, 2, CURRENT_DATE, CURRENT_DATE - 1);
-- ERROR: violates check constraint. Транзакція переходить у стан "aborted"

ROLLBACK;

SELECT available_copies FROM books WHERE book_id = 3;   -- 7, перший UPDATE теж скасовано
```

**Приклад 3: порушення FOREIGN KEY**

```sql
BEGIN;
DELETE FROM authors WHERE author_id = 1;    -- ERROR: у автора є книги (RESTRICT)
ROLLBACK;
SELECT * FROM authors WHERE author_id = 1;  -- запис на місці
```

### 1.6 Безпечне видалення (DELETE)

```sql
-- Підготуємо тестові дані: неактивний читач без боргів та неактивний з боргом
INSERT INTO readers (first_name, last_name, email, library_card_number, status) VALUES
    ('Петро', 'Тимчасовий', 'tmp1@email.com', 'LIB-TMP-1', 'Inactive'),
    ('Нестор', 'Боржник',   'tmp2@email.com', 'LIB-TMP-2', 'Inactive');

INSERT INTO lendings (book_id, reader_id, due_date)
SELECT 4, reader_id, CURRENT_DATE + 7 FROM readers WHERE library_card_number = 'LIB-TMP-2';

-- 1) Перевірка: кого видалятимемо (неактивні й без неповернутих книг)
SELECT reader_id, last_name FROM readers
WHERE status = 'Inactive'
  AND NOT EXISTS (SELECT 1 FROM lendings l
                  WHERE l.reader_id = readers.reader_id AND l.return_date IS NULL);

-- 2) Видалення
DELETE FROM readers
WHERE status = 'Inactive'
  AND NOT EXISTS (SELECT 1 FROM lendings l
                  WHERE l.reader_id = readers.reader_id AND l.return_date IS NULL)
RETURNING reader_id, last_name;

-- 3) Спроба видалити боржника: RESTRICT не дозволяє (є запис у lendings)
DELETE FROM readers WHERE library_card_number = 'LIB-TMP-2';
-- ERROR: violates foreign key constraint "lendings_reader_id_fkey"

-- 4) Видалення за допомогою USING (PostgreSQL-аналог DELETE ... JOIN):
--    видалити повернені видачі старші за рік
DELETE FROM lendings l
USING readers r
WHERE l.reader_id = r.reader_id
  AND l.return_date IS NOT NULL
  AND l.return_date < CURRENT_DATE - INTERVAL '1 year';
```

---

## 2. Рівень 2

### 2.1 Нові таблиці та каскадні зв'язки

```sql
-- Бронювання
CREATE TABLE reservations (
    reservation_id   SERIAL PRIMARY KEY,
    book_id          INTEGER NOT NULL,
    reader_id        INTEGER NOT NULL,
    reservation_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    expiration_date  TIMESTAMP NOT NULL,
    status           VARCHAR(20) DEFAULT 'Active'
                     CHECK (status IN ('Active', 'Fulfilled', 'Cancelled', 'Expired')),
    FOREIGN KEY (book_id)   REFERENCES books(book_id)     ON DELETE CASCADE ON UPDATE CASCADE,
    FOREIGN KEY (reader_id) REFERENCES readers(reader_id) ON DELETE CASCADE ON UPDATE CASCADE,
    CHECK (expiration_date > reservation_date)
);

-- Єдина таблиця історії змін для всіх таблиць
CREATE TABLE audit_log (
    log_id     SERIAL PRIMARY KEY,
    table_name VARCHAR(50) NOT NULL,
    operation  VARCHAR(10) NOT NULL,
    record_id  INTEGER NOT NULL,
    old_data   JSONB,
    new_data   JSONB,
    changed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    changed_by VARCHAR(100) DEFAULT CURRENT_USER
);
CREATE INDEX idx_audit_table_time ON audit_log(table_name, changed_at);
```

**Каскадні операції для різних типів зв'язків:**

```sql
-- books -> authors: оновлення ключа автора каскадується, видалення заборонене
ALTER TABLE books DROP CONSTRAINT books_author_id_fkey;
ALTER TABLE books ADD CONSTRAINT books_author_id_fkey
    FOREIGN KEY (author_id) REFERENCES authors(author_id)
    ON UPDATE CASCADE ON DELETE RESTRICT;

-- lendings -> books/readers: історія видач не має зникати разом з книгою/читачем (RESTRICT),
-- але зміна ключа повинна поширюватися (CASCADE)
ALTER TABLE lendings DROP CONSTRAINT lendings_book_id_fkey;
ALTER TABLE lendings ADD CONSTRAINT lendings_book_id_fkey
    FOREIGN KEY (book_id) REFERENCES books(book_id) ON UPDATE CASCADE ON DELETE RESTRICT;

ALTER TABLE lendings DROP CONSTRAINT lendings_reader_id_fkey;
ALTER TABLE lendings ADD CONSTRAINT lendings_reader_id_fkey
    FOREIGN KEY (reader_id) REFERENCES readers(reader_id) ON UPDATE CASCADE ON DELETE RESTRICT;
```

| Зв'язок | ON DELETE | ON UPDATE | Бізнес-обґрунтування |
|---|---|---|---|
| `reservations → books` | CASCADE | CASCADE | бронь без книги не має сенсу |
| `reservations → readers` | CASCADE | CASCADE | видалили читача, то й броні зникають |
| `lendings → books/readers` | RESTRICT | CASCADE | історія видач це облікові дані, їх не можна втратити |
| `books → authors` | RESTRICT | CASCADE | не можна видалити автора з книгами |

**Демонстрація каскаду:**

```sql
BEGIN;

INSERT INTO authors (first_name, last_name, birth_year, country)
VALUES ('Тестовий', 'Автор', 1900, 'Україна');

INSERT INTO books (isbn, title, author_id, publication_year, genre, total_copies, available_copies)
VALUES ('978-966-00-0000-0', 'Тестова книга', currval('authors_author_id_seq'), 2000, 'Тест', 1, 1);

INSERT INTO reservations (book_id, reader_id, expiration_date)
VALUES (currval('books_book_id_seq'), 1, CURRENT_TIMESTAMP + INTERVAL '7 days');

COMMIT;

-- Зв'язки до видалення
SELECT b.book_id, b.title, r.reservation_id
FROM books b LEFT JOIN reservations r ON b.book_id = r.book_id
WHERE b.isbn = '978-966-00-0000-0';

-- ON DELETE CASCADE: разом з книгою зникне бронювання
DELETE FROM books WHERE isbn = '978-966-00-0000-0';

-- Перевірка: «осиротілих» бронювань немає
SELECT * FROM reservations WHERE book_id NOT IN (SELECT book_id FROM books);   -- 0 рядків

-- ON UPDATE CASCADE: зміна PK автора оновлює books.author_id
BEGIN;
UPDATE authors SET author_id = 100 WHERE last_name = 'Автор';
SELECT book_id, author_id FROM books WHERE author_id = 100;
ROLLBACK;
```

### 2.2 Складна транзакція: повернення книги

```sql
BEGIN;

-- 1) Закрити видачу і дізнатися книгу (RETURNING замість повторних підзапитів)
WITH returned AS (
    UPDATE lendings
    SET return_date = CURRENT_DATE
    WHERE lending_id = 1 AND return_date IS NULL
    RETURNING book_id
)
-- 2) Повернути примірник на полицю
UPDATE books
SET available_copies = available_copies + 1
WHERE book_id IN (SELECT book_id FROM returned);

-- 3) Виконати найстарше активне бронювання цієї книги (якщо є)
UPDATE reservations
SET status = 'Fulfilled'
WHERE reservation_id = (
    SELECT reservation_id
    FROM reservations
    WHERE book_id = (SELECT book_id FROM lendings WHERE lending_id = 1)
      AND status = 'Active'
    ORDER BY reservation_date
    LIMIT 1
);

COMMIT;
```

Транзакція змінює три таблиці (`lendings`, `books`, `reservations`). Якщо видача вже була закрита (`return_date IS NOT NULL`), CTE поверне 0 рядків і лічильник книги не зросте. Це захист від подвійного повернення.

### 2.3 SAVEPOINT

```sql
BEGIN;

INSERT INTO authors (first_name, last_name, birth_year, country)
VALUES ('Ольга', 'Кобилянська', 1863, 'Україна');

SAVEPOINT after_author;

INSERT INTO books (isbn, title, author_id, publication_year, genre, total_copies, available_copies)
VALUES ('978-966-03-4566-7', 'Земля', currval('authors_author_id_seq'), 1902, 'Роман', 3, 3);

SAVEPOINT after_book;

-- Помилка: дублікат ISBN, транзакція в стані "aborted"
INSERT INTO books (isbn, title, author_id, publication_year, genre)
VALUES ('978-966-03-4566-7', 'Інша книга', currval('authors_author_id_seq'), 1905, 'Роман');

-- Відкат лише до after_book: автор і перша книга збережені
ROLLBACK TO SAVEPOINT after_book;

-- Додаємо другу книгу з унікальним ISBN
INSERT INTO books (isbn, title, author_id, publication_year, genre, total_copies, available_copies)
VALUES ('978-966-03-4567-4', 'У неділю рано зілля копала', currval('authors_author_id_seq'), 1909, 'Новела', 2, 2);

COMMIT;

SELECT a.last_name, b.title FROM books b JOIN authors a USING (author_id) WHERE a.last_name = 'Кобилянська';
-- Очікується 2 книги: «Земля» та «У неділю рано зілля копала»
```

Без `SAVEPOINT` помилка в третьому `INSERT` змусила б відкотити **всю** транзакцію разом із автором.

### 2.4 Узагальнений тригер аудиту

```sql
CREATE OR REPLACE FUNCTION audit_changes()
RETURNS TRIGGER
LANGUAGE plpgsql
SECURITY DEFINER SET search_path = public
AS $$
DECLARE
    v_pk TEXT := TG_ARGV[0];      -- назва стовпця PK передається аргументом тригера
BEGIN
    IF TG_OP = 'INSERT' THEN
        INSERT INTO audit_log (table_name, operation, record_id, new_data)
        VALUES (TG_TABLE_NAME, 'INSERT', (to_jsonb(NEW)->>v_pk)::int, to_jsonb(NEW));
        RETURN NEW;
    ELSIF TG_OP = 'UPDATE' THEN
        IF to_jsonb(OLD) IS DISTINCT FROM to_jsonb(NEW) THEN     -- не логуємо «порожні» оновлення
            INSERT INTO audit_log (table_name, operation, record_id, old_data, new_data)
            VALUES (TG_TABLE_NAME, 'UPDATE', (to_jsonb(NEW)->>v_pk)::int, to_jsonb(OLD), to_jsonb(NEW));
        END IF;
        RETURN NEW;
    ELSE
        INSERT INTO audit_log (table_name, operation, record_id, old_data)
        VALUES (TG_TABLE_NAME, 'DELETE', (to_jsonb(OLD)->>v_pk)::int, to_jsonb(OLD));
        RETURN OLD;
    END IF;
END;
$$;

CREATE TRIGGER trg_audit_books        AFTER INSERT OR UPDATE OR DELETE ON books
    FOR EACH ROW EXECUTE FUNCTION audit_changes('book_id');
CREATE TRIGGER trg_audit_readers      AFTER INSERT OR UPDATE OR DELETE ON readers
    FOR EACH ROW EXECUTE FUNCTION audit_changes('reader_id');
CREATE TRIGGER trg_audit_lendings     AFTER INSERT OR UPDATE OR DELETE ON lendings
    FOR EACH ROW EXECUTE FUNCTION audit_changes('lending_id');
CREATE TRIGGER trg_audit_reservations AFTER INSERT OR UPDATE OR DELETE ON reservations
    FOR EACH ROW EXECUTE FUNCTION audit_changes('reservation_id');

-- Тест
UPDATE books SET available_copies = available_copies + 1 WHERE book_id = 1;

SELECT log_id, table_name, operation, record_id,
       new_data->>'title'                       AS title,
       old_data->>'available_copies'            AS old_copies,
       new_data->>'available_copies'            AS new_copies,
       changed_at, changed_by
FROM audit_log
WHERE table_name = 'books'
ORDER BY log_id DESC
LIMIT 5;
```

### 2.5 Блокування записів при паралельному доступі

Для демонстрації відкрийте **два вікна `psql`** (сесії A і B).

```sql
-- ===== Сесія A =====
BEGIN;
SELECT * FROM books WHERE book_id = 1 FOR UPDATE;    -- рядок заблоковано
SELECT pg_sleep(20);                                 -- імітація довгої операції

-- ===== Сесія B (запускати поки A спить) =====
BEGIN;
SELECT * FROM books WHERE book_id = 1 FOR UPDATE;    -- ЧЕКАЄ завершення транзакції A
-- після COMMIT у сесії A запит B виконається і побачить НОВЕ значення available_copies

-- ===== Сесія A =====
UPDATE books SET available_copies = available_copies - 1 WHERE book_id = 1;
COMMIT;                                              -- блокування знято, B продовжує
```

**Варіанти поведінки:**

```sql
-- NOWAIT: не чекати, а одразу отримати помилку
SELECT * FROM books WHERE book_id = 1 FOR UPDATE NOWAIT;
-- ERROR: could not obtain lock on row in relation "books"

-- SKIP LOCKED: пропустити заблоковані рядки (черга задач, кілька працівників)
SELECT * FROM books WHERE available_copies > 0 FOR UPDATE SKIP LOCKED LIMIT 1;
```

**Проблема «втраченого оновлення» без блокування:** обидві сесії читають `available_copies = 1`, обидві видають останню книгу, лічильник стає 0 замість -1, а книг видано дві. З `FOR UPDATE` друга сесія дочекається і побачить 0, тож `WHERE available_copies > 0` не оновить жодного рядка.

**Взаємне блокування (deadlock):**

```sql
-- Сесія A:                                  -- Сесія B:
BEGIN;                                       BEGIN;
UPDATE books SET title = title WHERE book_id = 1;   UPDATE books SET title = title WHERE book_id = 2;
UPDATE books SET title = title WHERE book_id = 2;   UPDATE books SET title = title WHERE book_id = 1;
-- PostgreSQL виявляє цикл очікування і примусово відкочує одну з транзакцій:
-- ERROR: deadlock detected
-- Профілактика: завжди блокувати рядки в однаковому порядку (ORDER BY book_id).
```

**Рівні ізоляції:**

```sql
-- Сесія A:
BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ;
SELECT available_copies FROM books WHERE book_id = 1;     -- наприклад, 8

-- Сесія B (autocommit):
UPDATE books SET available_copies = 5 WHERE book_id = 1;

-- Сесія A:
SELECT available_copies FROM books WHERE book_id = 1;     -- усе ще 8 (знімок на початок транзакції)
COMMIT;
SELECT available_copies FROM books WHERE book_id = 1;     -- тепер 5
-- На READ COMMITTED (за замовчуванням) друге читання в A дало б 5 (неповторюване читання).
```

---

## 3. Рівень 3

### 3.1 Версіонування записів

```sql
CREATE TABLE books_versions (
    version_id     SERIAL PRIMARY KEY,
    book_id        INTEGER NOT NULL,
    version_number INTEGER NOT NULL,
    data           JSONB NOT NULL,
    valid_from     TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    valid_to       TIMESTAMP,
    created_by     VARCHAR(100) DEFAULT CURRENT_USER,
    UNIQUE (book_id, version_number)
);
CREATE INDEX idx_books_versions_lookup ON books_versions(book_id, valid_from, valid_to);

CREATE OR REPLACE FUNCTION create_book_version()
RETURNS TRIGGER
LANGUAGE plpgsql
SECURITY DEFINER SET search_path = public
AS $$
DECLARE
    v_version INTEGER;
BEGIN
    -- Закрити поточну версію
    UPDATE books_versions SET valid_to = CURRENT_TIMESTAMP
    WHERE book_id = NEW.book_id AND valid_to IS NULL;

    -- Номер нової версії
    SELECT COALESCE(MAX(version_number), 0) + 1 INTO v_version
    FROM books_versions WHERE book_id = NEW.book_id;

    INSERT INTO books_versions (book_id, version_number, data)
    VALUES (NEW.book_id, v_version, to_jsonb(NEW));

    RETURN NEW;
END;
$$;

CREATE TRIGGER trg_book_versioning
AFTER INSERT OR UPDATE ON books
FOR EACH ROW EXECUTE FUNCTION create_book_version();

-- Початкова версія для вже існуючих книг (бекфіл)
INSERT INTO books_versions (book_id, version_number, data)
SELECT book_id, 1, to_jsonb(b) FROM books b
WHERE NOT EXISTS (SELECT 1 FROM books_versions v WHERE v.book_id = b.book_id);

-- Історичний стан книги на момент часу
CREATE OR REPLACE FUNCTION get_book_version(p_book_id INTEGER, p_date TIMESTAMP)
RETURNS JSONB
LANGUAGE sql STABLE
AS $$
    SELECT data
    FROM books_versions
    WHERE book_id = p_book_id
      AND valid_from <= p_date
      AND (valid_to IS NULL OR valid_to > p_date)
    ORDER BY version_number DESC
    LIMIT 1;
$$;

-- Демонстрація
UPDATE books SET total_copies = 12, available_copies = available_copies + 2 WHERE book_id = 1;
UPDATE books SET genre = 'Національна класика' WHERE book_id = 1;

-- Усі версії книги
SELECT version_number, valid_from, valid_to,
       data->>'genre' AS genre, data->>'total_copies' AS total
FROM books_versions WHERE book_id = 1 ORDER BY version_number;

-- Стан на «годину тому»
SELECT get_book_version(1, CURRENT_TIMESTAMP - INTERVAL '1 hour');
```

### 3.2 Відкладені операції з автоматичним виконанням

```sql
CREATE TABLE scheduled_operations (
    operation_id   SERIAL PRIMARY KEY,
    operation_type VARCHAR(50) NOT NULL,
    target_table   VARCHAR(50) NOT NULL,
    operation_data JSONB NOT NULL,
    scheduled_for  TIMESTAMP NOT NULL,
    status         VARCHAR(20) DEFAULT 'Pending'
                   CHECK (status IN ('Pending', 'Executed', 'Failed', 'Cancelled')),
    executed_at    TIMESTAMP,
    error_message  TEXT,
    created_at     TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
CREATE INDEX idx_sched_pending ON scheduled_operations(scheduled_for) WHERE status = 'Pending';

CREATE OR REPLACE FUNCTION execute_scheduled_operations()
RETURNS INTEGER
LANGUAGE plpgsql
SECURITY DEFINER SET search_path = public
AS $$
DECLARE
    v_op    RECORD;
    v_count INTEGER := 0;
BEGIN
    -- SKIP LOCKED: кілька воркерів не виконають одну операцію двічі
    FOR v_op IN
        SELECT * FROM scheduled_operations
        WHERE status = 'Pending' AND scheduled_for <= CURRENT_TIMESTAMP
        ORDER BY scheduled_for
        FOR UPDATE SKIP LOCKED
    LOOP
        BEGIN      -- вкладений блок = неявний SAVEPOINT: збій однієї операції не псує інші
            CASE v_op.operation_type
                WHEN 'EXPIRE_RESERVATION' THEN
                    UPDATE reservations SET status = 'Expired'
                    WHERE reservation_id = (v_op.operation_data->>'reservation_id')::int
                      AND status = 'Active';

                WHEN 'BLOCK_READER' THEN
                    UPDATE readers SET status = 'Blocked'
                    WHERE reader_id = (v_op.operation_data->>'reader_id')::int;

                WHEN 'UPDATE_BOOK_COPIES' THEN
                    UPDATE books SET available_copies = (v_op.operation_data->>'available_copies')::int
                    WHERE book_id = (v_op.operation_data->>'book_id')::int;

                WHEN 'CREATE_CHECKPOINT' THEN
                    PERFORM create_backup_point(
                        COALESCE(v_op.operation_data->>'name', 'scheduled'),
                        'Автоматична контрольна точка');

                ELSE
                    RAISE EXCEPTION 'Невідомий тип операції: %', v_op.operation_type;
            END CASE;

            UPDATE scheduled_operations
            SET status = 'Executed', executed_at = CURRENT_TIMESTAMP
            WHERE operation_id = v_op.operation_id;
            v_count := v_count + 1;

        EXCEPTION WHEN OTHERS THEN
            UPDATE scheduled_operations
            SET status = 'Failed', executed_at = CURRENT_TIMESTAMP, error_message = SQLERRM
            WHERE operation_id = v_op.operation_id;
        END;
    END LOOP;

    RETURN v_count;
END;
$$;

-- Автоматичне створення відкладеної операції: при бронюванні планується його закінчення
CREATE OR REPLACE FUNCTION schedule_reservation_expiry()
RETURNS TRIGGER
LANGUAGE plpgsql
SECURITY DEFINER SET search_path = public
AS $$
BEGIN
    INSERT INTO scheduled_operations (operation_type, target_table, operation_data, scheduled_for)
    VALUES ('EXPIRE_RESERVATION', 'reservations',
            jsonb_build_object('reservation_id', NEW.reservation_id),
            NEW.expiration_date);
    RETURN NEW;
END;
$$;

CREATE TRIGGER trg_schedule_expiry
AFTER INSERT ON reservations
FOR EACH ROW EXECUTE FUNCTION schedule_reservation_expiry();

-- Тест: бронь, що спливає через 2 секунди
INSERT INTO reservations (book_id, reader_id, reservation_date, expiration_date)
VALUES (3, 2, CURRENT_TIMESTAMP - INTERVAL '1 hour', CURRENT_TIMESTAMP + INTERVAL '2 seconds');

SELECT pg_sleep(3);
SELECT execute_scheduled_operations();                 -- поверне кількість виконаних
SELECT reservation_id, status FROM reservations ORDER BY reservation_id DESC LIMIT 1;   -- Expired
SELECT operation_type, status, executed_at FROM scheduled_operations ORDER BY operation_id DESC LIMIT 3;

-- Планування блокування читача й щоденної контрольної точки
INSERT INTO scheduled_operations (operation_type, target_table, operation_data, scheduled_for)
VALUES ('BLOCK_READER', 'readers', '{"reader_id": 4}', CURRENT_TIMESTAMP + INTERVAL '1 day'),
       ('CREATE_CHECKPOINT', 'backup_points', '{"name": "nightly"}', date_trunc('day', now()) + INTERVAL '1 day 3 hours');
```

**Автоматичний запуск за розкладом (`pg_cron`):**

```sql
CREATE EXTENSION IF NOT EXISTS pg_cron;     -- доступне в Supabase; у Docker потрібен образ із pg_cron
SELECT cron.schedule('run-scheduled-ops', '* * * * *', 'SELECT execute_scheduled_operations()');
-- Без pg_cron альтернатива: системний cron
-- * * * * * docker exec pg-lab3 psql -U postgres -d library_lab3 -c "SELECT execute_scheduled_operations()"
```

### 3.3 Складна бізнес-логіка у збережених процедурах

```sql
-- Процедура видачі книги: усі перевірки + блокування рядка книги
CREATE OR REPLACE PROCEDURE issue_book(
    p_book_id   INTEGER,
    p_reader_id INTEGER,
    p_days      INTEGER DEFAULT 14
)
LANGUAGE plpgsql
AS $$
DECLARE
    v_reader_status VARCHAR(20);
    v_available     INTEGER;
    v_active_count  INTEGER;
    v_overdue_count INTEGER;
BEGIN
    SELECT status INTO v_reader_status FROM readers WHERE reader_id = p_reader_id;
    IF NOT FOUND THEN RAISE EXCEPTION 'Читача % не існує', p_reader_id; END IF;
    IF v_reader_status <> 'Active' THEN
        RAISE EXCEPTION 'Читач має статус %, видача неможлива', v_reader_status;
    END IF;

    SELECT COUNT(*) FILTER (WHERE return_date IS NULL),
           COUNT(*) FILTER (WHERE return_date IS NULL AND due_date < CURRENT_DATE)
    INTO v_active_count, v_overdue_count
    FROM lendings WHERE reader_id = p_reader_id;

    IF v_overdue_count > 0 THEN RAISE EXCEPTION 'У читача є прострочені книги (%)', v_overdue_count; END IF;
    IF v_active_count >= 5 THEN RAISE EXCEPTION 'Ліміт: не більше 5 книг одночасно'; END IF;

    -- Блокуємо рядок книги, щоб паралельна видача не «з'їла» той самий примірник
    SELECT available_copies INTO v_available FROM books WHERE book_id = p_book_id FOR UPDATE;
    IF NOT FOUND THEN RAISE EXCEPTION 'Книги % не існує', p_book_id; END IF;
    IF v_available <= 0 THEN RAISE EXCEPTION 'Немає вільних примірників'; END IF;

    INSERT INTO lendings (book_id, reader_id, due_date)
    VALUES (p_book_id, p_reader_id, CURRENT_DATE + p_days);

    UPDATE books SET available_copies = available_copies - 1 WHERE book_id = p_book_id;

    RAISE NOTICE 'Книгу % видано читачу % до %', p_book_id, p_reader_id, CURRENT_DATE + p_days;
END;
$$;

-- Процедура повернення книги з обробкою черги бронювань
CREATE OR REPLACE PROCEDURE return_book(p_lending_id INTEGER)
LANGUAGE plpgsql
AS $$
DECLARE
    v_book_id        INTEGER;
    v_reservation_id INTEGER;
BEGIN
    UPDATE lendings SET return_date = CURRENT_DATE
    WHERE lending_id = p_lending_id AND return_date IS NULL
    RETURNING book_id INTO v_book_id;

    IF v_book_id IS NULL THEN
        RAISE EXCEPTION 'Видача % не знайдена або вже повернена', p_lending_id;
    END IF;

    UPDATE books SET available_copies = available_copies + 1 WHERE book_id = v_book_id;

    -- Найстаріша активна бронь
    SELECT reservation_id INTO v_reservation_id
    FROM reservations
    WHERE book_id = v_book_id AND status = 'Active' AND expiration_date > CURRENT_TIMESTAMP
    ORDER BY reservation_date
    LIMIT 1
    FOR UPDATE SKIP LOCKED;

    IF v_reservation_id IS NOT NULL THEN
        UPDATE reservations SET status = 'Fulfilled' WHERE reservation_id = v_reservation_id;
        RAISE NOTICE 'Книгу зарезервовано для бронювання %', v_reservation_id;
    END IF;
END;
$$;

-- Функція продовження терміну (виправлена версія: перевіряє існування видачі та статус)
CREATE OR REPLACE FUNCTION extend_lending(p_lending_id INTEGER, p_days INTEGER DEFAULT 7)
RETURNS TABLE (success BOOLEAN, message TEXT, new_due_date DATE)
LANGUAGE plpgsql
AS $$
DECLARE
    v_reader_id INTEGER;
    v_status    VARCHAR(20);
    v_due       DATE;
    v_returned  DATE;
    v_overdue   INTEGER;
BEGIN
    SELECT l.reader_id, r.status, l.due_date, l.return_date
    INTO v_reader_id, v_status, v_due, v_returned
    FROM lendings l JOIN readers r USING (reader_id)
    WHERE l.lending_id = p_lending_id
    FOR UPDATE OF l;

    IF NOT FOUND THEN RETURN QUERY SELECT FALSE, 'Видачу не знайдено'::TEXT, NULL::DATE; RETURN; END IF;
    IF v_returned IS NOT NULL THEN RETURN QUERY SELECT FALSE, 'Книгу вже повернено'::TEXT, NULL::DATE; RETURN; END IF;
    IF v_status = 'Blocked' THEN RETURN QUERY SELECT FALSE, 'Читач заблокований'::TEXT, NULL::DATE; RETURN; END IF;

    SELECT COUNT(*) INTO v_overdue FROM lendings
    WHERE reader_id = v_reader_id AND return_date IS NULL AND due_date < CURRENT_DATE;
    IF v_overdue > 0 THEN RETURN QUERY SELECT FALSE, 'У читача є прострочені книги'::TEXT, NULL::DATE; RETURN; END IF;

    UPDATE lendings SET due_date = due_date + p_days WHERE lending_id = p_lending_id;
    RETURN QUERY SELECT TRUE, 'Термін продовжено'::TEXT, (v_due + p_days)::DATE;
END;
$$;

-- Використання
CALL issue_book(3, 2, 14);
SELECT * FROM extend_lending(currval('lendings_lending_id_seq')::int, 7);
CALL return_book(currval('lendings_lending_id_seq')::int);

-- Негативні сценарії (кожен дає контрольовану помилку)
CALL issue_book(999, 1);     -- ERROR: Книги 999 не існує
CALL return_book(99999);     -- ERROR: Видача 99999 не знайдена або вже повернена
```

Кожен `CALL` виконується як одна транзакція: `RAISE EXCEPTION` відкочує всі зміни процедури.

### 3.4 Контрольні точки та автоматичне відновлення

```sql
CREATE TABLE backup_points (
    backup_id        SERIAL PRIMARY KEY,
    backup_name      VARCHAR(100) NOT NULL,
    backup_timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    description      TEXT,
    data_snapshot    JSONB NOT NULL
);

-- Створення контрольної точки (знімок усіх основних таблиць)
CREATE OR REPLACE FUNCTION create_backup_point(p_name VARCHAR, p_description TEXT DEFAULT NULL)
RETURNS INTEGER
LANGUAGE plpgsql
SECURITY DEFINER SET search_path = public
AS $$
DECLARE
    v_id INTEGER;
BEGIN
    INSERT INTO backup_points (backup_name, description, data_snapshot)
    SELECT p_name, p_description,
           jsonb_build_object(
               'authors',      COALESCE((SELECT jsonb_agg(to_jsonb(a)) FROM authors a),      '[]'),
               'books',        COALESCE((SELECT jsonb_agg(to_jsonb(b)) FROM books b),        '[]'),
               'readers',      COALESCE((SELECT jsonb_agg(to_jsonb(r)) FROM readers r),      '[]'),
               'lendings',     COALESCE((SELECT jsonb_agg(to_jsonb(l)) FROM lendings l),     '[]'),
               'reservations', COALESCE((SELECT jsonb_agg(to_jsonb(x)) FROM reservations x), '[]'))
    RETURNING backup_id INTO v_id;
    RETURN v_id;
END;
$$;

-- Відновлення: уся операція атомарна, при будь-якій помилці функція відкотиться повністю
CREATE OR REPLACE FUNCTION restore_from_backup(p_backup_id INTEGER)
RETURNS BOOLEAN
LANGUAGE plpgsql
SECURITY DEFINER SET search_path = public
AS $$
DECLARE
    v_snap JSONB;
BEGIN
    SELECT data_snapshot INTO v_snap FROM backup_points WHERE backup_id = p_backup_id;
    IF v_snap IS NULL THEN
        RAISE EXCEPTION 'Контрольну точку % не знайдено', p_backup_id;
    END IF;

    -- Страховка: перед відновленням зберігаємо поточний стан
    PERFORM create_backup_point('auto_before_restore_' || p_backup_id,
                                'Створено автоматично перед відновленням');

    -- Очищення в порядку залежностей
    TRUNCATE reservations, lendings, books, readers, authors;

    -- Завантаження в порядку залежностей (jsonb_populate_recordset мапить JSON на колонки таблиці)
    INSERT INTO authors      SELECT * FROM jsonb_populate_recordset(NULL::authors,      v_snap->'authors');
    INSERT INTO readers      SELECT * FROM jsonb_populate_recordset(NULL::readers,      v_snap->'readers');
    INSERT INTO books        SELECT * FROM jsonb_populate_recordset(NULL::books,        v_snap->'books');
    INSERT INTO lendings     SELECT * FROM jsonb_populate_recordset(NULL::lendings,     v_snap->'lendings');
    INSERT INTO reservations SELECT * FROM jsonb_populate_recordset(NULL::reservations, v_snap->'reservations');

    -- Вирівнювання послідовностей, щоб нові INSERT не порушили PK
    PERFORM setval('authors_author_id_seq',           COALESCE((SELECT MAX(author_id)      FROM authors),      1));
    PERFORM setval('books_book_id_seq',               COALESCE((SELECT MAX(book_id)        FROM books),        1));
    PERFORM setval('readers_reader_id_seq',           COALESCE((SELECT MAX(reader_id)      FROM readers),      1));
    PERFORM setval('lendings_lending_id_seq',         COALESCE((SELECT MAX(lending_id)     FROM lendings),     1));
    PERFORM setval('reservations_reservation_id_seq', COALESCE((SELECT MAX(reservation_id) FROM reservations), 1));

    RETURN TRUE;
END;
$$;

-- Автоматична контрольна точка перед небезпечною операцією (TRUNCATE таблиці books)
CREATE OR REPLACE FUNCTION checkpoint_before_truncate()
RETURNS TRIGGER
LANGUAGE plpgsql
SECURITY DEFINER SET search_path = public
AS $$
BEGIN
    PERFORM create_backup_point('auto_before_truncate_' || TG_TABLE_NAME,
                                'Автоматична точка перед TRUNCATE');
    RETURN NULL;
END;
$$;

CREATE TRIGGER trg_checkpoint_truncate_books
BEFORE TRUNCATE ON books
FOR EACH STATEMENT EXECUTE FUNCTION checkpoint_before_truncate();

-- Демонстрація аварії та відновлення
SELECT create_backup_point('Before major update', 'Знімок перед оновленням системи');   -- напр. id = 1

BEGIN;                                       -- «збій»: помилково видалили дані
DELETE FROM reservations;
DELETE FROM lendings;
COMMIT;
SELECT COUNT(*) FROM lendings;               -- 0

SELECT restore_from_backup(1);               -- повернули стан контрольної точки
SELECT COUNT(*) FROM lendings;               -- кількість рядків, як було в знімку
```

> Обмеження: знімок у JSONB придатний для навчальної БД. У промислових системах застосовують `pg_dump`, WAL-архівацію та PITR (`archive_mode`, `recovery_target_time`).

### 3.5 Інтерфейс перегляду історії та відкат змін за період

```sql
-- Зручне представлення змін книг
CREATE OR REPLACE VIEW books_change_history AS
SELECT
    a.log_id,
    a.changed_at,
    a.changed_by,
    a.operation,
    a.record_id AS book_id,
    COALESCE(a.new_data->>'title', a.old_data->>'title') AS title,
    CASE a.operation
        WHEN 'INSERT' THEN 'Додано нову книгу'
        WHEN 'DELETE' THEN 'Видалено книгу'
        ELSE 'Оновлено: ' || COALESCE(NULLIF(concat_ws('; ',
            CASE WHEN a.old_data->>'available_copies' IS DISTINCT FROM a.new_data->>'available_copies'
                 THEN 'доступно ' || (a.old_data->>'available_copies') || ' → ' || (a.new_data->>'available_copies') END,
            CASE WHEN a.old_data->>'total_copies' IS DISTINCT FROM a.new_data->>'total_copies'
                 THEN 'усього ' || (a.old_data->>'total_copies') || ' → ' || (a.new_data->>'total_copies') END,
            CASE WHEN a.old_data->>'title' IS DISTINCT FROM a.new_data->>'title'
                 THEN 'назва «' || (a.old_data->>'title') || '» → «' || (a.new_data->>'title') || '»' END,
            CASE WHEN a.old_data->>'genre' IS DISTINCT FROM a.new_data->>'genre'
                 THEN 'жанр ' || (a.old_data->>'genre') || ' → ' || (a.new_data->>'genre') END
        ), ''), 'інші поля')
    END AS change_description
FROM audit_log a
WHERE a.table_name = 'books';

SELECT * FROM books_change_history ORDER BY log_id DESC LIMIT 10;

-- Звіт про зміни за період (по днях і операціях)
CREATE OR REPLACE FUNCTION get_changes_report(
    p_start TIMESTAMP,
    p_end   TIMESTAMP DEFAULT CURRENT_TIMESTAMP
)
RETURNS TABLE (change_date DATE, table_name VARCHAR, total_changes BIGINT,
               inserts BIGINT, updates BIGINT, deletes BIGINT)
LANGUAGE sql STABLE
AS $$
    SELECT changed_at::date, a.table_name, COUNT(*),
           COUNT(*) FILTER (WHERE operation = 'INSERT'),
           COUNT(*) FILTER (WHERE operation = 'UPDATE'),
           COUNT(*) FILTER (WHERE operation = 'DELETE')
    FROM audit_log a
    WHERE changed_at BETWEEN p_start AND p_end
    GROUP BY changed_at::date, a.table_name
    ORDER BY 1 DESC, 2;
$$;

SELECT * FROM get_changes_report(CURRENT_DATE - INTERVAL '30 days');

-- ВІДКАТ змін таблиці books за період: усі зміни з моменту p_since скасовуються у зворотному порядку
CREATE OR REPLACE FUNCTION revert_books_changes(p_since TIMESTAMP)
RETURNS INTEGER
LANGUAGE plpgsql
SECURITY DEFINER SET search_path = public
AS $$
DECLARE
    r       RECORD;
    v_count INTEGER := 0;
    v_max   INTEGER;
BEGIN
    -- Фіксуємо межу, щоб не обробляти записи аудиту, які створить сам відкат
    SELECT COALESCE(MAX(log_id), 0) INTO v_max FROM audit_log;

    FOR r IN
        SELECT * FROM audit_log
        WHERE table_name = 'books' AND changed_at >= p_since AND log_id <= v_max
        ORDER BY log_id DESC                       -- від найновішої зміни до найстарішої
    LOOP
        IF r.operation = 'INSERT' THEN
            DELETE FROM books WHERE book_id = r.record_id;

        ELSIF r.operation = 'UPDATE' THEN
            UPDATE books b
            SET isbn = o.isbn, title = o.title, author_id = o.author_id,
                publication_year = o.publication_year, genre = o.genre,
                total_copies = o.total_copies, available_copies = o.available_copies
            FROM jsonb_populate_record(NULL::books, r.old_data) o
            WHERE b.book_id = r.record_id;

        ELSIF r.operation = 'DELETE' THEN
            INSERT INTO books
            SELECT * FROM jsonb_populate_record(NULL::books, r.old_data)
            ON CONFLICT (book_id) DO NOTHING;
        END IF;

        v_count := v_count + 1;
    END LOOP;

    RETURN v_count;
END;
$$;

-- Демонстрація: «помилкове масове оновлення» й відкат за період
SELECT now() AS t0 \gset
UPDATE books SET available_copies = 0 WHERE genre = 'Повість';
SELECT title, available_copies FROM books WHERE genre = 'Повість';     -- усюди 0

SELECT revert_books_changes(:'t0');                                    -- скільки змін скасовано
SELECT title, available_copies FROM books WHERE genre = 'Повість';     -- значення повернулися

-- Сам відкат теж залишає слід в audit_log (повна прозорість)
SELECT * FROM books_change_history ORDER BY log_id DESC LIMIT 6;
```

> Якщо `\gset` недоступний (не `psql`), збережіть час вручну: `SELECT now();` і підставте значення у виклик.

### 3.6 Система прав доступу

```sql
-- Ролі-групи (без права входу)
CREATE ROLE librarian_read  NOLOGIN;
CREATE ROLE librarian_write NOLOGIN;
CREATE ROLE library_admin   NOLOGIN;

-- Читання
GRANT USAGE ON SCHEMA public TO librarian_read, librarian_write, library_admin;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO librarian_read;

-- Бібліотекар: читає все, додає видачі/броні, оновлює лише потрібні стовпці
GRANT librarian_read TO librarian_write;                               -- успадковує читання
GRANT INSERT, UPDATE ON lendings, reservations TO librarian_write;
GRANT INSERT ON readers TO librarian_write;
GRANT UPDATE (available_copies) ON books TO librarian_write;           -- рівень стовпця!
GRANT UPDATE (phone, email, status) ON readers TO librarian_write;
GRANT DELETE ON reservations TO librarian_write;                       -- лише броні, не історію видач
GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA public TO librarian_write;
GRANT EXECUTE ON PROCEDURE issue_book(int, int, int), return_book(int) TO librarian_write;
GRANT EXECUTE ON FUNCTION extend_lending(int, int)                       TO librarian_write;

-- Адміністратор
GRANT ALL PRIVILEGES ON ALL TABLES    IN SCHEMA public TO library_admin;
GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA public TO library_admin;
GRANT EXECUTE ON ALL ROUTINES         IN SCHEMA public TO library_admin;

-- Небезпечні функції лише для адміна
REVOKE EXECUTE ON FUNCTION restore_from_backup(int)        FROM PUBLIC;
REVOKE EXECUTE ON FUNCTION revert_books_changes(timestamp) FROM PUBLIC;
GRANT  EXECUTE ON FUNCTION restore_from_backup(int), revert_books_changes(timestamp) TO library_admin;

-- Користувачі (паролі замініть на власні)
CREATE USER librarian1 WITH PASSWORD 'change_me_1' IN ROLE librarian_read;
CREATE USER librarian2 WITH PASSWORD 'change_me_2' IN ROLE librarian_write;
CREATE USER admin1     WITH PASSWORD 'change_me_3' IN ROLE library_admin;
```

> Порядок: цей блок виконується **після** створення функцій `restore_from_backup` і `revert_books_changes` (розділи 3.4 і 3.5), інакше `REVOKE/GRANT EXECUTE` на них завершиться помилкою.

**Тестування прав (виконувати від суперкористувача):**

```sql
SET ROLE librarian1;                                              -- лише читання
SELECT count(*) FROM books;                                       -- OK
UPDATE books SET available_copies = 5 WHERE book_id = 1;          -- ERROR: permission denied for table books
RESET ROLE;

SET ROLE librarian2;
UPDATE books SET available_copies = available_copies WHERE book_id = 1;   -- OK (дозволений стовпець)
UPDATE books SET title = 'Злам' WHERE book_id = 1;                -- ERROR: permission denied for table books (стовпець title)
DELETE FROM authors WHERE author_id = 1;                          -- ERROR: permission denied
DELETE FROM lendings WHERE lending_id = 1;                        -- ERROR: історію видач видаляти не можна
CALL issue_book(3, 2, 14);                                        -- OK: процедура виконує вставку від імені librarian2, у якого є INSERT на lendings
SELECT restore_from_backup(1);                                    -- ERROR: permission denied for function
RESET ROLE;

SET ROLE admin1;
DELETE FROM reservations WHERE status = 'Expired';                -- OK
RESET ROLE;
```

| Роль | SELECT | INSERT | UPDATE | DELETE | Відновлення |
|---|---|---|---|---|---|
| `librarian_read` | усе | ✗ | ✗ | ✗ | ✗ |
| `librarian_write` | усе | видачі, броні, читачі | `books.available_copies`, контакти читача, видачі, броні | лише броні | ✗ |
| `library_admin` | усе | усе | усе | усе | ✓ |

---

## 4. Відповіді на контрольні запитання

1. **INSERT / UPDATE / DELETE.** `INSERT` додає рядки, `UPDATE` змінює існуючі, `DELETE` видаляє. Обмеження, які діють при цьому: `NOT NULL`, `UNIQUE`, `CHECK`, зовнішні ключі (не можна вставити посилання на неіснуючий запис і не можна видалити батьківський запис, на який є посилання, якщо `RESTRICT`).
2. **Чому `WHERE`.** Без нього `UPDATE` змінить, а `DELETE` видалить **усі** рядки таблиці. Тому перед модифікацією виконують `SELECT` з тією самою умовою, використовують `RETURNING` і виконують зміни в транзакції, яку можна відкотити.
3. **Транзакція та ACID.** Транзакція це логічна одиниця роботи. *Atomicity:* видача книги це `INSERT` в `lendings` та `UPDATE` в `books`, або обидва, або жоден. *Consistency:* після транзакції не порушено `CHECK (available_copies >= 0)`. *Isolation:* два бібліотекарі не бачать проміжних станів один одного. *Durability:* після `COMMIT` видача збережеться навіть при збої сервера (WAL).
4. **COMMIT vs ROLLBACK.** `COMMIT` фіксує зміни, `ROLLBACK` скасовує всі зміни транзакції. `ROLLBACK` застосовують при помилці бізнес-логіки або порушенні обмеження; `COMMIT` коли всі кроки успішні.
5. **SAVEPOINT** створює точку, до якої можна відкотитися командою `ROLLBACK TO SAVEPOINT`, не скасовуючи роботу, виконану до неї. У прикладі з автором і двома книгами помилка дублювання ISBN не знищує вже доданого автора й першої книги.
6. **Обмеження цілісності:** `PRIMARY KEY` (унікальність і не-NULL), `FOREIGN KEY` (посилальна цілісність), `UNIQUE` (унікальність значень), `CHECK` (довільна умова, напр. `available_copies <= total_copies`), `NOT NULL` (обов'язковість), `DEFAULT` (значення за замовчуванням).
7. **Каскадні операції:** `CASCADE` (змінити/видалити залежні рядки), `RESTRICT`/`NO ACTION` (заборонити, якщо є залежні), `SET NULL` (обнулити посилання), `SET DEFAULT` (встановити значення за замовчуванням). У лабораторній: бронювання каскадно видаляються разом із книгою, а історія видач захищена `RESTRICT`.
8. **Тригери** автоматично виконуються при `INSERT/UPDATE/DELETE`. Приклади з роботи: аудит змін (`audit_changes`), версіонування (`create_book_version`), планування закінчення бронювання (`schedule_reservation_expiry`), автоматична контрольна точка перед `TRUNCATE`. Інші: підтримка похідних полів, перевірка складних бізнес-правил.
9. **Блокування.** Без блокувань виникає «втрачене оновлення»: дві сесії читають `available_copies = 1` і обидві видають останній примірник. `SELECT ... FOR UPDATE` змушує другу сесію чекати. Також бувають deadlock, які PostgreSQL виявляє та розриває; профілактика: однаковий порядок блокувань.
10. **Рівні ізоляції.** `READ COMMITTED` (за замовчуванням у PostgreSQL) забороняє «брудне» читання. `REPEATABLE READ` додатково забезпечує однакові повторні читання (знімок) і в PostgreSQL блокує фантоми. `SERIALIZABLE` еквівалентний послідовному виконанню (транзакції можуть отримати помилку серіалізації і їх треба повторити). `READ UNCOMMITTED` у PostgreSQL працює як `READ COMMITTED`. Вибір: звичайні CRUD-операції — `READ COMMITTED`; звіти, що мають бачити узгоджений знімок, — `REPEATABLE READ`; критичні фінансові розрахунки — `SERIALIZABLE`.

---

## 5. Висновки

У роботі створено базу даних бібліотеки з повним набором обмежень цілісності та відпрацьовано безпечну модифікацію даних (`INSERT`, `UPDATE`, `DELETE` з `WHERE`, `RETURNING`, попередньою перевіркою). Продемонстровано атомарність транзакцій, роботу `ROLLBACK` та `SAVEPOINT`, каскадні й обмежувальні зовнішні ключі, блокування `FOR UPDATE / NOWAIT / SKIP LOCKED` та різні рівні ізоляції. Реалізовано узагальнений тригер аудиту, версіонування записів з отриманням історичного стану, відкладені операції з автоматичним виконанням (`pg_cron`), складну бізнес-логіку у процедурах, рольову модель прав з обмеженням до рівня стовпців, контрольні точки з відновленням і представлення та функцію відкату змін за період. У ході виконання виявлено та виправлено кілька помилок у вихідному коді методички (`LASTVAL()`, синтаксис MySQL у `UPDATE/DELETE ... JOIN`, конфлікт назв тригерів).
