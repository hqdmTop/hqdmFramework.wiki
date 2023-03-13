# Transfer of Ownership of Money

> A [`transfer_of_ownership`][1] where the [`asset`][2] is a [`money_asset`][3].

## Attributes

- `references`: A references relationship type where a `transfer_of_ownership_of_money` references exactly one [`money_asset`][3].
- `part_of`: A `part_of` relationship type where a `transfer_of_ownership_of_money` may be a `part_of` at most one [`exchange_of_goods_and_money`][4].

## EXPRESS Specification

![Diagram 36](../diagrams/diagram_36.png)

### Schema

```
ENTITY transfer_of_ownership_of_money
  SUBTYPE OF(transfer_of_ownership);
    SELF\transfer_of_ownership.references : SET [1:1] OF money_asset;
    SELF\transfer_of_ownership.part_of    : OPTIONAL SET [1:1] OF exchange_of_goods_and_money;
END_ENTITY;
```

[1]: transfer_of_ownership.md
[2]: asset.md
[3]: money_asset.md
[4]: exchange_of_goods_and_money.md
