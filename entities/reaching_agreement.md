# Reaching Agreement

> A [`socially_constructed_activity`][1] where two or more parties determine a course of action.

## Attributes

- `member_of`: A `member_of` relationship type where a `reaching_agreement` may be a `member_of` one or more [`class_of_reaching_agreement`][2].
- `part_of`: A `part_of` relationship type where a `reaching_agreement` is a `part_of` exactly one [`agreement_process`][3].

## Subtypes

- [`agree_contract`][4]

## EXPRESS Specification

![Diagram 39](diagrams/diagram_39.png)

### Schema

```
ENTITY reaching_agreement
  SUBTYPE OF(socially_constructed_activity);
    SELF\socially_constructed_activity.member_of : OPTIONAL SET [1:?] OF class_of_reaching_agreement;
    SELF\socially_constructed_activity.part_of   : SET [1:1] OF agreement_process;
END_ENTITY;
```

[1]: socially_constructed_activity
[2]: class_of_reaching_agreement
[3]: agreement_process
[4]: agree_contract
