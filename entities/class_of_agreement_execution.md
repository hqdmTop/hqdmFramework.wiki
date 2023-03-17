# Class of Agreement Execution

> A [`class_of_socially_constructed_activity`][1] that is [`agreement_execution`][2] or any of its subsets.

## Attributes

`part_of_by_class`: A `part_of_by_class` relationship type where a `member_of` the `class_of_agreement_execution` may be a `part_of` a `member_of` the [`class_of_agreement_process`][3].

## Subtypes

- [`class_of_contract_execution`][4]

## EXPRESS Specification

![Diagram 39](diagrams/diagram_39.png)

### Schema

```
ENTITY class_of_agreement_execution
  SUBTYPE OF(class_of_socially_constructed_activity);
    SELF\class_of_socially_constructed_activity.part_of_by_class : OPTIONAL SET [1:?] OF class_of_agreement_process;
END_ENTITY;
```

[1]: class_of_socially_constructed_activity
[2]: agreement_execution
[3]: class_of_agreement_process
[4]: class_of_contract_execution
