# Transfer of Ownership

> A [`socially_constructed_activity`][1] that ends one [`ownership`][2] and begins another for assets that are a `temporal_part_of` the same [`physical_object`][3].

## Attributes

- `causes_beginning`: A `causes` relationship type where a `transfer_of_ownership` `causes` exactly one [`beginning_of_ownership`][4].
- `causes_ending`: A `causes` relationship type where a `transfer_of_ownership` `causes` exactly one [`ending_of_ownership`][5].
- `references`: A `references` relationship type where a `transfer_of_ownership` `references` exactly one [`asset`][6].
- `part_of`: A `part_of` relationship type where a `transfer_of_ownership` may be `part_of` not more than one [`exchange_of_goods_and_money`][7].
- `consists_of_participant_`: A `consists_of_participant` relationship type where a `transfer_of_ownership` `consists_of_participant` exactly one [`transferee`][8].
- `consists_of_participant`: A `consists_of_participant` relationship type where a `transfer_of_ownership` `consists_of_participant` exactly one [`transferor`][9].

## EXPRESS Specification

![Diagram 36](../diagrams/diagram_36.png)

### Schema

```
ENTITY transfer_of_ownership
  SUBTYPE OF(socially_constructed_activity);
    causes_beginning                           : SET [1:1] OF beginning_of_ownership;
    causes_ending                              : SET [1:1] OF ending_of_ownership;
    SELF\activity.references                   : SET [1:1] OF asset;
    SELF\socially_constructed_activity.part_of : OPTIONAL SET [1:1] OF exchange_of_goods_and_money;
  INVERSE
    consists_of_participant_                   : SET [1:1] OF transferee FOR participant_in;
    SELF\activity.consists_of_participant      : SET [1:1] OF transferor FOR participant_in;
END_ENTITY;
```

[1]: socially_constructed_activity.md
[2]: ownership.md
[3]: physical_object.md
[4]: beginning_of_ownership.md
[5]: ending_of_ownership.md
[6]: asset.md
[7]: exchange_of_goods_and_money.md
[8]: transferee.md
[9]: transferor.md
