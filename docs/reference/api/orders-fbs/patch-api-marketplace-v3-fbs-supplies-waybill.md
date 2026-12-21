---
title: "Установить ID ЭТрН поставок"
description: "Метод устанавливает ID ЭТрН — электронной транспортной накладной. Чтобы использовать метод, укажите место отгрузки поставки со способом доставки…"
---

# Установить ID ЭТрН поставок

```http
PATCH /api/marketplace/v3/fbs/supplies/waybill
```

**База:** `https://marketplace-api.wildberries.ru` · **Модуль:** [`orders-fbs`](/reference/api/orders-fbs/) · **Раздел:** Поставки FBS · [Документация спецификации ↗](https://dev.wildberries.ru/en/docs/openapi/orders-fbs#tag/fbsSupplies/operation/patchV3FbsSuppliesWaybill)

Метод устанавливает ID ЭТрН — электронной транспортной накладной. Чтобы использовать метод, укажите [место отгрузки поставки](https://dev.wildberries.ru/openapi/orders-fbs#tag/fbsSupplies/operation/patchV3FbsSuppliesShippingMethod) со способом доставки `"shippingType":"transportCompany"`.

ID ЭТрН нужно указать до [передачи поставки в доставку](https://dev.wildberries.ru/openapi/orders-fbs#tag/fbsSupplies/operation/patchV3SuppliesSupplyIdDeliver).

Вы можете изменить ЭТрН:

- при ошибке обработки или подписания
- до подписания, [статус](https://dev.wildberries.ru/openapi/orders-fbs#tag/fbsSupplies/operation/postV3FbsSuppliesWaybillStatus) `processing`
- до сканирования поставки или её грузомест в пункте отгрузки. Когда поставка будет отсканирована, метод начнёт возвращать ошибку `409` в объектах поставок ответа `200`

Проверяйте [статус обработки ЭТрН](https://dev.wildberries.ru/openapi/orders-fbs#tag/fbsSupplies/operation/postV3FbsSuppliesWaybillStatus) после установки

В запросе можно указать максимум 100 поставок. Результат обработки возвращается для каждой поставки отдельно.

Доступно только для продавцов из РФ.

[Лимит запросов](https://dev.wildberries.ru/openapi/api-information#tag/introduction/Limity-zaprosov) на один профиль продавца для методов **сборочных заданий, поставок, пропусков и настроек автовозврата FBS**:

| Период                                                         | Лимит        | Интервал | Всплеск     |
| -------------------------------------------------------------- | ------------ | -------- | ----------- |
| 1 мин                                                          | 300 запросов | 200 мс   | 20 запросов |
| Один запрос с кодами ответов `4XX` учитывается как 10 запросов |

## Тело запроса

`application/json` — схема `object`, обязательно

- `data` `UpdateSupplyWaybill[]` (обязательно)
  - `supplyId` `string` (обязательно) — ID поставки
  - `waybillUuid` `string<uuid>` (обязательно) — ID ЭТрН

## Ответы

| Код   | Описание               | Схема                           |
| ----- | ---------------------- | ------------------------------- |
| `200` | Успешно                | `UpdateSuppliesWaybillResponse` |
| `400` | Неправильный запрос    | `Error`                         |
| `401` | Не авторизован         | `object`                        |
| `402` | Требуется платёж       | `object`                        |
| `403` | Доступ запрещён        | `Error`                         |
| `429` | Слишком много запросов | `object`                        |

**Структура `200`:**

- `results` `UpdatedSuppliesWaybill[]`
  - `error` `object` — Ошибка обработки запроса для поставки. Возможные варианты ошибок: - `400 IncorrectRequestBody`: - некорректный ID поставки - склад назначения находится не в РФ - `404 NotFound` — поставка не найдена - `404 LogisticsWaybillNotFound` — ЭТрН не найдена - `409 SupplyAlreadyScanned` — поставка или её грузоместа уже отсканированы в пункте отгрузки - `409 SupplyShippingRequired` — не указан пункт отгрузки поставки - `409 UnsuitableShippingType` — не указан способ доставки либо способ доставки не `transportCompany` - `409 WaybillUUIDIsProcessing` — ЭТрН находится в обработке - `409 WaybillUUIDNotSpecified` — не указана ЭТрН поставки - `409 WaybillUUIDAlreadyUsedInSupply` — эта ЭТрН уже используется в поставке - `409 WaybillUUIDAlreadyUsed` — эта ЭТрН используется другим продавцом - `409 LogisticsConsignorTitleNotFound` — не найден титул 1 ЭТрН - `409 LogisticsCargoNotFound` — не найдена информация о грузоместах в титуле 1 ЭТрН - `409 LogisticsMixedPackageTareTypes` — в титуле 1 ЭТрН указано несколько типов грузомест
    - `code` `integer<int64>` — Код ошибки
    - `detail` `string` — Дополнительная информация об ошибке
  - `success` `boolean` — Успешна ли обработка запроса для данной поставки. Может быть только `true`
  - `supplyId` `string` — ID поставки

**Структура `400`:**

- `code` `string` — Код ошибки
- `message` `string` — Описание ошибки
- `data` `object` — Дополнительные данные ошибки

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

- `code` `string` — Код ошибки
- `message` `string` — Описание ошибки
- `data` `object` — Дополнительные данные ошибки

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
from wb_api_client.orders_fbs import Configuration, ApiClient
from wb_api_client.orders_fbs.api import OrdersFbsApi

cfg = Configuration(access_token="<ваш JWT WB>")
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
cfg.setAccessToken("<ваш JWT WB>");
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
cfg.SetAccessToken("<ваш JWT WB>")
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
client.setAccessToken(new SecretString("<ваш JWT WB>"));
OrdersFbsApi api = new OrdersFbsApi(client);

System.out.println(api.patchV3FbsSuppliesWaybill(patchV3FbsSuppliesWaybillRequest));
```

```php [PHP]
use ValeryVerkhoturov\WbApiClient\OrdersFbs\Configuration;
use ValeryVerkhoturov\WbApiClient\OrdersFbs\SecretString;
use ValeryVerkhoturov\WbApiClient\OrdersFbs\Api\OrdersFbsApi;
use GuzzleHttp\Client;

$config = (new Configuration())
    ->setAccessTokenSecret(new SecretString('<ваш JWT WB>'));
$api = new OrdersFbsApi(new Client(), $config);

print_r($api->patchV3FbsSuppliesWaybill($patch_v3_fbs_supplies_waybill_request));
```

```bsl [OneScript]
#Использовать "wb-api-client"

Настройки = Новый Конфигурация();
Настройки.УстановитьТокен("<ваш JWT WB>");
Клиент = Новый OrdersFbsApi(Настройки);

Сообщить(Клиент.PatchV3FbsSuppliesWaybill(Тело).Тело);
```

```csharp [C#]
using ValeryVerkhoturov.WbApiClient.OrdersFbs.Api;
using ValeryVerkhoturov.WbApiClient.OrdersFbs.Client;

var config = new Configuration();
config.AccessTokenSecret = new SecretString("<ваш JWT WB>");
var api = new OrdersFbsApi(config);

Console.WriteLine(api.PatchV3FbsSuppliesWaybill(patchV3FbsSuppliesWaybillRequest));
```

```rust [Rust]
use wb_api_client::orders_fbs::apis::{configuration::Configuration, orders_fbs_api};

#[tokio::main]
async fn main() {
    let mut cfg = Configuration::new();
    cfg.set_access_token("<ваш JWT WB>");

    let result = orders_fbs_api::patch_v3_fbs_supplies_waybill(&cfg, patch_v3_fbs_supplies_waybill_request).await;
    println!("{:#?}", result);
}
```

:::
