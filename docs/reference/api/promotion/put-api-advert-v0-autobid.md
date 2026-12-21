---
title: "Управление автобиддером"
description: "Метод доступен по Персональному токену, Сервисному токену, Базовому токену с секретом"
---

# Управление автобиддером

```http
PUT /api/advert/v0/autobid
```

**База:** `https://advert-api.wildberries.ru` · **Модуль:** [`promotion`](/reference/api/promotion/) · **Раздел:** Управление кампаниями · [Документация спецификации ↗](https://dev.wildberries.ru/en/docs/openapi/promotion#tag/campaignManagement/operation/putV0Autobid)

Метод [доступен](https://dev.wildberries.ru/openapi/api-information#tag/authorization/Pravila-ispolzovaniya-tokenov-dostupa-k-API) по
**Персональному** токену,
**Сервисному** токену,
**Базовому** токену **с секретом**

Метод включает или выключает автобиддер, а также обновляет его настройки для кампаний с типом оплаты `cpc` — за клики.

Для кампаний в статусах `4`, `9` и `11`.

Автобиддер автоматически регулирует ставки, чтобы карточка товара занимала выбранные позиции в поисковой выдаче.

[Лимит запросов](https://dev.wildberries.ru/openapi/api-information#tag/introduction/Limity-zaprosov) на один профиль продавца:

| Период | Лимит    | Интервал | Всплеск  |
| ------ | -------- | -------- | -------- |
| 1 сек  | 1 запрос | 1 сек    | 1 запрос |

## Тело запроса

`application/json` — схема `V0PutAutobidRequest`, обязательно

- `advertId` `integer<int64>` (обязательно) — ID кампании
- `settings` `V0PutAutobidSetting[]` (обязательно) — Настройки автобиддера
  - `nmId` `integer<int64>` (обязательно) — Артикул WB
  - `enabled` `boolean` (обязательно) — Установить статус автобиддера: - `true` — включен - `false` — выключен. При выключении автобиддера его текущие настройки сохраняются и применяются при повторном запуске
  - `positionRange` `V0AutobidPositionRangeRequest`
    - `from` `integer<int32>` (обязательно) — Начало диапазона
    - `to` `integer<int32>` (обязательно) — Конец диапазона
  - `maxBid` `integer<int64>` — Максимальная ставка за клик в разменных единицах — 0,01 от базовой валюты [профиля продавца](https://cmp.wildberries.ru/campaigns/finances). Параметр обязателен при `"enabled":true` и должен быть кратным шагу ставки. Чтобы получить максимально допустимое значение ставки и её шаг, используйте метод получения [конфигурационных значений продвижения](https://dev.wildberries.ru/openapi/docs/openapi/promotion#tag/campaignManagement/operation/getV1Config): - `cpcMaxBid` — максимальная ставка - `cpcStep` — шаг ставки Чтобы получить минимально допустимое значение ставки, используйте метод получения [минимальных ставок для карточек товаров](https://dev.wildberries.ru/openapi/docs/openapi/promotion#tag/creatingCampaigns/operation/postV1BidsMin). В запросе укажите `"type":"search"`

## Ответы

| Код   | Описание               | Схема                    |
| ----- | ---------------------- | ------------------------ |
| `200` | Успешно                | —                        |
| `400` | Неправильный запрос    | `StandardizedBatchError` |
| `401` | Не авторизован         | `object`                 |
| `403` | Доступ запрещён        | `Response4XX`            |
| `429` | Слишком много запросов | `object`                 |

**Структура `400`:**

- `detail` `string` — Детали ошибки
- `origin` `string` — ID внутреннего сервиса WB
- `request_id` `string` — Уникальный ID запроса
- `status` `integer<int64>` — HTTP статус-код
- `title` `string` — Заголовок ошибки

**Структура `401`:**

- `title` `string` — Заголовок ошибки
- `detail` `string` — Детали ошибки
- `code` `string` — Внутренний код ошибки
- `requestId` `string` — Уникальный ID запроса
- `origin` `string` — ID внутреннего сервиса WB
- `status` `number` — HTTP статус-код
- `statusText` `string` — Расшифровка HTTP статус-кода
- `timestamp` `string` — Дата и время запроса

**Структура `403`:**

- `title` `string` — Заголовок ошибки
- `detail` `string` — Детали ошибки
- `code` `string` — Внутренний код ошибки
- `requestId` `string` — ID запроса
- `origin` `string` — ID внутреннего сервиса WB
- `status` `number` — HTTP статус-код
- `statusText` `string` — Расшифровка HTTP статус-кода
- `timestamp` `string` — Дата и время запроса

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
from wb_api_client.promotion import Configuration, ApiClient
from wb_api_client.promotion.api import PromotionApi

cfg = Configuration(access_token="<ваш JWT WB>")
api = PromotionApi(ApiClient(cfg))

result = api.put_v0_autobid(v0_put_autobid_request=...)
print(result)
```

```ts [TypeScript]
import {
  Configuration,
  PromotionApi,
} from "@valeryverkhoturov/wb-api-client/promotion";

const cfg = new Configuration({});
cfg.setAccessToken("<ваш JWT WB>");
const api = new PromotionApi(cfg);

const { data } = await api.putV0Autobid(v0PutAutobidRequest);
console.log(data);
```

```go [Go]
import (
	"context"
	"fmt"

	wbpromotion "github.com/ValeryVerkhoturov/wb-api-client-go/v11/promotion"
)

cfg := wbpromotion.NewConfiguration()
cfg.SetAccessToken("<ваш JWT WB>")
client := wbpromotion.NewAPIClient(cfg)

result, _, err := client.PromotionAPI.PutV0Autobid(context.Background()).V0PutAutobidRequest(v0PutAutobidRequest).Execute()
if err != nil {
    panic(err)
}
fmt.Printf("%+v\n", result)
```

```java [Java]
import io.github.valeryverkhoturov.wbapi.promotion.ApiClient;
import io.github.valeryverkhoturov.wbapi.promotion.SecretString;
import io.github.valeryverkhoturov.wbapi.promotion.api.PromotionApi;

ApiClient client = new ApiClient();
client.setAccessToken(new SecretString("<ваш JWT WB>"));
PromotionApi api = new PromotionApi(client);

System.out.println(api.putV0Autobid(v0PutAutobidRequest));
```

```php [PHP]
use ValeryVerkhoturov\WbApiClient\Promotion\Configuration;
use ValeryVerkhoturov\WbApiClient\Promotion\SecretString;
use ValeryVerkhoturov\WbApiClient\Promotion\Api\PromotionApi;
use GuzzleHttp\Client;

$config = (new Configuration())
    ->setAccessTokenSecret(new SecretString('<ваш JWT WB>'));
$api = new PromotionApi(new Client(), $config);

print_r($api->putV0Autobid($v0_put_autobid_request));
```

```bsl [OneScript]
#Использовать "wb-api-client"

Настройки = Новый Конфигурация();
Настройки.УстановитьТокен("<ваш JWT WB>");
Клиент = Новый PromotionApi(Настройки);

Сообщить(Клиент.PutV0Autobid(Тело).Тело);
```

```csharp [C#]
using ValeryVerkhoturov.WbApiClient.Promotion.Api;
using ValeryVerkhoturov.WbApiClient.Promotion.Client;

var config = new Configuration();
config.AccessTokenSecret = new SecretString("<ваш JWT WB>");
var api = new PromotionApi(config);

Console.WriteLine(api.PutV0Autobid(v0PutAutobidRequest));
```

```rust [Rust]
use wb_api_client::promotion::apis::{configuration::Configuration, promotion_api};

#[tokio::main]
async fn main() {
    let mut cfg = Configuration::new();
    cfg.set_access_token("<ваш JWT WB>");

    let result = promotion_api::put_v0_autobid(&cfg, v0_put_autobid_request).await;
    println!("{:#?}", result);
}
```

:::
