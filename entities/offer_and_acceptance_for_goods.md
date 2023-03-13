# Offer and Acceptance for Goods

> A [`reaching_agreement`][1] that `consists_of` exactly one [`offer`][2] of a [`transfer_of_ownership_of_money`][3] for exactly one [`transfer_of_ownership`][4] that is accepted.

## Attributes

- `part_of`: A `part_of` relationship type where an `offer_and_acceptance_for_goods` is a `part_of` exactly one [`sale_of_goods`][5].
- `consists_of_`: A `consists_of_` relationship type where an `offer_and_acceptance_for_goods` `consists_of` exactly one [`offer_for_goods`][6].
- `consists_of`: A `consists_of` relationship type where an `offer_and_acceptance_for_goods` consists of exactly one [`acceptance_of_offer_for_goods`][7].

## EXPRESS Specification

![Diagram 42](../diagrams/diagram_42.png)

### Schema

```
ENTITY offer_and_acceptance_for_goods
  SUBTYPE OF(agree_contract);
    SELF\agree_contract.part_of      : SET [1:1] OF sale_of_goods;
  INVERSE
    SELF\agree_contract.consists_of_ : SET [1:1] OF offer_for_goods FOR part_of;
    SELF\agree_contract.consists_of  : SET [1:1] OF acceptance_of_offer_for_goods FOR part_of;
END_ENTITY;
```

[1]: reaching_agreement.md
[2]: offer.md
[3]: transfer_of_ownership_of_money.md
[4]: transfer_of_ownership.md
[5]: sale_of_goods.md
[6]: offer_for_goods.md
[7]: acceptance_of_offer_for_goods.md
