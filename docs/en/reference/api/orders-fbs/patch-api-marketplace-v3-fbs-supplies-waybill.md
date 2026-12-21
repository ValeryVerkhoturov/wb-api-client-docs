---
title: "Set Supply Waybill ID"
description: "This method sets the ID of the electronic waybill. To use this method, ensure that the supply's dispatch method is set to \"shippingType\": \"transportCompany\" by…"
---

# Set Supply Waybill ID

```http
PATCH /api/marketplace/v3/fbs/supplies/waybill
```

**Base URL:** `https://marketplace-api.wildberries.ru` · **Module:** [`orders-fbs`](/en/reference/api/orders-fbs/) · **Section:** FBS Supplies · [Specification doc ↗](https://dev.wildberries.ru/en/docs/openapi/orders-fbs#tag/fbsSupplies/operation/patchV3FbsSuppliesWaybill)

This method sets the ID of the electronic waybill. To use this method, ensure that the supply's dispatch method is set to `"shippingType": "transportCompany"` by updating the [supply dispatch method](https://dev.wildberries.ru/openapi/orders-fbs#tag/fbsSupplies/operation/patchV3FbsSuppliesShippingMethod).
The waybill ID must be specified before [transferring supply to delivery](https://dev.wildberries.ru/openapi/orders-fbs#tag/fbsSupplies/operation/patchV3SuppliesSupplyIdDeliver).

You can change the waybill:

- if there is an error during processing or signing
- before signing, the `processing` [status](https://dev.wildberries.ru/openapi/orders-fbs#tag/fbsSupplies/operation/postV3FbsSuppliesWaybillStatus)
- before the supply or its shipping units are scanned at the dispatch point. Once the supply is scanned, the method will start returning a `409` error in the supply objects of the `200` response

Check [the waybill processing status](https://dev.wildberries.ru/openapi/orders-fbs#tag/fbsSupplies/operation/postV3FbsSuppliesWaybillStatus) after setup

You can specify a maximum of 100 supplies in the request. The processing result is returned separately for each supply.

Available only for sellers from the Russian Federation.

[Request limit](https://dev.wildberries.ru/openapi/api-information#tag/introduction/Rate-Limits) per one seller account for **FBS assembly orders, supplies, passes and auto-return settings** methods:

| Period                                                          | Limit        | Interval | Burst       |
| --------------------------------------------------------------- | ------------ | -------- | ----------- |
| 1 min                                                           | 300 requests | 200 ms   | 20 requests |
| One request with `4XX` response codes is counted as 10 requests |

## Request body

`application/json` — schema `object`, required

- `data` `UpdateSupplyWaybill[]` (required)
  - `supplyId` `string` (required) — Supply ID
  - `waybillUuid` `string<uuid>` (required) — Electronic waybill ID

## Responses

| Code  | Description       | Schema                          |
| ----- | ----------------- | ------------------------------- |
| `200` | Success           | `UpdateSuppliesWaybillResponse` |
| `400` | Bad request       | `Error`                         |
| `401` | Unauthorized      | `object`                        |
| `402` | Payment required  | `object`                        |
| `403` | Access denied     | `Error`                         |
| `429` | Too many requests | `object`                        |

**Structure `200`:**

- `results` `UpdatedSuppliesWaybill[]`
  - `error` `object` — Error processing the request for the supply. Possible errors: - `400 IncorrectRequestBody`: - incorrect supply ID - destination warehouse is not located in the Russian Federation - `404 NotFound` — supply not found - `404 LogisticsWaybillNotFound` — waybill not found - `409 SupplyAlreadyScanned` — the supply or its shipping units have already been scanned at the dispatch point - `409 SupplyShippingRequired` — the supply dispatch point is not specified - `409 UnsuitableShippingType` — the dispatch method is not specified or the dispatch method is not `transportCompany` - `409 WaybillUUIDIsProcessing` — the electronic waybill is currently being processed - `409 WaybillUUIDNotSpecified` — supply waybill is not specified - `409 WaybillUUIDAlreadyUsedInSupply` — this waybill is already used in the supply - `409 WaybillUUIDAlreadyUsed` — this waybill is used by another seller - `409 LogisticsConsignorTitleNotFound` — the waybill Title 1 not found - `409 LogisticsCargoNotFound` — shipping unit information was not found in the waybill Title 1 - `409 LogisticsMixedPackageTareTypes` — multiple cargo location types are specified in the waybill Title 1
    - `code` `integer<int64>` — Error code
    - `detail` `string` — Additional error data
  - `success` `boolean` — Whether the request was processed successfully for this supply. Can only be `true`
  - `supplyId` `string` — Supply ID

**Structure `400`:**

- `code` `string` — Error code
- `message` `string` — Error description
- `data` `object` — Additional data for the error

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

- `code` `string` — Error code
- `message` `string` — Error description
- `data` `object` — Additional data for the error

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
from wb_api_client.orders_fbs import Configuration, ApiClient
from wb_api_client.orders_fbs.api import OrdersFbsApi

cfg = Configuration(access_token="<your WB JWT>")
api = OrdersFbsApi(ApiClient(cfg))

result = api.patch_v3_fbs_supplies_waybill(patch_v3_fbs_supplies_waybill_request=...)
print(result)
```

```ts [TypeScript]
import {
  Configuration,
  OrdersFbsApi,
} from "@valeryverkhoturov/wb-api-client/orders-fbs";

const cfg = new Configuration({});
cfg.setAccessToken("<your WB JWT>");
const api = new OrdersFbsApi(cfg);

const { data } = await api.patchV3FbsSuppliesWaybill(patchV3FbsSuppliesWaybillRequest);
console.log(data);
```

```go [Go]
import (
	"context"
	"fmt"

	wbordersfbs "github.com/ValeryVerkhoturov/wb-api-client-go/v11/orders_fbs"
)

cfg := wbordersfbs.NewConfiguration()
cfg.SetAccessToken("<your WB JWT>")
client := wbordersfbs.NewAPIClient(cfg)

result, _, err := client.OrdersFbsAPI.PatchV3FbsSuppliesWaybill(context.Background()).PatchV3FbsSuppliesWaybillRequest(patchV3FbsSuppliesWaybillRequest).Execute()
if err != nil {
    panic(err)
}
fmt.Printf("%+v\n", result)
```

```java [Java]
import io.github.valeryverkhoturov.wbapi.orders_fbs.ApiClient;
import io.github.valeryverkhoturov.wbapi.orders_fbs.SecretString;
import io.github.valeryverkhoturov.wbapi.orders_fbs.api.OrdersFbsApi;

ApiClient client = new ApiClient();
client.setAccessToken(new SecretString("<your WB JWT>"));
OrdersFbsApi api = new OrdersFbsApi(client);

System.out.println(api.patchV3FbsSuppliesWaybill(patchV3FbsSuppliesWaybillRequest));
```

```php [PHP]
use ValeryVerkhoturov\WbApiClient\OrdersFbs\Configuration;
use ValeryVerkhoturov\WbApiClient\OrdersFbs\SecretString;
use ValeryVerkhoturov\WbApiClient\OrdersFbs\Api\OrdersFbsApi;
use GuzzleHttp\Client;

$config = (new Configuration())
    ->setAccessTokenSecret(new SecretString('<your WB JWT>'));
$api = new OrdersFbsApi(new Client(), $config);

print_r($api->patchV3FbsSuppliesWaybill($patch_v3_fbs_supplies_waybill_request));
```

```bsl [OneScript]
#Использовать "wb-api-client"

Настройки = Новый Конфигурация();
Настройки.УстановитьТокен("<your WB JWT>");
Клиент = Новый OrdersFbsApi(Настройки);

Сообщить(Клиент.PatchV3FbsSuppliesWaybill(Тело).Тело);
```

```csharp [C#]
using ValeryVerkhoturov.WbApiClient.OrdersFbs.Api;
using ValeryVerkhoturov.WbApiClient.OrdersFbs.Client;

var config = new Configuration();
config.AccessTokenSecret = new SecretString("<your WB JWT>");
var api = new OrdersFbsApi(config);

Console.WriteLine(api.PatchV3FbsSuppliesWaybill(patchV3FbsSuppliesWaybillRequest));
```

```rust [Rust]
use wb_api_client::orders_fbs::apis::{configuration::Configuration, orders_fbs_api};

#[tokio::main]
async fn main() {
    let mut cfg = Configuration::new();
    cfg.set_access_token("<your WB JWT>");

    let result = orders_fbs_api::patch_v3_fbs_supplies_waybill(&cfg, patch_v3_fbs_supplies_waybill_request).await;
    println!("{:#?}", result);
}
```

:::
