You can create users really easily:

`var user = new $$$(system[,balance,allowDebt]);`

The system argument is a JSON object with keys representing denominations and values representing the values of those denominations. For example, the US currency system (which MoneyJS defaults to) is represented by the following JSON data:

```
{
  penny: 0.01,
  nickel: 0.05,
  dime: 0.10,
  quarter: 0.25,
  dollar_coin: 1.00,
  one_dollar_bill: 1.00,
  two_dollar_bill: 2.00,
  five_dollar_bill: 5.00,
  ten_dollar_bill: 10.00,
  twenty_dollar_bill: 20.00,
  fifty_dollar_bill: 50.00,
  hundred_dollar_bill: 100.00
}
```
You can also specify `"USD"` as the currency system, and it will use the US dollar as the currency system.

<coming soon: optional arguments>