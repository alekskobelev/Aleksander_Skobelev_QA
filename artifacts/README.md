# QA-артефакты Александра Скобелева

Набор практических и обезличенных материалов по ручному, API и SQL-тестированию:

1. **[Postman-коллекция для REST API стенда QA Kit](postman/qa_kit_rest_api.postman_collection.json)** и [локальное окружение](postman/qa_kit_local.postman_environment.json)
   - Охватывает реальные эндпоинты [alekskobelev/qa_kit](https://github.com/alekskobelev/qa_kit): `GET /health`, `GET /customers`, `GET /products`, `POST/GET /orders`, переходы `pay / ship / deliver / cancel` (включая `paid → cancelled`) и негативные/граничные проверки (`page=0`, `per_page=0/501`, `page=999999`, `status=unknown_status`, нечисловой `order_id`, запрещённые пропуски и переходы из конечных статусов — **26 запросов**).
   - Включает `pm.test(...)` проверки статус-кодов, `Content-Type: application/json`, обязательных полей, типов, заголовков пагинации (`X-Total-Count`, `X-Page`, `X-Per-Page`, `X-Total-Pages`), времени ответа и прокидывания переменных между запросами (`customerId`, `orderId`, `cancelOrderId`, `paidCancelOrderId`).
2. **[SQL-проверки для PostgreSQL (схема QA Kit)](sql-checks.md)** — 7 реальных проверочных запросов (`LEFT JOIN`, `JOIN`, `GROUP BY`, `HAVING`, `DISTINCT ON`) к таблицам `orders`, `customers`, `order_items`, `payments`, `order_events`.
3. **[Пример обезличенного баг-репорта](bug-report-example.md)** (`BUG-1042`) — двойной клик «Оплатить» при медленной сети (race condition, `500` вместо `409 Conflict`, SQL с `event_id` и рекомендация по декомпозиции FE/BE).
4. **[Примеры обезличенных тест-кейсов, State Machine и Smoke-чек-листа](test-cases-example.md)** — матрица из 8 кейсов с приоритетами `P0/P1/P2`, teardown-оговоркой, таблицами State Machine и граничных значений пагинации.

## Как запустить Postman-коллекцию против QA Kit

1. Поднимите локальный стенд [qa_kit](https://github.com/alekskobelev/qa_kit):
   ```powershell
   git clone https://github.com/alekskobelev/qa_kit.git
   cd qa_kit
   docker compose up -d --build
   ```
2. Импортируйте оба файла из папки `postman/` в **Postman** (выберите окружение `QA Kit — Local (localhost:8000)`) и запустите **Collection Runner по порядку папок (`01 → 04`)**, либо через CLI (**Newman**):
   ```powershell
   npx newman run artifacts/postman/qa_kit_rest_api.postman_collection.json `
     -e artifacts/postman/qa_kit_local.postman_environment.json
   ```

> **Примечания:**
> - Папка `04. Negative & Boundary Checks` использует переменные `orderId` и `cancelOrderId`, созданные в папках `02` и `03`, поэтому запускать коллекцию нужно целиком по порядку.
> - У учебного стенда `qa_kit` отсутствует авторизация, поэтому проверок `401/403`/IDOR в Postman-коллекции нет — этот сценарий вынесен в матрицу тест-кейсов (`TC-06`) для коммерческого портала.
> - Баг-репорт и тест-кейсы носят иллюстративный обезличенный характер; коммерческие данные работодателя не публикуются.
