# module-money

The `money` shortcode writes an amount in its currency and, when that is not
the site's target currency, the amount converted to it:

```go-html-template
Yes, that is {{< money 1000000 EUR >}}!
I wish I had {{< money amount=1000000 currency=EUR replace=true >}}!
```

`replace=true` shows only the converted amount.

## Configuration

```yaml
params:
  money:
    target: USD # the currency to convert to, USD if not set
    rates: # units of each currency per US dollar
      EUR: 0.85
      USD: 1
```

With `rates`, the conversion uses them and needs no network. List every
currency you convert from or to, `USD: 1` included.

Without `rates`, the site fetches the latest rates from
[Open Exchange Rates](https://openexchangerates.org) with the app ID in the
`OPENEXCHANGERATES_APP_ID` environment variable, which the site must let
`getenv` read:

```yaml
security:
  funcs:
    getenv:
      - ^OPENEXCHANGERATES_APP_ID$
```
