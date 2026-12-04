# ai-api-testing

API-регресія публічного [Swagger Petstore](https://petstore.swagger.io/) (`https://petstore.swagger.io/v2`),
побудована за його OpenAPI-специфікацією: <https://petstore.swagger.io/v2/swagger.json>.

## Що всередині

```
collections/petstore-collection.json   Postman-колекція (формат v2.1)
results/                               сирі результати запусків (JSON/JUnit), у git не потрапляють
reports/                               HTML-звіти, у git не потрапляють
```

### Сценарій колекції

| # | Запит | Очікування |
|---|-------|------------|
| 1 | `POST /pet` (Create pet) | 200, схема `Pet`, відповідь дорівнює надісланому тілу |
| 2 | `GET /pet/{petId}` | 200, схема `Pet`, дані збігаються зі створеними |
| 3 | `PUT /pet` (Update pet) | 200, схема `Pet`, відповідь дорівнює оновленому тілу, `status = sold` |
| 4 | `GET /pet/{petId}` | 200, схема `Pet`, дані відображають оновлення |
| 5 | `DELETE /pet/{petId}` | 200, схема `ApiResponse`, `message = petId` |
| 6 | `GET /pet/{petId}` (Verify deletion) | 404, схема `ApiResponse`, `Pet not found` |

Принципи:

- **`baseUrl`** — змінна колекції (за замовчуванням `https://petstore.swagger.io/v2`).
- **`petId`** генерується унікальним у pre-request скрипті кроку 1 (`Date.now() * 1000 + random`).
  Ім'я, категорія й теги теж випадкові. Фіксованих тестових даних немає.
- **Перевірки** в кожному запиті: статус-код, `Content-Type`, JSON-схема відповіді
  (з визначень `Pet` / `ApiResponse` в OpenAPI) та узгодженість даних із тим, що було надіслано.
  Для всіх запитів також перевіряється час відповіді (`maxResponseTimeMs`).
- **Прибирання**: колекція видаляє створений запис (крок 5), перевіряє видалення (крок 6)
  і очищає службові змінні.

### Особливості публічного Petstore

- В OpenAPI для `POST /pet`, `PUT /pet` і `DELETE /pet/{petId}` описані лише коди помилок
  (400/404/405). Успішний код 200 — це фактична поведінка сервісу, звірена вручну.
- Сервіс працює на кількох бекендах і є *eventually consistent*: одразу після запису читання
  може ненадовго повернути 404 або старі дані. Тому кроки 2, 4, 5, 6 самі повторюють запит
  (до `maxRetries` разів з паузою `retryDelayMs`). Повтори працюють у Collection Runner і Newman.
  При ручному Send окремого запиту повтору немає.

## Як запустити

### Postman (GUI)

1. **Import** → файл `collections/petstore-collection.json`.
2. Відкрити колекцію → **Run collection** → **Run**.

### Newman (командний рядок)

Потрібен [Node.js](https://nodejs.org/) LTS.

```powershell
npm install -g newman newman-reporter-htmlextra
```

```powershell
newman run collections/petstore-collection.json `
  --reporters cli,junit,json,htmlextra `
  --reporter-junit-export results/junit.xml `
  --reporter-json-export results/run.json `
  --reporter-htmlextra-export reports/report.html
```

Інший стенд можна задати без зміни файлу:

```powershell
newman run collections/petstore-collection.json --env-var "baseUrl=https://petstore.swagger.io/v2"
```

Змінні колекції, які можна перевизначити через `--env-var`: `baseUrl`, `maxRetries`,
`retryDelayMs`, `maxResponseTimeMs`.
