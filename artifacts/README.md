# QA-артефакты Александра Скобелева

Набор практических и обезличенных материалов по ручному, API и SQL-тестированию:

1. **[Postman-коллекция для REST API стенда QA Kit](postman/qa_kit_rest_api.postman_collection.json)** и [локальное окружение](postman/qa_kit_local.postman_environment.json)
   - Охватывает реальные эндпоинты [alekskobelev/qa_kit](https://github.com/alekskobelev/qa_kit) (`512ed07`, русифицированные демо-данные: ФИО, 30 городов, товары и комментарии): `GET /health` (`postgres`, `redis`), `GET /customers`, `GET /products` (`X-Cache`), `POST/GET /orders` (вкл. `city` и `items`), `404` по несуществующему `customer_id`, переходы `pay / ship / deliver / cancel`, границы пагинации, Redis `X-Cache` (`MISS → HIT`), платежи через WireMock (`402` карта `0000`, `403` антифрод `>= 500 000 RUB`), `GET /orders/{id}/events` и Chaos-сценарий (`POST /chaos` → `503` → `POST /chaos/reset`) — **37 запросов** в 5 папках.
   - Доступна работа как напрямую (`http://localhost:8000`), так и через **Nginx API Gateway** (`http://localhost:8088/api` — достаточно поменять `baseUrl` в окружении); сам стенд также поддерживает `Idempotency-Key` на `/pay`, W3C `traceparent` и Kafka DLQ (`order_events_dlq`).
2. **[SQL-проверки для PostgreSQL (схема QA Kit)](sql-checks.md)** — **8 реальных проверочных запросов** (`LEFT JOIN`, `JOIN`, `GROUP BY`, `HAVING`, `DISTINCT ON`, проверка `payments.status = 'declined'`) к таблицам `orders`, `customers`, `order_items`, `payments`, `order_events`.
3. **[Пример обезличенного баг-репорта](bug-report-example.md)** (`BUG-1042`) — двойной клик «Оплатить» при медленной сети (race condition, `500` вместо `409 Conflict`, SQL с `event_id` и рекомендация по декомпозиции FE/BE).
4. **[Примеры обезличенных тест-кейсов, State Machine и Smoke-чек-листа](test-cases-example.md)** — матрица из 8 кейсов с приоритетами `P0/P1/P2`, контуром (`qa_kit` vs `B2B-портал`), teardown-оговоркой, таблицами State Machine и граничных значений пагинации.

## Как запустить Postman-коллекцию против QA Kit

1. Поднимите локальный стенд [qa_kit](https://github.com/alekskobelev/qa_kit):
   ```powershell
   git clone https://github.com/alekskobelev/qa_kit.git
   cd qa_kit
   docker compose up -d --build
   ```
2. Импортируйте оба файла из папки `postman/` в **Postman** (выберите окружение `QA Kit — Local (localhost:8000)`) и запустите **Collection Runner по порядку папок (`01 → 05`)**, либо через CLI (**Newman**):
   ```powershell
   npx newman run artifacts/postman/qa_kit_rest_api.postman_collection.json `
     -e artifacts/postman/qa_kit_local.postman_environment.json
   ```

> **Примечания:**
> - Папки `04` и `05` переиспользуют переменные из `01`–`03`, поэтому запускайте коллекцию целиком по порядку (`01 → 05`). Финальный шаг в `05` автоматически вызывает `POST /chaos/reset`.
> - У учебного стенда `qa_kit` отсутствует авторизация, поэтому кейс `401/403/IDOR` вынесен в матрицу тест-кейсов (`TC-06`) для коммерческого портала.
> - Баг-репорт и тест-кейсы носят иллюстративный обезличенный характер; коммерческие данные работодателя не публикуются.
