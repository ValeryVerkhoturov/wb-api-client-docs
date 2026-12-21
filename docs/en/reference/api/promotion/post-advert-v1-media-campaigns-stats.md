---
title: "Media Campaign Statistics"
description: "The method allows to get statistics of WB Media campaigns."
---

# Media Campaign Statistics

```http
POST /advert/v1/media/campaigns/stats
```

**Base URL:** `https://advert-media-api.wildberries.ru` · **Module:** [`promotion`](/en/reference/api/promotion/) · **Section:** Statistics · [Specification doc ↗](https://dev.wildberries.ru/en/docs/openapi/promotion#tag/statistics/operation/postV1MediaCampaignsStats)

The method allows to get statistics of [WB Media](https://cmp.wildberries.ru/media) campaigns.

[Request limit](https://dev.wildberries.ru/openapi/api-information#tag/introduction/Rate-Limits) per one seller account:

| Period | Limit       | Interval | Burst       |
| ------ | ----------- | -------- | ----------- |
| 1 min  | 10 requests | 6 s      | 10 requests |

## Request body

`application/json` — schema `MediaStatsBaseRequest`, required

- `campaignIds` `integer<int64>[]` — Campaign IDs
- `dateFrom` `string` (required) — The start date of the period, inclusive. In paginated requests, specify the same value that was passed in the first request
- `dateTo` `string` (required) — The end date of the period, inclusive. In paginated requests, specify the same value that was passed in the first request

## Responses

| Code  | Description         | Schema                                 |
| ----- | ------------------- | -------------------------------------- |
| `200` | Success             | `PostV1MediaCampaignsStatsResponse200` |
| `400` | Bad request         | `StatsError`                           |
| `401` | Unauthorized        | `object`                               |
| `403` | Access denied       | `object`                               |
| `422` | Неправильный запрос | `StatsError`                           |
| `429` | Too many requests   | `object`                               |

**Structure `200`:**

- `data` `object[]` — Campaign statistics for the specified period
  - `campaignId` `integer<int64>` — Media campaign ID
  - `views` `integer<int64>` — Number of views
  - `clicks` `integer<int64>` — Number of clicks
  - `ctr` `number<double>` — Click-through rate — the ratio of clicks to displays, %
  - `reach` `integer<int64>` — Number of unique users who saw the ad
  - `sum` `string` — Expenses, ₽
  - `currency` `string<ISO 4217>` — Currency
  - `cpc` `string` — Cost per click, ₽
  - `cpm` `string` — Cost per 1000 impressions, ₽. Returns for CPM campaigns
  - `paymentType` `string` — Payment type: - `cpm` — cost per mille - `cpc` — cost per click
  - `campaignType` `string` — The format of the campaign creative: - `video` — video - `banner` — banner - `context_banner` — contextual banner - `push` — push notifications - `brand_shelf` — brand shelf - `pvz_banner` — pickup point ads - `product_banner` — product banner
  - `attribution` `CampaignAttribution`
    - `postClick` `object` — Click metrics
      - `orders` `integer<int64>` — Number of orders
      - `atbs` `integer<int64>` — Number of item added to the cart
      - `drr` `number<double>` — Advertising cost ratio, %
    - `postView` `object` — View metrics
      - `orders` `integer<int64>` — Number of orders
      - `atbs` `integer<int64>` — Number of item added to the cart
      - `drr` `number<double>` — Advertising cost ratio, %
  - `video` `VideoStats`
    - `videoStarted` `integer<int64>` — Number of video playback starts
    - `vp25` `integer<int64>` — Number of views that reached at least 25% of the video duration
    - `vp50` `integer<int64>` — Number of views that reached at least 50% of the video duration
    - `vp75` `integer<int64>` — Number of views that reached at least 75% of the video duration
    - `vp100` `integer<int64>` — Number of views that reached the end of the video
    - `completionRate` `number<double>` — Video completion rate: the ratio of `vp100` to `videoStarted. If there were no video starts, `0` is returned
- `next` `string` — Pagination parameter. Specify the received value in the next request to get the next data batch. An empty string `""` means that all the data is received

**Structure `400`:**

- `title` `string` — Error title
- `status` `integer<int64>` — HTTP status code
- `detail` `string` — Error details
- `origin` `string` — WB internal service ID
- `requestId` `string` — Request ID
- `errors` `object[]`
  - `location` `string` — Parameter where the error occurred
  - `message` `string` — Error text
  - `value` `object` — Value of the parameter where the error occurred

**Structure `401`:**

- `title` `string` — Error title
- `detail` `string` — Error details
- `code` `string` — Internal error code
- `requestId` `string` — Unique request ID
- `origin` `string` — WB internal service ID
- `status` `number` — HTTP status code
- `statusText` `string` — Text of the HTTP status code
- `timestamp` `string` — Request date and time

**Structure `403`:**

- one of: `StatsError`, `Response4XX`

**Structure `422`:**

- `title` `string` — Error title
- `status` `integer<int64>` — HTTP status code
- `detail` `string` — Error details
- `origin` `string` — WB internal service ID
- `requestId` `string` — Request ID
- `errors` `object[]`
  - `location` `string` — Parameter where the error occurred
  - `message` `string` — Error text
  - `value` `object` — Value of the parameter where the error occurred

**Structure `429`:**

- `title` `string` — Error title
- `detail` `string` — Error details
- `code` `string` — Internal error code
- `requestId` `string` — Unique request ID
- `origin` `string` — WB internal service ID
- `status` `number` — HTTP status code
- `statusText` `string` — Text of the HTTP status code
- `timestamp` `string` — Request date and time

## Call examples

Arguments are shown as parameter names — substitute your own values. Languages whose client does not expose this operation are omitted.

::: code-group

```python [Python]
from wb_api_client.promotion import Configuration, ApiClient
from wb_api_client.promotion.api import PromotionApi

cfg = Configuration(access_token="<your WB JWT>")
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
cfg.setAccessToken("<your WB JWT>");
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
cfg.SetAccessToken("<your WB JWT>")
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
client.setAccessToken(new SecretString("<your WB JWT>"));
PromotionApi api = new PromotionApi(client);

System.out.println(api.postV1MediaCampaignsStats(mediaStatsBaseRequest, next, limit));
```

```php [PHP]
use ValeryVerkhoturov\WbApiClient\Promotion\Configuration;
use ValeryVerkhoturov\WbApiClient\Promotion\SecretString;
use ValeryVerkhoturov\WbApiClient\Promotion\Api\PromotionApi;
use GuzzleHttp\Client;

$config = (new Configuration())
    ->setAccessTokenSecret(new SecretString('<your WB JWT>'));
$api = new PromotionApi(new Client(), $config);

print_r($api->postV1MediaCampaignsStats($media_stats_base_request));
```

```bsl [OneScript]
#Использовать "wb-api-client"

Настройки = Новый Конфигурация();
Настройки.УстановитьТокен("<your WB JWT>");
Клиент = Новый PromotionApi(Настройки);

Сообщить(Клиент.PostV1MediaCampaignsStats(Тело).Тело);
```

```csharp [C#]
using ValeryVerkhoturov.WbApiClient.Promotion.Api;
using ValeryVerkhoturov.WbApiClient.Promotion.Client;

var config = new Configuration();
config.AccessTokenSecret = new SecretString("<your WB JWT>");
var api = new PromotionApi(config);

Console.WriteLine(api.PostV1MediaCampaignsStats(mediaStatsBaseRequest));
```

```rust [Rust]
use wb_api_client::promotion::apis::{configuration::Configuration, promotion_api};

#[tokio::main]
async fn main() {
    let mut cfg = Configuration::new();
    cfg.set_access_token("<your WB JWT>");

    let result = promotion_api::post_v1_media_campaigns_stats(&cfg, media_stats_base_request, next, limit).await;
    println!("{:#?}", result);
}
```

:::
