---
title: "Плоская статистика кампаний"
description: "Метод формирует статистику кампаний в плоском формате (без вложенной иерархии) с разделением по зонам показов и типам конверсии."
---

# Плоская статистика кампаний

```http
GET /api/advert/v4/fullstats
```

**База:** `https://advert-api.wildberries.ru` · **Модуль:** [`promotion`](/reference/api/promotion/) · **Раздел:** Статистика · [Документация спецификации ↗](https://dev.wildberries.ru/en/docs/openapi/promotion#tag/statistics/operation/getV4Fullstats)

Метод формирует статистику кампаний в плоском формате (без вложенной иерархии) с разделением по зонам показов и типам конверсии.

Максимальный период в запросе — 31 день.

Для кампаний в статусах `7`, `9` и `11`.

[Лимит запросов](https://dev.wildberries.ru/openapi/api-information#tag/introduction/Limity-zaprosov) на один профиль продавца:

| Тип                | Период | Лимит     | Интервал | Всплеск  |
| ------------------ | ------ | --------- | -------- | -------- |
| Персональный       | 1 мин  | 3 запроса | 20 сек   | 1 запрос |
| Сервисный          | 1 мин  | 3 запроса | 20 сек   | 1 запрос |
| Базовый с секретом | 1 мин  | 3 запроса | 20 сек   | 1 запрос |
| Базовый            | 1 ч    | 1 запрос  | 1 ч      | 1 запрос |

## Параметры

| Имя         | Где   | Тип                | Обяз. | Описание                 |
| ----------- | ----- | ------------------ | ----- | ------------------------ |
| `advertIds` | query | `integer<int64>[]` | да    | Список ID кампаний       |
| `beginDate` | query | `string`           | да    | Дата начала интервала    |
| `endDate`   | query | `string`           | да    | Дата окончания интервала |

## Ответы

| Код   | Описание               | Схема                    |
| ----- | ---------------------- | ------------------------ |
| `200` | Успешно                | `V4FullStatsResponse`    |
| `400` | Неправильный запрос    | `StandardizedBatchError` |
| `401` | Не авторизован         | `object`                 |
| `403` | Доступ запрещён        | `object`                 |
| `429` | Слишком много запросов | `object`                 |

**Структура `200`:**

- `rows` `V4FullStatsRow[]`
  - `advertId` `integer<int64>` — ID рекламной кампании
  - `nmId` `integer<int64>` — Артикул WB
  - `date` `string` — Дата, за которую предоставлены данные
  - `placement` `V4FullStatsPlacement`
  - `conversionType` `V4FullStatsConversionType`
  - `currency` `string<ISO 4217>` — Валюта [профиля продавца](https://cmp.wildberries.ru/campaigns/finances)
  - `views` `integer<int64>` — Показы. Для `"conversionType":"multicard"` и `"conversionType":"associated"` возвращается `0`, если показ был на другом товаре
  - `clicks` `integer<int64>` — Количество кликов. Только для `"conversionType":"direct"`
  - `ctr` `number<double>` — Кликабельность — отношение числа кликов к количеству показов, %
  - `cpc` `number<double>` — Стоимость клика в базовых единицах валюты [профиля продавца](https://cmp.wildberries.ru/campaigns/finances)
  - `sum` `number<double>` — Затраты в базовых единицах валюты [профиля продавца](https://cmp.wildberries.ru/campaigns/finances). Только для `"conversionType":"direct"`. Может отличаться от фактических списаний в методе получения [истории затрат](https://dev.wildberries.ru/openapi/promotion#tag/finances/operation/getV1Upd)
  - `atbs` `integer<int64>` — Сколько раз товар добавили в корзину
  - `orders` `integer<int64>` — Количество заказов
  - `cr` `number<double>` — Отношение количества заказов к общему количеству кликов
  - `shks` `integer<int64>` — Количество заказанных товаров, шт.
  - `sumPrice` `number<double>` — Сумма заказов в базовых единицах валюты [профиля продавца](https://cmp.wildberries.ru/campaigns/finances)
  - `canceled` `integer<int64>` — Количество отмен
  - `avgPos` `number<double>` — Средняя позиция товара на страницах поисковой выдачи. Возвращается только при комбинации значений `"placement":search` и `"conversionType":"direct"`

**Структура `400`:**

- `detail` `Detail`
- `origin` `Origin`
- `request_id` `RequestId`
- `status` `Status`
- `title` `Title`

**Структура `401`:**

- `title` `string` — Заголовок ошибки
- `detail` `string` — Детали ошибки
- `code` `string` — Внутренний код ошибки
- `requestId` `string` — ID запроса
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
- `requestId` `string` — ID запроса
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

result = api.get_v4_fullstats(advert_ids=..., begin_date=..., end_date=...)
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

const { data } = await api.getV4Fullstats(advertIds, beginDate, endDate);
console.log(data);
```

```go [Go]
import (
	"context"
	"fmt"

	wbpromotion "github.com/ValeryVerkhoturov/wb-api-client-go/v12/promotion"
)

cfg := wbpromotion.NewConfiguration()
cfg.SetAccessToken("<ваш JWT WB>")
client := wbpromotion.NewAPIClient(cfg)

result, _, err := client.PromotionAPI.GetV4Fullstats(context.Background()).AdvertIds(advertIds).BeginDate(beginDate).EndDate(endDate).Execute()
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

System.out.println(api.getV4Fullstats(advertIds, beginDate, endDate));
```

```php [PHP]
use ValeryVerkhoturov\WbApiClient\Promotion\Configuration;
use ValeryVerkhoturov\WbApiClient\Promotion\SecretString;
use ValeryVerkhoturov\WbApiClient\Promotion\Api\PromotionApi;
use GuzzleHttp\Client;

$config = (new Configuration())
    ->setAccessTokenSecret(new SecretString('<ваш JWT WB>'));
$api = new PromotionApi(new Client(), $config);

print_r($api->getV4Fullstats($advert_ids, $begin_date, $end_date));
```

```bsl [OneScript]
#Использовать "wb-api-client"

Настройки = Новый Конфигурация();
Настройки.УстановитьТокен("<ваш JWT WB>");
Клиент = Новый PromotionApi(Настройки);

Сообщить(Клиент.GetV4Fullstats(advertIds, beginDate, endDate).Тело);
```

```csharp [C#]
using ValeryVerkhoturov.WbApiClient.Promotion.Api;
using ValeryVerkhoturov.WbApiClient.Promotion.Client;

var config = new Configuration();
config.AccessTokenSecret = new SecretString("<ваш JWT WB>");
var api = new PromotionApi(config);

Console.WriteLine(api.GetV4Fullstats(advertIds, beginDate, endDate));
```

```rust [Rust]
use wb_api_client::promotion::apis::{configuration::Configuration, promotion_api};

#[tokio::main]
async fn main() {
    let mut cfg = Configuration::new();
    cfg.set_access_token("<ваш JWT WB>");

    let result = promotion_api::get_v4_fullstats(&cfg, advert_ids, begin_date, end_date).await;
    println!("{:#?}", result);
}
```

:::
