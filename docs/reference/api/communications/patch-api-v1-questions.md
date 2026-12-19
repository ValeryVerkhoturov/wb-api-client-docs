---
title: "Работа с вопросами"
description: "В зависимости от тела запроса, метод позволяет: - отметить вопрос как просмотренный - отклонить вопрос - ответить на вопрос или отредактировать ответ"
---

# Работа с вопросами

```http
PATCH /api/v1/questions
```

**База:** `https://feedbacks-api.wildberries.ru` · **Модуль:** [`communications`](/reference/api/communications/) · **Раздел:** Вопросы · [Документация спецификации ↗](https://dev.wildberries.ru/en/docs/openapi/customer-communication#tag/questions/operation/patchV1Questions)

В зависимости от тела запроса, метод позволяет:

- отметить [вопрос](https://dev.wildberries.ru/openapi/customer-communication#tag/questions/operation/getV1Questions) как просмотренный
- отклонить вопрос
- ответить на вопрос или отредактировать ответ

Все ответы продавцов проходят предварительную модерацию перед публикацией

Отредактировать ответ на вопрос можно 1 раз в течение 60 дней после отправки ответа

[Лимит запросов](https://dev.wildberries.ru/openapi/api-information#tag/introduction/Limity-zaprosov) на один профиль продавца для всех методов категории **Вопросы и отзывы**:

| Тип                | Период | Лимит      | Интервал | Всплеск    |
| ------------------ | ------ | ---------- | -------- | ---------- |
| Персональный       | 1 сек  | 3 запроса  | 333 мс   | 6 запросов |
| Сервисный          | 1 сек  | 3 запроса  | 333 мс   | 6 запросов |
| Базовый с секретом | 1 сек  | 3 запроса  | 333 мс   | 6 запросов |
| Базовый            | 1 ч    | 5 запросов | 12 мин   | 1 запрос   |

---

В [песочнице](https://dev.wildberries.ru/sandbox) — максимум 1 запрос в секунду суммарно для всех методов категории **Вопросы и отзывы**.

## Тело запроса

`application/json` — схема `object`, необязательно

- один из вариантов: `object`, `object`

## Ответы

| Код   | Описание                            | Схема                         |
| ----- | ----------------------------------- | ----------------------------- |
| `200` | Успешно                             | `PatchV1QuestionsResponse200` |
| `400` | Неправильный запрос                 | `responseFeedbackQuestionErr` |
| `401` | Не авторизован                      | `object`                      |
| `402` | Требуется платёж                    | `object`                      |
| `403` | Доступ запрещён                     | `responseFeedbackQuestionErr` |
| `404` | Не найдено                          | `responseFeedbackQuestionErr` |
| `422` | Ошибка обработки параметров запроса | `responseFeedbackQuestionErr` |
| `429` | Слишком много запросов              | `object`                      |

**Структура `200`:**

- `data` `object`
- `error` `boolean` — Есть ли ошибка
- `errorText` `string` — Описание ошибки
- `additionalErrors` `string[]` — Дополнительные ошибки

**Структура `400`:**

- `data` `object`
- `error` `boolean` — Есть ли ошибка
- `errorText` `string` — Описание ошибки
- `additionalErrors` `string[]` — Дополнительные ошибки
- `requestId` `string`

**Структура `401`:**

- `title` `string` — Заголовок ошибки
- `detail` `string` — Детали ошибки
- `code` `string` — Внутренний код ошибки
- `requestId` `string` — Уникальный ID запроса
- `origin` `string` — ID внутреннего сервиса WB
- `status` `number` — HTTP статус-код
- `statusText` `string` — Расшифровка HTTP статус-кода
- `timestamp` `string` — Дата и время запроса

**Структура `402`:**

- `title` `string` — Заголовок ошибки
- `detail` `string` — Детали ошибки. Ошибка возвращается только сервисам из [Каталога решений для бизнеса](https://dev.wildberries.ru/business-solutions)

**Структура `403`:**

- `data` `object`
- `error` `boolean` — Есть ли ошибка
- `errorText` `string` — Описание ошибки
- `additionalErrors` `string[]` — Дополнительные ошибки
- `requestId` `string`

**Структура `404`:**

- `data` `object`
- `error` `boolean` — Есть ли ошибка
- `errorText` `string` — Описание ошибки
- `additionalErrors` `string[]` — Дополнительные ошибки
- `requestId` `string`

**Структура `422`:**

- `data` `object`
- `error` `boolean` — Есть ли ошибка
- `errorText` `string` — Описание ошибки
- `additionalErrors` `string[]` — Дополнительные ошибки
- `requestId` `string`

**Структура `429`:**

- `title` `string` — Заголовок ошибки
- `detail` `string` — Детали ошибки
- `code` `string` — Внутренний код ошибки
- `requestId` `string` — Уникальный ID запроса
- `origin` `string` — ID внутреннего сервиса WB
- `status` `number` — HTTP статус-код
- `statusText` `string` — Расшифровка HTTP статус-кода
- `timestamp` `string` — Дата и время запроса

## Примеры вызова

Аргументы показаны именами параметров — подставьте свои значения. Языки, в клиенте которых этой операции нет, не показаны.

::: code-group

```python [Python]
from wb_api_client.communications import Configuration, ApiClient
from wb_api_client.communications.api import CommunicationsApi

cfg = Configuration(access_token="<ваш JWT WB>")
api = CommunicationsApi(ApiClient(cfg))

result = api.patch_v1_questions(patch_v1_questions_request=...)
print(result)
```

```ts [TypeScript]
import {
  Configuration,
  CommunicationsApi,
} from "@valeryverkhoturov/wb-api-client/communications";

const cfg = new Configuration({});
cfg.setAccessToken("<ваш JWT WB>");
const api = new CommunicationsApi(cfg);

const { data } = await api.patchV1Questions(patchV1QuestionsRequest);
console.log(data);
```

```go [Go]
import (
	"context"
	"fmt"

	wbcommunications "github.com/ValeryVerkhoturov/wb-api-client-go/v10/communications"
)

cfg := wbcommunications.NewConfiguration()
cfg.SetAccessToken("<ваш JWT WB>")
client := wbcommunications.NewAPIClient(cfg)

result, _, err := client.CommunicationsAPI.PatchV1Questions(context.Background()).Execute()
if err != nil {
    panic(err)
}
fmt.Printf("%+v\n", result)
```

```java [Java]
import io.github.valeryverkhoturov.wbapi.communications.ApiClient;
import io.github.valeryverkhoturov.wbapi.communications.SecretString;
import io.github.valeryverkhoturov.wbapi.communications.api.CommunicationsApi;

ApiClient client = new ApiClient();
client.setAccessToken(new SecretString("<ваш JWT WB>"));
CommunicationsApi api = new CommunicationsApi(client);

System.out.println(api.patchV1Questions(patchV1QuestionsRequest));
```

```php [PHP]
use ValeryVerkhoturov\WbApiClient\Communications\Configuration;
use ValeryVerkhoturov\WbApiClient\Communications\SecretString;
use ValeryVerkhoturov\WbApiClient\Communications\Api\CommunicationsApi;
use GuzzleHttp\Client;

$config = (new Configuration())
    ->setAccessTokenSecret(new SecretString('<ваш JWT WB>'));
$api = new CommunicationsApi(new Client(), $config);

print_r($api->patchV1Questions());
```

```bsl [OneScript]
#Использовать "wb-api-client"

Настройки = Новый Конфигурация();
Настройки.УстановитьТокен("<ваш JWT WB>");
Клиент = Новый CommunicationsApi(Настройки);

Сообщить(Клиент.PatchV1Questions(Тело).Тело);
```

```csharp [C#]
using ValeryVerkhoturov.WbApiClient.Communications.Api;
using ValeryVerkhoturov.WbApiClient.Communications.Client;

var config = new Configuration();
config.AccessTokenSecret = new SecretString("<ваш JWT WB>");
var api = new CommunicationsApi(config);

Console.WriteLine(api.PatchV1Questions());
```

```rust [Rust]
use wb_api_client::communications::apis::{configuration::Configuration, communications_api};

#[tokio::main]
async fn main() {
    let mut cfg = Configuration::new();
    cfg.set_access_token("<ваш JWT WB>");

    let result = communications_api::patch_v1_questions(&cfg, patch_v1_questions_request).await;
    println!("{:#?}", result);
}
```

:::
