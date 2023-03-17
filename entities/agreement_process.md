# Agreement Process

> A [`socially_constructed_activity`][1] that consists of a [`reaching_agreement`][2] and an [`agreement_execution`][3], where the [`agreement_execution`][3] is the course of action agreed to in the [`reaching_agreement`][2].

## Attributes

- `member_of`: A `member_of` relationship type where an `agreement_process` may be a `member_of` one or more [`class_of_agreement_process`][4].
- `consists_of_`: A `consists_of` relationship type where an `agreement_process` consists of at least one [`agreement_execution`][3].
- `consists_of`: A `consists_of` relationship type where an `agreement_process` consists of exactly one [`reaching_agreement`][2].

## Subtypes

- [`contract_process`][5]

## EXPRESS Specification

![Diagram 39](diagrams/diagram_39.png)

### Schema

```
ENTITY agreement_process
  SUBTYPE OF(socially_constructed_activity);
    SELF\socially_constructed_activity.member_of : OPTIONAL SET [1:?] OF class_of_agreement_process;
  INVERSE
    consists_of_                                 : SET [1:?] OF agreement_execution FOR part_of;
    SELF\activity.consists_of                    : SET [1:1] OF reaching_agreement FOR part_of;
END_ENTITY;
```

[1]: socially_constructed_activity
[2]: reaching_agreement
[3]: agreement_execution
[4]: class_of_agreement_process
[5]: contract_process
