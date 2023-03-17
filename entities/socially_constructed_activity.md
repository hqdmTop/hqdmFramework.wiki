# Socially Constructed Activity

> Any [`socially_constructed_object`][1] that is also an [`activity`][2].

## Attributes

- `member_of`: A `member_of` relationship type where a `socially_constructed_activity` may be a `member_of` one or more [`class_of_socially_constructed_activity`][3].
- `part_of`: A `part_of` relationship type where a `socially_constructed_activity` may be a `part_of` one or more [`reaching_agreement`][4].
- `part_of_`: A `part_of` relationship type where a [`socially_constructed_object`][1] may be a `part_of` one or more [`agreement_execution`][4].

## Subtypes

- [`acceptance_of_offer`][5]
- [`agreement_execution`][6]
- [`agreement_process`][7]
- [`offer`][8]
- [`reaching_agreement`][4]
- [`transfer_of_ownership`][9]

## EXPRESS Specification

![Diagram 37](diagrams/diagram_37.png)

### Schema

```
ENTITY socially_constructed_activity
  SUBTYPE OF(activity, socially_constructed_object);
    SELF\activity.member_of : OPTIONAL SET [1:?] OF class_of_socially_constructed_activity;
    SELF\activity.part_of   : OPTIONAL SET [1:?] OF reaching_agreement;
    part_of_                : OPTIONAL SET [1:?] OF agreement_execution;
END_ENTITY;
```

[1]: socially_constructed_object
[2]: activity
[3]: class_of_socially_constructed_activity
[4]: reaching_agreement
[5]: acceptance_of_offer
[6]: agreement_execution
[7]: agreement_process
[8]: offer
[9]: transfer_of_ownership
