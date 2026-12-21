---
title: "Статистика медиакампаний"
description: "Метод доступен по Персональному токену, Сервисному токену, Базовому токену с секретом"
---

# Статистика медиакампаний

```http
POST /advert/v1/media/campaigns/stats
```

**База:** `https://advert-media-api.wildberries.ru` · **Модуль:** [`promotion`](/reference/api/promotion/) · **Раздел:** Статистика · [Документация спецификации ↗](https://dev.wildberries.ru/en/docs/openapi/promotion#tag/statistics/operation/postV1MediaCampaignsStats)

Метод [доступен](https://dev.wildberries.ru/openapi/api-information#tag/authorization/Pravila-ispolzovaniya-tokenov-dostupa-k-API) по
**Персональному** токену,
**Сервисному** токену,
**Базовому** токену **с секретом**

Метод формирует статистику кампаний в [новом разделе](https://seller.wildberries.ru/news-v2/news-details?id=10044) сервиса [WB Медиа](https://cmp.wildberries.ru/media).

[Лимит запросов](https://dev.wildberries.ru/openapi/api-information#tag/introduction/Limity-zaprosov) на один профиль продавца:

| Период | Лимит       | Интервал | Всплеск     |
| ------ | ----------- | -------- | ----------- |
| 1 мин  | 10 запросов | 6 сек    | 10 запросов |

## Тело запроса

`application/json` — схема `MediaStatsBaseRequest`, обязательно

- `campaignIds` `integer<int64>[]` — ID кампаний
- `dateFrom` `string` (обязательно) — Дата начала периода, включительно. В запросах с пагинацией указывайте то же значение, которое передано в первом запросе
- `dateTo` `string` (обязательно) — Дата окончания периода, включительно. В запросах с пагинацией указывайте то же значение, которое передано в первом запросе

## Ответы

| Код   | Описание               | Схема                                  |
| ----- | ---------------------- | -------------------------------------- |
| `200` | Успешно                | `PostV1MediaCampaignsStatsResponse200` |
| `400` | Неправильный запрос    | `StatsError`                           |
| `401` | Не авторизован         | `object`                               |
| `403` | Доступ запрещён        | `object`                               |
| `422` | Неправильный запрос    | `StatsError`                           |
| `429` | Слишком много запросов | `object`                               |

**Структура `200`:**

- `data` `object[]` — Статистика кампаний за указанный период
  - `campaignId` `integer<int64>` — ID медиакампании
  - `views` `integer<int64>` — Количество показов
  - `clicks` `integer<int64>` — Количество кликов
  - `ctr` `number<double>` — Кликабельность — отношение числа кликов к количеству показов, %
  - `reach` `integer<int64>` — Количество уникальных пользователей, увидевших рекламу
  - `sum` `string` — Затраты, ₽
  - `currency` `string<ISO 4217>` — Валюта
  - `cpc` `string` — Стоимость клика, ₽
  - `cpm` `string` — Стоимость за 1000 показов, ₽. Возвращается для кампаний с оплатой CPM
  - `paymentType` `string` — Тип оплаты: - `cpm` — за показы - `cpc` — за клик
  - `campaignType` `string` — Формат креатива кампании: - `banner` — баннер - `context_banner` — контекстный баннер - `push` — пуш-уведомление - `video` — видео - `brand_shelf` — брендовая полка - `pvz_banner` — баннер в пункте выдачи заказов (ПВЗ) - `product_banner` — товарный баннер
  - `attribution` `CampaignAttribution`
    - `postClick` `object` — Метрики кампании по кликам
      - `orders` `integer<int64>` — Количество заказов
      - `atbs` `integer<int64>` — Сколько раз товар добавили в корзину
      - `drr` `number<double>` — Доля рекламных расходов, %
    - `postView` `object` — Метрики кампании по показам
      - `orders` `integer<int64>` — Количество заказов
      - `atbs` `integer<int64>` — Сколько раз товар добавили в корзину
      - `drr` `number<double>` — Доля рекламных расходов, %
  - `video` `VideoStats`
    - `videoStarted` `integer<int64>` — Количество стартов воспроизведения видео
    - `vp25` `integer<int64>` — Количество досмотров до 25% длительности видео
    - `vp50` `integer<int64>` — Количество досмотров до 50% длительности видео
    - `vp75` `integer<int64>` — Количество досмотров до 75% длительности видео
    - `vp100` `integer<int64>` — Количество досмотров видео до конца
    - `completionRate` `number<double>` — Доля просмотров видео: отношение `vp100` к `videoStarted`. Если запусков видео не было, возвращается `0`
- `next` `string` — Параметр пагинации. Укажите полученное значение в следующем запросе, чтобы получить следующий пакет данных. Пустая строка `""` означает, что все данные получены

**Структура `400`:**

- `title` `string` — Заголовок ошибки
- `status` `integer<int64>` — HTTP статус-код
- `detail` `string` — Детали ошибки
- `origin` `string` — ID внутреннего сервиса WB
- `requestId` `string` — ID запроса
- `errors` `object[]`
  - `location` `string` — Параметр, где произошла ошибка
  - `message` `string` — Текст ошибки
  - `value` `object` — Значение параметра, где произошла ошибка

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

- один из вариантов: `StatsError`, `Response4XX`

**Структура `422`:**

- `title` `string` — Заголовок ошибки
- `status` `integer<int64>` — HTTP статус-код
- `detail` `string` — Детали ошибки
- `origin` `string` — ID внутреннего сервиса WB
- `requestId` `string` — ID запроса
- `errors` `object[]`
  - `location` `string` — Параметр, где произошла ошибка
  - `message` `string` — Текст ошибки
  - `value` `object` — Значение параметра, где произошла ошибка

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

result = api.post_v1_media_campaigns_stats(media_stats_base_request=..., next=..., limit=...)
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

const { data } = await api.postV1MediaCampaignsStats(mediaStatsBaseRequest, next, limit);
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

result, _, err := client.PromotionAPI.PostV1MediaCampaignsStats(context.Background()).MediaStatsBaseRequest(mediaStatsBaseRequest).Next(next).Limit(limit).Execute()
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

System.out.println(api.postV1MediaCampaignsStats(mediaStatsBaseRequest, next, limit));
```

```php [PHP]
use ValeryVerkhoturov\WbApiClient\Promotion\Configuration;
use ValeryVerkhoturov\WbApiClient\Promotion\SecretString;
use ValeryVerkhoturov\WbApiClient\Promotion\Api\PromotionApi;
use GuzzleHttp\Client;

$config = (new Configuration())
    ->setAccessTokenSecret(new SecretString('<ваш JWT WB>'));
$api = new PromotionApi(new Client(), $config);

print_r($api->postV1MediaCampaignsStats($media_stats_base_request));
```

```bsl [OneScript]
#Использовать "wb-api-client"

Настройки = Новый Конфигурация();
Настройки.УстановитьТокен("<ваш JWT WB>");
Клиент = Новый PromotionApi(Настройки);

Сообщить(Клиент.PostV1MediaCampaignsStats(Тело).Тело);
```

```csharp [C#]
using ValeryVerkhoturov.WbApiClient.Promotion.Api;
using ValeryVerkhoturov.WbApiClient.Promotion.Client;

var config = new Configuration();
config.AccessTokenSecret = new SecretString("<ваш JWT WB>");
var api = new PromotionApi(config);

Console.WriteLine(api.PostV1MediaCampaignsStats(mediaStatsBaseRequest));
```

```rust [Rust]
use wb_api_client::promotion::apis::{configuration::Configuration, promotion_api};

#[tokio::main]
async fn main() {
    let mut cfg = Configuration::new();
    cfg.set_access_token("<ваш JWT WB>");

    let result = promotion_api::post_v1_media_campaigns_stats(&cfg, media_stats_base_request, next, limit).await;
    println!("{:#?}", result);
}
```

:::
