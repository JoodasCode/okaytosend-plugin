# Try it on a bad email

`winter-sale.html` is a marketing email from Northwind Rail, a train company we made up. Its marketing team was in a hurry. `fares.md` is what the fare terms actually say.

```bash
npx okaytosend check examples/winter-sale.html \
  --subject "Winter Fare Sale: kids go free" \
  --from-name "Northwind Rail" --source examples/fares.md
```

Your first 3 checks need no key and nothing is kept. You should get a HOLD with five problems:

1. The sale ends "Sunday 14 December 2026". That date is a Monday.
2. `{{first_name}}` never got filled in. Everyone would be greeted as `{{first_name}}`.
3. The "Book now" link goes nowhere.
4. The subject says kids go free.
5. So does the body, "weekends included". The fare terms say children pay half at weekends.

Number 5 is the one that costs money. Thousands of families book a weekend trip, then the ticket office charges them for the kids.

Swap in your own email and your own pricing page or terms, and that's the whole product.
