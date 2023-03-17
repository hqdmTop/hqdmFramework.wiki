# Offer

> A [`socially_constructed_activity`][1] that proposes an exchange of some thing for some consideration.

## Attributes

- `member_of`: A `member_of` relationship type where an `offer` may be a `member_of` one or more [`class_of_offer`][2].
- `part_of`: A `part_of` relationship type where an `offer` may be `part_of` at most one [`agree_contract`][3].

## Subtypes

- [`offer_for_goods`][4]

## EXPRESS Specification

![Diagram 41](diagrams/diagram_41.png)

### Schema

```
ENTITY offer
  SUBTYPE OF(socially_constructed_activity);
    SELF\socially_constructed_activity.member_of : OPTIONAL SET [1:?] OF class_of_offer;
    SELF\socially_constructed_activity.part_of   : OPTIONAL SET [1:1] OF agree_contract;
END_ENTITY;
```

[1]: socially_constructed_activity
[2]: class_of_offer
[3]: agree_contract
[4]: offer_for_goods
