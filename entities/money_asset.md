# Money Asset

> An [`asset`][1] that is a [`state_of_amount_of_money`][2].

## EXPRESS Specification

![Diagram 36](../diagrams/diagram_36.png)

### Schema

```
ENTITY money_asset
  SUBTYPE OF(asset, state_of_amount_of_money);
END_ENTITY;
```

[1]: asset.md
[2]: state_of_amount_of_money.md
