# SQL-проверки для PostgreSQL (схема стенда QA Kit)

Набор реальных проверочных запросов к таблицам из [`infra/postgres/migrations/001_schema.sql`](https://github.com/alekskobelev/qa_kit/blob/master/infra/postgres/migrations/001_schema.sql) (`orders`, `customers`, `products`, `order_items`, `payments`, `order_events`).

Подключение к локальному PostgreSQL 18 стенда: `127.0.0.1:15432`. Также в `qa_kit` (`5646400`) есть автонастраиваемый **Metabase** (`http://localhost:3001`, профиль `analytics`: `docker compose --profile analytics up -d metabase-init`, read-only роль `metabase_reader`). Подробные параметры — в руководстве запуска `qa_kit`.

---

## 1. Проверка сохранения заказа и привязки к клиенту (`LEFT JOIN`)

```sql
SELECT
    o.id            AS order_id,
    o.status,
    o.customer,
    o.customer_id,
    c.email         AS customer_email,
    c.segment,
    o.total_amount,
    o.currency,
    o.created_at
FROM orders o
LEFT JOIN customers c ON c.id = o.customer_id
WHERE o.id = 1;
```

## 2. Поиск заказов с неверной суммой относительно позиций (`JOIN` + `GROUP BY` + `HAVING`)

Выявляет расхождение между итогом в `orders.total_amount` и суммой `quantity * unit_price` в `order_items` (для заказов, у которых есть позиции).

```sql
SELECT
    o.id,
    o.total_amount,
    SUM(oi.quantity * oi.unit_price) AS calculated_amount,
    o.total_amount - SUM(oi.quantity * oi.unit_price) AS diff
FROM orders o
JOIN order_items oi ON oi.order_id = o.id
GROUP BY o.id, o.total_amount
HAVING o.total_amount <> SUM(oi.quantity * oi.unit_price);
```

## 3. Сверка заказов в статусе `paid` / `shipped` / `delivered` без успешной оплаты

> *Начиная с коммита `54e3b78` в `qa_kit` метод `POST /orders/{id}/pay` создаёт запись в `payments` (`succeeded` при успешной оплате, `declined` при отказе `402`/`403`), поэтому запрос полностью валиден на реальных данных стенда.*

```sql
SELECT
    o.id,
    o.status,
    o.total_amount,
    p.id        AS payment_id,
    p.status    AS payment_status,
    p.paid_at
FROM orders o
LEFT JOIN payments p ON p.order_id = o.id
WHERE o.status IN ('paid', 'shipped', 'delivered')
  AND p.id IS NULL
ORDER BY o.id DESC;
```

## 4. Поиск дубликатов событий смены статуса в `order_events` (`GROUP BY` + `HAVING`)

```sql
SELECT
    order_id,
    type,
    status,
    COUNT(*)                        AS events_count,
    ARRAY_AGG(event_id ORDER BY id) AS event_ids,
    MIN(created_at)                 AS first_at,
    MAX(created_at)                 AS last_at
FROM order_events
GROUP BY order_id, type, status
HAVING COUNT(*) > 1
ORDER BY last_at DESC;
```

## 5. Проверка доставки событий: заказы без единого события `order_created`

Помогает убедиться, что `worker-kafka` обработал сообщения из топика `order_events`.

```sql
SELECT
    o.id,
    o.customer,
    o.status,
    o.created_at
FROM orders o
LEFT JOIN order_events e
    ON e.order_id = o.id AND e.type = 'order_created'
WHERE e.id IS NULL
ORDER BY o.created_at DESC;
```

## 6. Расхождение текущего статуса заказа и последнего события (`DISTINCT ON`)

```sql
WITH latest_events AS (
    SELECT DISTINCT ON (order_id)
        order_id,
        event_id,
        type,
        status AS event_status,
        created_at
    FROM order_events
    ORDER BY order_id, created_at DESC, id DESC
)
SELECT
    o.id,
    o.status        AS order_status,
    le.event_status,
    le.event_id,
    le.type,
    le.created_at
FROM orders o
JOIN latest_events le ON le.order_id = o.id
WHERE o.status <> le.event_status;
```

## 7. Сводка заказов по статусам и сегментам клиентов (`JOIN` + `GROUP BY`)

```sql
SELECT
    COALESCE(c.segment, 'guest') AS segment,
    o.status,
    COUNT(*)                     AS orders_count,
    SUM(o.total_amount)          AS total_sum
FROM orders o
LEFT JOIN customers c ON c.id = o.customer_id
GROUP BY COALESCE(c.segment, 'guest'), o.status
ORDER BY segment, orders_count DESC;
```

## 8. Проверка отклонённых платежей (`payments.status = 'declined'`)

Помогает убедиться, что при отказах WireMock (`402` / `403`) платёж фиксируется как `declined`, а статус заказа остаётся `created`.

```sql
SELECT
    o.id         AS order_id,
    o.status     AS order_status,
    p.id         AS payment_id,
    p.amount,
    p.method,
    p.status     AS payment_status,
    p.paid_at
FROM payments p
JOIN orders o ON o.id = p.order_id
WHERE p.status = 'declined'
ORDER BY p.id DESC;
```
