---
title: "Pin Feedbacks"
description: "The method allows to pin the feedbacks to a group of merged listings or to a listing. To get feedback ID, use the List of pinned and unpinned feedbacks method."
---

# Pin Feedbacks

```http
POST /api/feedbacks/v1/pins
```

**Base URL:** `https://feedbacks-api.wildberries.ru` · **Module:** [`communications`](/en/reference/api/communications/) · **Section:** Pinned Feedbacks · [Specification doc ↗](https://dev.wildberries.ru/en/docs/openapi/customer-communication#tag/pinnedFeedbacks/operation/postV1Pins)

The method allows to pin the feedbacks to a group of [merged](https://dev.wildberries.ru/en/knowledge-base/articles/019d49a4-1320-71bb-9dac-8ba07e7177ce/working-with-items#merging-and-unmerging-listings) listings or to a listing.
To get feedback ID, use the [List of pinned and unpinned feedbacks](https://dev.wildberries.ru/openapi/customer-communication#tag/pinnedFeedbacks/operation/getV1Pins) method.

The method is available for [Jam subscription](https://seller.wildberries.ru/monetization/jam) or \*\*Pin a feedback\*\* option in the [Plan Builder](https://seller.wildberries.ru/tariff-constructor).

[Request limit](https://dev.wildberries.ru/openapi/api-information#tag/introduction/Rate-Limits) per one seller account for all methods in the **Feedbacks and Questions** category:

| Type             | Period | Limit      | Interval | Burst      |
| ---------------- | ------ | ---------- | -------- | ---------- |
| Personal         | 1 s    | 3 requests | 333 ms   | 6 requests |
| Service          | 1 s    | 3 requests | 333 ms   | 6 requests |
| Base with secret | 1 s    | 3 requests | 333 ms   | 6 requests |
| Base             | 1 h    | 5 requests | 12 min   | 1 request  |

## Request body

`application/json` — schema `openapi.PinReviewItem[]`, required

- `pinMethod` `string` = `tariff` | `subscription` (required) — Pinning methods: - `subscription` — Jam subscription - `tariff` — rate option
- `pinOn` `string` = `nm` | `imt` (required) — Feedback pinning placement: - `nm` — listing - `imt` — group of [merged](https://dev.wildberries.ru/en/knowledge-base/articles/019d49a4-1320-71bb-9dac-8ba07e7177ce/working-with-items#merging-and-unmerging-listings) listings
- `feedbackId` `string` (required) — Feedback ID

## Responses

| Code  | Description       | Schema                  |
| ----- | ----------------- | ----------------------- |
| `200` | Success           | `PostV1PinsResponse200` |
| `400` | Bad request       | `respond.ResultErr`     |
| `401` | Unauthorized      | `object`                |
| `402` | Payment required  | `object`                |
| `403` | Access denied     | `respond.ResultErr`     |
| `429` | Too many requests | `object`                |

**Structure `200`:**

- `data` `object[]`
  - `feedbackId` `string` — Feedback ID
  - `pinId` `integer<int64>` — Pinning operation ID. If the field is missing, the feedback is not pinned
  - `pinMethod` `string` = `tariff` | `subscription` — Pinning methods: - `subscription` — Jam subscription - `tariff` — rate option
  - `pinOn` `string` = `nm` | `imt` — Feedback pinning placement: - `nm` — listing - `imt` — group of [merged](https://dev.wildberries.ru/en/knowledge-base/articles/019d49a4-1320-71bb-9dac-8ba07e7177ce/working-with-items#merging-and-unmerging-listings) listings
  - `isErrors` `boolean` — Are there any errors
  - `errors` `openapi.ResultErr[]` — Error detail
    - `origin` `string` — WB internal service ID
    - `detail` `string` — Error detail
    - `requestId` `string` — Request ID
    - `status` `string` = `feedbackNotFound` | `itemNotFound` | `feedbackMismatch` | `itemNoImages` | `feedbackExcluded` | `imtNotDisplayed` | `globalLimitReached` | `unitLimitReached` | `tariffRestriction` | `subscriptionRestriction` | `alreadyPinned` | `bodyNotValid` — Status
    - `title` `string` — Error title

**Structure `400`:**

- `detail` `string` — Error detail
- `origin` `string` — WB internal service ID
- `requestId` `string` — Request ID
- `status` `integer<int64>` — HTTP status code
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

**Structure `402`:**

- `title` `string` — Error title
- `detail` `string` — Error details. The error is only returned to services from the [Solutions for business Catalog](https://dev.wildberries.ru/business-solutions)

**Structure `403`:**

- `detail` `string` — Error detail
- `origin` `string` — WB internal service ID
- `requestId` `string` — Request ID
- `status` `integer<int64>` — HTTP status code
- `title` `string` — Error title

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
from wb_api_client.communications import Configuration, ApiClient
from wb_api_client.communications.api import CommunicationsApi

cfg = Configuration(access_token="<your WB JWT>")
api = CommunicationsApi(ApiClient(cfg))

result = api.post_v1_pins(openapi_pin_review_item=...)
print(result)
```

```ts [TypeScript]
import {
  Configuration,
  CommunicationsApi,
} from "@valeryverkhoturov/wb-api-client/communications";

const cfg = new Configuration({});
cfg.setAccessToken("<your WB JWT>");
const api = new CommunicationsApi(cfg);

const { data } = await api.postV1Pins(openapiPinReviewItem);
console.log(data);
```

```go [Go]
import (
	"context"
	"fmt"

	wbcommunications "github.com/ValeryVerkhoturov/wb-api-client-go/v11/communications"
)

cfg := wbcommunications.NewConfiguration()
cfg.SetAccessToken("<your WB JWT>")
client := wbcommunications.NewAPIClient(cfg)

result, _, err := client.CommunicationsAPI.PostV1Pins(context.Background()).OpenapiPinReviewItem(openapiPinReviewItem).Execute()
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
client.setAccessToken(new SecretString("<your WB JWT>"));
CommunicationsApi api = new CommunicationsApi(client);

System.out.println(api.postV1Pins(openapiPinReviewItem));
```

```php [PHP]
use ValeryVerkhoturov\WbApiClient\Communications\Configuration;
use ValeryVerkhoturov\WbApiClient\Communications\SecretString;
use ValeryVerkhoturov\WbApiClient\Communications\Api\CommunicationsApi;
use GuzzleHttp\Client;

$config = (new Configuration())
    ->setAccessTokenSecret(new SecretString('<your WB JWT>'));
$api = new CommunicationsApi(new Client(), $config);

print_r($api->postV1Pins($openapi_pin_review_item));
```

```bsl [OneScript]
#Использовать "wb-api-client"

Настройки = Новый Конфигурация();
Настройки.УстановитьТокен("<your WB JWT>");
Клиент = Новый CommunicationsApi(Настройки);

Сообщить(Клиент.PostV1Pins(Тело).Тело);
```

```csharp [C#]
using ValeryVerkhoturov.WbApiClient.Communications.Api;
using ValeryVerkhoturov.WbApiClient.Communications.Client;

var config = new Configuration();
config.AccessTokenSecret = new SecretString("<your WB JWT>");
var api = new CommunicationsApi(config);

Console.WriteLine(api.PostV1Pins(openapiPinReviewItem));
```

```rust [Rust]
use wb_api_client::communications::apis::{configuration::Configuration, communications_api};

#[tokio::main]
async fn main() {
    let mut cfg = Configuration::new();
    cfg.set_access_token("<your WB JWT>");

    let result = communications_api::post_v1_pins(&cfg, openapi_period_pin_review_item).await;
    println!("{:#?}", result);
}
```

:::
