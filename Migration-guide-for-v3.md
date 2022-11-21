


The major changes included in version 3.0.0 of chargebee-go are breaking. Read on for details.

## Added support for Go modules

### What has changed
***
The library now fully supports [Modules](https://go.dev/ref/mod), Go's native dependency management system. A module has been added for v3.x.

## Numeric currency fields and "number" filters upgraded

In v3, the following changes have been introduced:
- All numeric currency fields have been upgraded from 32-bit to 64-bit.
- The [filter operators](https://apidocs.chargebee.com/docs/api?lang=go#pagination_and_filtering) of types "number" have been upgraded to support 64-bit operands.

### Reason for the change
v2.x of the SDK supported a maximum value of 214,748,3647—the maximum value for the `int32` type—for all numeric currency fields. Consequently, when using v2.x, the following code—which [creates an item price](https://apidocs.chargebee.com/docs/api/item_prices?prod_cat_ver=2&lang=go#create_an_item_price)—would cause a compilation error:

``` cs
func main() {
    chargebee.Configure("{site_api_key}","{site}");
    res,err := itemPriceAction.Create(&itemprice.CreateRequestParams {
        Id : "silver-USD-monthly",
        ItemId : "silver",
        Name : "silver USD monthly",
        PricingModel : enum.PricingModelPerUnit,
        Price : chargebee.Int32(21474836478), // Error! Value greater than max possible for `int32`.
        ExternalName : "silver USD",
        PeriodUnit : itemPriceEnum.PeriodUnitMonth,
        Period : chargebee.Int32(1),
    }).Request()
    if err != nil {
        fmt.Println(err)
    }else{
        ItemPrice := res.ItemPrice
        }
}
```

This has been a grave limitation for many users.

### What has changed

As part of v3.0.0, all numeric currency field types have been changed from `int32` to `int64`, bumping up the maximum supported numeric currency value in the API to 9,223,372,036,854,775,807.

To support this change, all the [filter operators](https://apidocs.chargebee.com/docs/api?lang=go#pagination_and_filtering) of type "number" have been changed to support operands of `int64` type.

#### Example 1: Numeric currency fields

In v2.x, the field `Price` of the struct type `CreateTierParams` is defined as an `int32` type:
```go
type CreateTierParams struct {
	StartingUnit          *int32 `json:"starting_unit,omitempty"`
	EndingUnit            *int32 `json:"ending_unit,omitempty"`
	Price                 *int32 `json:"price,omitempty"`
	StartingUnitInDecimal string `json:"starting_unit_in_decimal,omitempty"`
	EndingUnitInDecimal   string `json:"ending_unit_in_decimal,omitempty"`
	PriceInDecimal        string `json:"price_in_decimal,omitempty"`
}
```

In v3, the type for the same field has been changed to `int64`:
```go
type CreateTierParams struct {
	StartingUnit          *int32 `json:"starting_unit,omitempty"`
	EndingUnit            *int32 `json:"ending_unit,omitempty"`
	Price                 *int64 `json:"price,omitempty"`
	StartingUnitInDecimal string `json:"starting_unit_in_decimal,omitempty"`
	EndingUnitInDecimal   string `json:"ending_unit_in_decimal,omitempty"`
	PriceInDecimal        string `json:"price_in_decimal,omitempty"`
}
```

#### Example 2: "Number" filter operators

In v2.x, the operators of type "number" such as `Is`, `Lte`, `Gte`, and, `Between` are defined such that their operands have an `int32` type:

```go
type NumberFilter struct {
	Is        int32   `json:"is,omitempty"`
	IsNot     int32   `json:"is_not,omitempty"`
	Lt        int32   `json:"lt,omitempty"`
	Lte       int32   `json:"lte,omitempty"`
	Gt        int32   `json:"gt,omitempty"`
	Gte       int32   `json:"gte,omitempty"`
	Between   []int32 `json:"between,omitempty"`
	IsPresent *bool   `json:"is_present,omitempty"`
}
```

In v3, the operand types have has been changed to `int64`:

```go
type NumberFilter struct {
	Is        int64   `json:"is,omitempty"`
	IsNot     int64   `json:"is_not,omitempty"`
	Lt        int64   `json:"lt,omitempty"`
	Lte       int64   `json:"lte,omitempty"`
	Gt        int64   `json:"gt,omitempty"`
	Gte       int64   `json:"gte,omitempty"`
	Between   []int64 `json:"between,omitempty"`
	IsPresent *bool   `json:"is_present,omitempty"`
}
```

## Steps to migrate from v2.x to v3.x

### 1.  Use the Go module for v3.x

1. Change package import statements. Update package imports that previously looked as follows:
``` go
import (
"github.com/chargebee/chargebee-go"
"github.com/chargebee/chargebee-go/customer"
)
```
to the following:
``` go
import (
    "github.com/chargebee/chargebee-go/v3"
    "github.com/chargebee/chargebee-go/v3/customer"
)
```
The convention is recognized by the Go toolchain.

2. Run `go build`, `go install`, `go test`, etc.

### 2.  Update numeric currency fields

1. Identify all the places in your codebase where Chargebee's numeric currency fields are used. Numeric currency fields can be identified by checking their data type in API docs. The data type for such fields is listed as in cents in the docs. See the screenshot below. 

[[https://github.com/chargebee/chargebee-go/blob/master/images/docs.png|alt=img.png]]



2. Change the data type for all those fields from `int32` to `int64`.

### 3.  Update "number" filters parameters

1. Identify all the places in your codebase where Chargebee's List APIs are called with [filter parameters](https://apidocs.chargebee.com/docs/api?lang=go#pagination_and_filtering) of type "number".
2. For each of the applied filters, change the operand data type from `int32` to `int64`.