# Sale of Goods

> An [`agreement_process`][1] that consists of an [`offer_and_acceptance_for_goods`][2] and an [`exchange_of_goods_and_money`][3].

## Attributes

- `consists_of_`: A `consists_of` relationship type where a `sale_of_goods` `consists_of` exactly one [`exchange_of_goods_and_money`][3].
- `consists_of`: A `consists_of` relationship type where a `sale_of_goods` `consists_of` exactly one [`offer_and_acceptance_for_goods`][2].

## EXPRESS Specification

![Diagram 42](../diagrams/diagram_42.png)

### Schema

```
ENTITY sale_of_goods
  SUBTYPE OF(contract_process);
  INVERSE
    SELF\contract_process.consists_of_ : SET [1:1] OF exchange_of_goods_and_money FOR part_of;
    SELF\contract_process.consists_of  : SET [1:1] OF offer_and_acceptance_for_goods FOR part_of;
END_ENTITY;
```

[1]: agreement_process.md
[2]: offer_and_acceptance_for_goods.md
[3]: exchange_of_goods_and_money.md
