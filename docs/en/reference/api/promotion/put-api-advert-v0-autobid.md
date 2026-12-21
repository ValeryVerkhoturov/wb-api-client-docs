---
title: "Manage Autobidder"
description: "Method is available by Personal token, Service token, Base token with secret"
---

# Manage Autobidder

```http
PUT /api/advert/v0/autobid
```

**Base URL:** `https://advert-api.wildberries.ru` · **Module:** [`promotion`](/en/reference/api/promotion/) · **Section:** Campaign Management · [Specification doc ↗](https://dev.wildberries.ru/en/docs/openapi/promotion#tag/campaignManagement/operation/putV0Autobid)

Method is [available](https://dev.wildberries.ru/openapi/api-information#tag/authorization/Rules-for-using-API-access-tokens) by
**Personal** token,
**Service** token,
**Base** token **with secret**

The method enables, disables the autobidder or updates its settings for campaigns with `cpc` payment type — cost per click.

For campaigns in statuses `4`, `9` and `11`.

The autobidder automatically adjusts the bids so that the listing remains in the selected position in the search results.

[Request limit](https://dev.wildberries.ru/openapi/api-information#tag/introduction/Rate-Limits) per one seller account:

| Period | Limit     | Interval | Burst     |
| ------ | --------- | -------- | --------- |
| 1 s    | 1 request | 1 s      | 1 request |

## Request body

`application/json` — schema `V0PutAutobidRequest`, required

- `advertId` `integer<int64>` (required) — Campaign ID
- `settings` `V0PutAutobidSetting[]` (required) — Autobidder settings
  - `nmId` `integer<int64>` (required) — WB item number
  - `enabled` `boolean` (required) — Set the autobidder status: - `true` — enabled - `false` — disabled. When the autobidder is disabled, its current settings are saved and applied upon restart
  - `positionRange` `V0AutobidPositionRangeRequest`
    - `from` `integer<int32>` (required) — Range start
    - `to` `integer<int32>` (required) — Range end
  - `maxBid` `integer<int64>` — Maximum bid per click in minor units — 0.01 of the base currency of the [seller account](https://cmp.wildberries.ru/campaigns/finances). The parameter is required when "enabled": true and must be a multiple of the bid step. To get the maximum allowed bid value and its step, use the method for getting [promotion configuration values](https://dev.wildberries.ru/openapi/docs/openapi/promotion#tag/campaignManagement/operation/getV1Config): - `cpcMaxBid` — maximum bid - `cpcStep` — bid step To get the minimum allowed value, use the [minimum bids for listings](https://dev.wildberries.ru/openapi/docs/openapi/promotion#tag/creatingCampaigns/operation/postV1BidsMin) method. Pass `"type": "search"` in the request

## Responses

| Code  | Description         | Schema                   |
| ----- | ------------------- | ------------------------ |
| `200` | Success             | —                        |
| `400` | Неправильный запрос | `StandardizedBatchError` |
| `401` | Unauthorized        | `object`                 |
| `403` | Access denied       | `Response4XX`            |
| `429` | Too many requests   | `object`                 |

**Structure `400`:**

- `detail` `string` — Error details
- `origin` `string` — WB internal service ID
- `request_id` `string` — Unique request ID
- `status` `integer<int64>` — HTTP Status Code
- `title` `string` — Error title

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

- `title` `string` — Error title
- `detail` `string` — Error details
- `code` `string` — Internal error code
- `requestId` `string` — Request ID
- `origin` `string` — WB internal service ID
- `status` `number` — HTTP status code
- `statusText` `string` — Text of the HTTP status code
- `timestamp` `string` — Request date and time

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

result = api.put_v0_autobid(v0_put_autobid_request=...)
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
cfg.SetAccessToken("<your WB JWT>")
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
client.setAccessToken(new SecretString("<your WB JWT>"));
PromotionApi api = new PromotionApi(client);

System.out.println(api.putV0Autobid(v0PutAutobidRequest));
```

```php [PHP]
use ValeryVerkhoturov\WbApiClient\Promotion\Configuration;
use ValeryVerkhoturov\WbApiClient\Promotion\SecretString;
use ValeryVerkhoturov\WbApiClient\Promotion\Api\PromotionApi;
use GuzzleHttp\Client;

$config = (new Configuration())
    ->setAccessTokenSecret(new SecretString('<your WB JWT>'));
$api = new PromotionApi(new Client(), $config);

print_r($api->putV0Autobid($v0_put_autobid_request));
```

```bsl [OneScript]
#Использовать "wb-api-client"

Настройки = Новый Конфигурация();
Настройки.УстановитьТокен("<your WB JWT>");
Клиент = Новый PromotionApi(Настройки);

Сообщить(Клиент.PutV0Autobid(Тело).Тело);
```

```csharp [C#]
using ValeryVerkhoturov.WbApiClient.Promotion.Api;
using ValeryVerkhoturov.WbApiClient.Promotion.Client;

var config = new Configuration();
config.AccessTokenSecret = new SecretString("<your WB JWT>");
var api = new PromotionApi(config);

Console.WriteLine(api.PutV0Autobid(v0PutAutobidRequest));
```

```rust [Rust]
use wb_api_client::promotion::apis::{configuration::Configuration, promotion_api};

#[tokio::main]
async fn main() {
    let mut cfg = Configuration::new();
    cfg.set_access_token("<your WB JWT>");

    let result = promotion_api::put_v0_autobid(&cfg, v0_put_autobid_request).await;
    println!("{:#?}", result);
}
```

:::
