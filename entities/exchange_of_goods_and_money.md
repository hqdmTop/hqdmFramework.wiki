# Exchange of Goods and Money

> An [`agreement_execution`][1] that consists of a [`transfer_of_ownership`][2] of goods and a [`transfer_of_ownership_of_money`][3].

## Attributes

- `part_of`: A `part_of` relationship type where an `exchange_of_goods_and_money` is a part_of exactly one [`sale_of_goods`][4].
- `consists_of_`: A `consists_of` relationship type where an `exchange_of_goods_and_money` consists of exactly one [`transfer_of_ownership_of_money`][3].
  - Note: This entity type has another `consists_of` relationship. EXPRESS requires relationship names to be unique, so I have renamed this one.
- `consists_of`: A consists_of relationship type where an `exchange_of_goods_and_money` consists of exactly one [`transfer_of_ownership`][2] as a part.

## EXPRESS Specification

![Diagram 42](../diagrams/diagram_42.png)

### Schema

```
ENTITY exchange_of_goods_and_money
  SUBTYPE OF(contract_execution);
    SELF\contract_execution.part_of : SET [1:1] OF sale_of_goods;
  INVERSE
    consists_of_                    : SET [1:1] OF transfer_of_ownership_of_money FOR part_of;
    SELF\activity.consists_of       : SET [1:1] OF transfer_of_ownership FOR part_of;
END_ENTITY;
```

[1]: agreement_execution.md
[2]: transfer_of_ownership.md
[3]: transfer_of_ownership_of_money.md
[4]: sale_of_goods.md
