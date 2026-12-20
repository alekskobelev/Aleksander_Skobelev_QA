# QA-артефакты Александра Скобелева

Набор практических и обезличенных материалов по ручному и API-тестированию:

1. **[Postman-коллекция для REST API стенда QA Kit](postman/qa_kit_rest_api.postman_collection.json)** и [локальное окружение](postman/qa_kit_local.postman_environment.json)
   - Охватывает реальные эндпоинты [alekskobelev/qa_kit](https://github.com/alekskobelev/qa_kit): `GET /health`, `GET /customers`, `GET /products`, `POST/GET /orders`, переходы `pay / ship / deliver / cancel` и негативные/граничные проверки (`400`, `404`, `422`).
   - Включает `pm.test(...)` проверки статус-кодов, обязательных полей, типов, заголовков пагинации (`X-Total-Count`, `X-Page`, `X-Per-Page`, `X-Total-Pages`), времени ответа и прокидывания переменных между запросами (`customerId`, `orderId`, `cancelOrderId`).
2. **[Пример обезличенного баг-репорта](bug-report-example.md)** (`BUG-1042`) — двойной клик «Оплатить» при медленной сети (race condition, `500` вместо `400/409`, проверка SQL и DevTools/Charles).
3. **[Примеры обезличенных тест-кейсов и Smoke-чек-листа](test-cases-example.md)** — матрица из 8 кейсов (позитивные, негативные, граничные значения, IDOR/права доступа, интеграция с CRM/WireMock, mobile PUSH/диплинки) и релизный чек-лист.

## Как запустить Postman-коллекцию против QA Kit

1. Поднимите локальный стенд [qa_kit](https://github.com/alekskobelev/qa_kit):
   ```powershell
   git clone https://github.com/alekskobelev/qa_kit.git
   cd qa_kit
   docker compose up -d --build
   ```
2. Импортируйте оба файла из папки `postman/` в **Postman** (выберите окружение `QA Kit — Local (localhost:8000)`) и запустите **Collection Runner**, либо через CLI (**Newman**):
   ```powershell
   npx newman run artifacts/postman/qa_kit_rest_api.postman_collection.json `
     -e artifacts/postman/qa_kit_local.postman_environment.json
   ```

> **Примечание:** баг-репорт и тест-кейсы носят иллюстративный обезличенный характер; коммерческие проекты и реальные данные работодателя не публикуются.
