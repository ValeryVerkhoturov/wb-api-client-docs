---
title: "Get Report"
description: "Returns a list of item returns to the seller."
---

# Get Report

```http
GET /api/analytics/v1/item-returns
```

**Base URL:** `https://seller-analytics-api.wildberries.ru` · **Module:** [`reports`](/en/reference/api/reports/) · **Section:** Returns and Item Movement Report · [Specification doc ↗](https://dev.wildberries.ru/en/docs/openapi/reports#tag/returnsAndItemMovementReport/operation/getV1ItemReturns)

Returns a list of [item returns to the seller](https://seller.wildberries.ru/return-transfer-reports).

[Request limit](https://dev.wildberries.ru/openapi/api-information#tag/introduction/Rate-Limits) per one seller account:

| Type             | Period | Limit      | Interval | Burst       |
| ---------------- | ------ | ---------- | -------- | ----------- |
| Personal         | 1 min  | 1 request  | 1 min    | 10 requests |
| Service          | 1 min  | 1 request  | 1 min    | 10 requests |
| Base with secret | 1 min  | 1 request  | 1 min    | 10 requests |
| Base             | 1 h    | 2 requests | 30 min   | 1 request   |

## Parameters

| Name       | In    | Type            | Req. | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| ---------- | ----- | --------------- | ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `dateFrom` | query | `string`        | yes  | Beginning date of the reporting period                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `dateTo`   | query | `string`        | yes  | End date of the reporting period                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| `status`   | query | `string`        | no   | Return status: - `archive` — archive - `active` — active                                                                                                                                                                                                                                                                                                                                                                                                                              |
| `limit`    | query | `integer<date>` | no   | Number of returns in the response                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `offset`   | query | `integer<date>` | no   | How many results to skip. For example, for the value 10, the response will start with the 11 element                                                                                                                                                                                                                                                                                                                                                                                  |
| `locale`   | query | `string`        | no   | Language of the `returnType`, `returnStatus`, `subjectName`, and `repaymentMethod` response fields: - `ru` — Russian - `en` — English - `zh` — Chinese - `hy` — Armenian - `ka` — Georgian - `kk` — Kazakh - `tg` — Tajik - `tr` — Turkish - `uz` — Uzbek At the same time, in the `dstOfficeAddress` field: - addresses outside the Russian Federation are returned in English for any `locale' other than `ru` - addresses in the Russian Federation are always returned in Russian |

## Responses

| Code  | Description       | Schema                   |
| ----- | ----------------- | ------------------------ |
| `200` | Success           | `ItemReturns200Response` |
| `204` | No data           | —                        |
| `400` | Bad request       | `Http4XXResponse`        |
| `401` | Unauthorized      | `object`                 |
| `402` | Payment required  | `object`                 |
| `429` | Too many requests | `object`                 |

**Structure `200`:**

- `count` `integer<int64>` — Total number of returns for the requested period
- `report` `object[]` — Report
  - `sku` `string` — SKU
  - `brand` `string` — Brand
  - `completedDt` `string` — Date and time the seller got the return
  - `dstOfficeAddress` `string` — Address of pickup point where the seller gets returns
  - `dstOfficeId` `integer<int64>` — ID of pickup point where the seller gets returns
  - `expiredDt` `string` — Expiration date and time of the storage period
  - `kiz` `string` — Labeling code [Chestny ZNAK](https://chestnyznak.ru/en)
  - `nmId` `integer<int64>` — WB item number
  - `orderDt` `string` — Date of the return order
  - `orderId` `integer<int64>` — Assembly order ID
  - `readyToReturnDt` `string` — Date and time when the return is ready for pickup
  - `returnReason` `string` — The reason for the return. The field is returned only when `"returnType":"Возврат неопознанного товара"`
  - `returnType` `string` — Return type
  - `shkId` `integer<int64>` — Item No.
  - `srid` `string` — Return order ID
  - `returnStatus` `string` — Return status
  - `stickerId` `string` — Sticker of the return order
  - `subjectName` `string` — Subcategory
  - `techSize` `string` — Size
  - `repaymentMethod` `string` — Return method. Only for cross-border returns
  - `trackingNumber` `string` — Tracking No. Only for cross-border returns

**Structure `400`:**

- `detail` `string` — Error details
- `origin` `string` — WB internal service ID
- `requestId` `string` — Unique request ID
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
from wb_api_client.reports import Configuration, ApiClient
from wb_api_client.reports.api import ReportsApi

cfg = Configuration(access_token="<your WB JWT>")
api = ReportsApi(ApiClient(cfg))

result = api.get_v1_item_returns(date_from=..., date_to=..., status=..., limit=..., offset=..., locale=...)
print(result)
```

```ts [TypeScript]
import {
  Configuration,
  ReportsApi,
} from "@valeryverkhoturov/wb-api-client/reports";

const cfg = new Configuration({});
cfg.setAccessToken("<your WB JWT>");
const api = new ReportsApi(cfg);

const { data } = await api.getV1ItemReturns(dateFrom, dateTo, status, limit, offset, locale);
console.log(data);
```

```go [Go]
import (
	"context"
	"fmt"

	wbreports "github.com/ValeryVerkhoturov/wb-api-client-go/v10/reports"
)

cfg := wbreports.NewConfiguration()
cfg.SetAccessToken("<your WB JWT>")
client := wbreports.NewAPIClient(cfg)

result, _, err := client.ReportsAPI.GetV1ItemReturns(context.Background()).DateFrom(dateFrom).DateTo(dateTo).Execute()
if err != nil {
    panic(err)
}
fmt.Printf("%+v\n", result)
```

```java [Java]
import io.github.valeryverkhoturov.wbapi.reports.ApiClient;
import io.github.valeryverkhoturov.wbapi.reports.SecretString;
import io.github.valeryverkhoturov.wbapi.reports.api.ReportsApi;

ApiClient client = new ApiClient();
client.setAccessToken(new SecretString("<your WB JWT>"));
ReportsApi api = new ReportsApi(client);

System.out.println(api.getV1ItemReturns(dateFrom, dateTo, status, limit, offset, locale));
```

```php [PHP]
use ValeryVerkhoturov\WbApiClient\Reports\Configuration;
use ValeryVerkhoturov\WbApiClient\Reports\SecretString;
use ValeryVerkhoturov\WbApiClient\Reports\Api\ReportsApi;
use GuzzleHttp\Client;

$config = (new Configuration())
    ->setAccessTokenSecret(new SecretString('<your WB JWT>'));
$api = new ReportsApi(new Client(), $config);

print_r($api->getV1ItemReturns($date_from, $date_to));
```

```bsl [OneScript]
#Использовать "wb-api-client"

Настройки = Новый Конфигурация();
Настройки.УстановитьТокен("<your WB JWT>");
Клиент = Новый ReportsApi(Настройки);

Сообщить(Клиент.GetV1ItemReturns(dateFrom, dateTo).Тело);
```

```csharp [C#]
using ValeryVerkhoturov.WbApiClient.Reports.Api;
using ValeryVerkhoturov.WbApiClient.Reports.Client;

var config = new Configuration();
config.AccessTokenSecret = new SecretString("<your WB JWT>");
var api = new ReportsApi(config);

Console.WriteLine(api.GetV1ItemReturns(dateFrom, dateTo));
```

```rust [Rust]
use wb_api_client::reports::apis::{configuration::Configuration, reports_api};

#[tokio::main]
async fn main() {
    let mut cfg = Configuration::new();
    cfg.set_access_token("<your WB JWT>");

    let result = reports_api::get_v1_item_returns(&cfg, date_from, date_to, status, limit, offset, locale).await;
    println!("{:#?}", result);
}
```

:::
