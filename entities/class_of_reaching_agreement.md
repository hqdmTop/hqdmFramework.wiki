# Class of Reaching Agreement

> A [`class_of_socially_constructed_activity`][1] that is [`reaching_agreement`][2] or any of its subsets.

## Attributes

- `part_of_by_class`: A `part_of_by_class` relationship type where a `member_of` a `class_of_reaching_agreement` may be a `part_of` a `member_of` a [`class_of_agreement_process`][3].

## Subtypes

- [`class_of_agree_contract`][4]

## EXPRESS Specification

![Diagram 39](diagrams/diagram_39.png)

### Schema

```
ENTITY class_of_reaching_agreement
  SUBTYPE OF(class_of_socially_constructed_activity);
    SELF\class_of_socially_constructed_activity.part_of_by_class : OPTIONAL SET [1:?] OF class_of_agreement_process;
END_ENTITY;
```

[1]: class_of_socially_constructed_activity
[2]: reaching_agreement
[3]: class_of_agreement_process
[4]: class_of_agree_contract
