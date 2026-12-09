# Grain Calc

Scale ticket to bushels. Enter the loaded truck weight, the empty weight and the moisture; get bushels at standard moisture.

**Live:** https://jakerhock.github.io/Grain-calc/

## What it does

| Crop | lb per bushel | Standard moisture |
| --- | --- | --- |
| Corn | 56 | 15.0% |
| Soybeans | 60 | 13.0% |
| Wheat | 60 | 13.5% |

```
net weight = full − empty
bushels at scale = net ÷ lb per bushel
```

If moisture is above standard, shrink to standard:

```
bushels = bushels at scale × (100 − moisture) ÷ (100 − standard)
```

If moisture is at or under standard, nothing is added — bushels stay what came across the scale.

Water shrink only. No elevator handling or drying shrink. Everything rounds to two decimals.

## Files

Single self-contained HTML page, no build step and no dependencies. Open `index.html` or serve the folder.
