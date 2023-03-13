# Offer for Goods

> An [`offer`][1] of an [`exchange_of_goods_and_money`][2].

## Attributes

- `references`: A `references` relationship type to exactly one [`exchange_of_goods_and_money`][2] offered.
- `part_of`: A `part_of` relationship type where an `offer_for_goods` may be `part_of` no more than one [`offer_and_acceptance_for_goods`][3].

## EXPRESS Specification

![Diagram 42](../diagrams/diagram_42.png)

### Schema

```
ENTITY offer_for_goods
  SUBTYPE OF(offer);
    SELF\activity.references : SET [1:1] OF exchange_of_goods_and_money;
    SELF\offer.part_of       : OPTIONAL SET [1:1] OF offer_and_acceptance_for_goods;
END_ENTITY;
```

[1]: offer.md
[2]: exchange_of_goods_and_money.md
[3]: offer_and_acceptance_for_goods.md
