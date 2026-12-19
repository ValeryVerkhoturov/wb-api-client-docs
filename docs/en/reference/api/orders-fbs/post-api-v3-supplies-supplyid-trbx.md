---
title: "Add Shipping Units to the Supply"
description: "Adds the required number of shipping units to the supply."
---

# Add Shipping Units to the Supply

```http
POST /api/v3/supplies/{supplyId}/trbx
```

**Base URL:** `https://marketplace-api.wildberries.ru` · **Module:** [`orders-fbs`](/en/reference/api/orders-fbs/) · **Section:** FBS Supplies · [Specification doc ↗](https://dev.wildberries.ru/en/docs/openapi/orders-fbs#tag/fbsSupplies/operation/postV3SuppliesSupplyIdTrbx)

Adds the required number of shipping [units](https://dev.wildberries.ru/openapi/orders-fbs#tag/fbsSupplies/operation/getV3SuppliesSupplyIdTrbx) to the [supply](https://dev.wildberries.ru/openapi/orders-fbs#tag/fbsSupplies/operation/getV3SuppliesSupplyId).

You should add shipping units only to supplies dispatched to the pickup points.
You can add shipping units to an open supply only. One shipping unit can contain several orders. The number of shipping units in a supply depends on the number of orders in it: the maximum number of shipping units must be half the number of orders. For example, if a supply has 10 orders, distribute them into boxes: the system will allow creating no more than 5 shipping units. For 20 orders — no more than 10 shipping units, for 21 — no more than 11.

[Request limit](https://dev.wildberries.ru/openapi/api-information#tag/introduction/Rate-Limits) per one seller account for **FBS assembly orders, supplies, passes and auto-return settings** methods:

| Period                                                           | Limit        | Interval | Burst       |
| ---------------------------------------------------------------- | ------------ | -------- | ----------- |
| 1 min                                                            | 300 requests | 200 ms   | 20 requests |
| One request with `4XX` response codes is counted as 10 requests. |

---

In [Sandbox](https://dev.wildberries.ru/en/sandbox) — maximum of 1 request per second for all **Marketplace** methods in total.

## Request body

`application/json` — schema `object`, optional

- `amount` `integer<int64>` (required) — Shipping units amount to add to the supply

## Responses

| Code  | Description                 | Schema                                  |
| ----- | --------------------------- | --------------------------------------- |
| `201` | Created                     | `PostV3SuppliesSupplyIdTrbxResponse201` |
| `400` | Bad request                 | `Error`                                 |
| `401` | Unauthorized                | `object`                                |
| `402` | Payment required            | `object`                                |
| `403` | Access denied               | `Error`                                 |
| `404` | Not found                   | `Error`                                 |
| `409` | Error adding shipping units | `Http409SupplyDeliverError`             |
| `429` | Too many requests           | `object`                                |

**Structure `201`:**

- `trbxIds` `string[]` — List of IDs of created shipping units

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

**Structure `404`:**

- `code` `string` — Error code
- `message` `string` — Error description
- `data` `object` — Additional data for the error

**Structure `409`:**

- `code` `string` — Error code
- `message` `string` — Error description
- `data` `object` — Additional data for the error
  - `orders` `object[]` — Assembly orders those label identifiers has not passed or has not yet completed validation
    - `id` `integer<int64>` — Assembly order ID
    - `metaDetails` `object[]` — Errors info
      - `key` `string` — Label identifier
      - `value` `string` — Label identifier value
      - `decision` `string` — State: - `imei` - `pending` — Label identifier validation continues. Wait for the validation status to change - `required` — Required label identifier is not added to the assembly order - `imeiInvalidFormat` — Invalid format - `imeiAlreadySold` — The item with this IMEI has already been sold - `uin` - `required` — Required label identifier is not added to the assembly order - `pending` — Label identifier validation continues. Wait for the validation status to change - `uinInvalidFormat` — Invalid format - `uinBadStatus` — Invalid batch status - `uinBadProcess` — Invalid processing stage - `uinBadStatusAndBadProcess` — Invalid batch status. Invalid processing stage - `uinNotFound` — Not found in GIIS DMDK [https://minfin.gov.ru/ru/perfomance/jewels/dmdk]. When you receive this error, make sure that the UIN: - is specified in the uploaded Delivery Contract Specification. If the specification was uploaded more than 30 minutes ago, [delete UIN](https://dev.wildberries.ru/openapi/orders-fbs#tag/fbsLabelIdentifiers/operation/deleteV3OrdersOrderIdMeta) from the assembly order and [add it](https://dev.wildberries.ru/openapi/orders-fbs#tag/fbsLabelIdentifiers/operation/putV3OrdersOrderIdMetaUin) again - is registered in GIIS DMDK - is specified correctly and is read from the tag without errors - is in circulation - `sgtin` - `pending` — Label identifier validation continues. Wait for the validation status to change - `required` — Required label identifier is not added to the assembly order - `sgtinInvalidFormat` — Invalid format - `sgtinNoGS` — Label identifier does not contain the GS separator `\u001d` - `sgtinHasInvalidSymbols` — Label identifier contains incorrect characters or spaces - `sgtinHasNonLatinSymbols` — Label identifier contains non-special or Latin characters - `sgtinInvalidPattern` — Label identifier structure is incorrect - `sgtinNotFound` — Label identifier not found in [Chestny ZNAK](https://chestnyznak.ru/en/) - `sgtinEmitted` — Label identifier has been issued - `sgtinApplied` — Putting into circulation not completed - `sgtinWrittenOff` — Written off - `sgtinRetired` — Retired - `sgtinWithdrawn` — Withdrawn - `sgtinDisaggregation` — Disaggregation - `sgtinDisaggregated` — Disaggregated - `sgtinAppliedNotPaid` — Not paid - `gtin` - `required` — Required label identifier is not added to the assembly order - `expiration` - `required` — Required label identifier is not added to the assembly order - `customsDeclaration` - `required` — Required label identifier is not added to the assembly order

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

result = api.post_v3_supplies_supply_id_trbx(supply_id=..., post_v3_supplies_supply_id_trbx_request=...)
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

const { data } = await api.postV3SuppliesSupplyIdTrbx(supplyId, postV3SuppliesSupplyIdTrbxRequest);
console.log(data);
```

```go [Go]
import (
	"context"
	"fmt"

	wbordersfbs "github.com/ValeryVerkhoturov/wb-api-client-go/v10/orders_fbs"
)

cfg := wbordersfbs.NewConfiguration()
cfg.SetAccessToken("<your WB JWT>")
client := wbordersfbs.NewAPIClient(cfg)

result, _, err := client.OrdersFbsAPI.PostV3SuppliesSupplyIdTrbx(context.Background(), supplyId).Execute()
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

System.out.println(api.postV3SuppliesSupplyIdTrbx(supplyId, postV3SuppliesSupplyIdTrbxRequest));
```

```php [PHP]
use ValeryVerkhoturov\WbApiClient\OrdersFbs\Configuration;
use ValeryVerkhoturov\WbApiClient\OrdersFbs\SecretString;
use ValeryVerkhoturov\WbApiClient\OrdersFbs\Api\OrdersFbsApi;
use GuzzleHttp\Client;

$config = (new Configuration())
    ->setAccessTokenSecret(new SecretString('<your WB JWT>'));
$api = new OrdersFbsApi(new Client(), $config);

print_r($api->postV3SuppliesSupplyIdTrbx($supply_id));
```

```bsl [OneScript]
#Использовать "wb-api-client"

Настройки = Новый Конфигурация();
Настройки.УстановитьТокен("<your WB JWT>");
Клиент = Новый OrdersFbsApi(Настройки);

Сообщить(Клиент.PostV3SuppliesSupplyIdTrbx(supplyId, Тело).Тело);
```

```csharp [C#]
using ValeryVerkhoturov.WbApiClient.OrdersFbs.Api;
using ValeryVerkhoturov.WbApiClient.OrdersFbs.Client;

var config = new Configuration();
config.AccessTokenSecret = new SecretString("<your WB JWT>");
var api = new OrdersFbsApi(config);

Console.WriteLine(api.PostV3SuppliesSupplyIdTrbx(supplyId));
```

```rust [Rust]
use wb_api_client::orders_fbs::apis::{configuration::Configuration, orders_fbs_api};

#[tokio::main]
async fn main() {
    let mut cfg = Configuration::new();
    cfg.set_access_token("<your WB JWT>");

    let result = orders_fbs_api::post_v3_supplies_supply_id_trbx(&cfg, supply_id, post_v3_supplies_supply_id_trbx_request).await;
    println!("{:#?}", result);
}
```

:::
