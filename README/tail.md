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
