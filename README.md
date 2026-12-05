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

### GitHub Actions

Workflow [`.github/workflows/newman.yml`](.github/workflows/newman.yml) — **API regression (Newman)**:

- Node 20, `newman@6`, `newman-reporter-htmlextra@1`, репортери `cli`, `json`, `htmlextra`.

#### Коли запускається

| Подія | Jira gate | Регресія |
|-------|-----------|----------|
| push у `main` (змінилися `collections/**` або workflow) | ні | завжди |
| вручну, **Run workflow** без прапорця | ні | завжди |
| вручну, **Run workflow** з прапорцем `jira_gate` | так | лише якщо gate знайшов тікети |
| за розкладом: **щопонеділка о 07:00 UTC** | так | лише якщо gate знайшов тікети |

Розклад GitHub виконує лише з гілки за замовчуванням (`main`); старт може запізнюватися на кілька хвилин.

#### Jobs

1. **`jira-gate`** (тільки schedule і ручний запуск з `jira_gate`):
   - перевіряє, що задані `JIRA_BASE_URL`, `JIRA_EMAIL`, `JIRA_API_TOKEN`; якщо чогось бракує,
     **запуск падає** з явною помилкою, а не пропускається мовчки;
   - перевіряє справжній вхід через `GET /rest/api/3/myself`: потрібні HTTP 200 і активний
     акаунт типу `atlassian` (Jira може відповісти анонімно — 200 і 0 тікетів, тому самого
     статусу 200 недостатньо); якщо Jira показує email акаунта, він має збігатися з `JIRA_EMAIL`;
   - шукає тікети через `POST /rest/api/3/search/jql` із JQL
     `labels = "api-testing" AND status = "Ready for QA" ORDER BY key ASC`
     (написання лейбла й статусу звірено з Jira; JQL можна перевизначити змінною `JIRA_GATE_JQL`);
   - пише знайдені тікети з посиланнями в summary запуску. 0 тікетів → регресія пропускається.
2. **`newman`** — прогін колекції, завантаження артефактів.
3. **`publish-report`** — лише якщо Newman справді відпрацював і створив JSON-звіт
   (зокрема коли assertions впали): пише в summary запуску таблицю
   requests / test-scripts / assertions (executed і failed) і список падінь.

#### Налаштування Jira gate

| Назва | Тип | Значення |
|-------|-----|----------|
| `JIRA_BASE_URL` | repository variable | адреса сайту Jira, напр. `https://<site>.atlassian.net` |
| `JIRA_EMAIL` | secret | email Atlassian-акаунта, від імені якого створено API-токен |
| `JIRA_API_TOKEN` | secret | API-токен цього акаунта (https://id.atlassian.com/manage-profile/security/api-tokens, **Create API token**, без scopes) |
| `JIRA_GATE_JQL` | repository variable, необов'язкова | власний JQL замість стандартного |

```powershell
gh variable set JIRA_BASE_URL --repo <owner>/ai-api-testing --body "https://<site>.atlassian.net"
```

```powershell
gh secret set JIRA_EMAIL --repo <owner>/ai-api-testing
```

```powershell
gh secret set JIRA_API_TOKEN --repo <owner>/ai-api-testing
```

`gh secret set` без `--body` запитує значення інтерактивно, тож воно не потрапляє в історію терміналу.

> Репозиторій публічний: summary запусків (зокрема назви й посилання на тікети з Jira gate)
> бачать усі. Самі секрети GitHub маскує в логах.

## Звіти

Кожен запуск зберігає два артефакти (14 днів), навіть якщо assertions впали:

| Артефакт | Файл | Для чого |
|----------|------|----------|
| `newman-html-report` | `report.html` | HTML-звіт htmlextra: підсумок, кожен запит, assertions, тіла запитів і відповідей |
| `newman-report` | `newman-report.json` | сирий JSON-звіт Newman для машинної обробки |

Як відкрити HTML-звіт:

1. **Actions** → потрібний запуск **API regression (Newman)**.
2. Унизу сторінки, розділ **Artifacts** → **newman-html-report** (завантажиться zip).
3. Розпакувати й відкрити `report.html` у браузері.

Швидкий підсумок (скільки assertions пройшло/впало) видно і без завантаження:
на сторінці запуску, у **summary** від job **Publish report summary**, або в логу:
job **Run Petstore collection** → крок **Run collection**, таблиця в кінці.

Звіт навмисно не публікується на GitHub Pages: репозиторій приватний, а на безкоштовному
плані Pages доступні лише для публічних репозиторіїв.
