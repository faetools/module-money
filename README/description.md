---
tagline: Prices in two currencies
---
A Hugo module for sites that name prices to readers elsewhere. Its `money` shortcode writes an amount in its currency and, when that is not the site's target currency, the amount converted to it:

```go-html-template
Yes, that is {{< money 1000000 EUR >}}!
I wish I had {{< money amount=1000000 currency=EUR replace=true >}}!
```

`replace=true` shows only the converted amount.
