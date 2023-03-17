# State of Amount of Money

> A [`socially_constructed_object`][1] that is also a [`state_of_physical_object`][2] that is a `temporal_part_of` an [`amount_of_money`][3]

## Attributes

- `temporal_part_of`: A `temporal_part_of` relationship type where a `state_of_amount_of_money` may be a `temporal_part_of` one or more [`amount_of_money`][3].
- `member_of`: A `member_of` relationship type where a `state_of_amount_of_money` may be a `member_of` one or more [`class_of_state_of_amount_of_money`][4].

## Subtypes

- [`amount_of_money`][3]
- [`money_asset`][4]

## EXPRESS Specification

![Diagram 34](diagrams/diagram_34.png)

### Schema

```
ENTITY state_of_amount_of_money
  SUBTYPE OF(state_of_socially_constructed_object, state_of_physical_object);
    SELF\state_of_socially_constructed_object.temporal_part_of : OPTIONAL SET [1:1] OF amount_of_money;
    SELF\state_of_socially_constructed_object.member_of        : OPTIONAL SET [1:?] OF class_of_state_of_amount_of_money;
END_ENTITY;
```

[1]: socially_constructed_object
[2]: state_of_physical_object
[3]: amount_of_money
[4]: class_of_state_of_amount_of_money
