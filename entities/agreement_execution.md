# Agreement Execution

> A [`socially_constructed_activity`][1] where two or more parties carry out a course of action previously agreed upon.

## Attributes

- `member_of`: A `member_of` relationship type where an `agreement_execution` may be a `member_of` one or more [`class_of_agreement_execution`][2].
- `part_of`: A `part_of` relationship type where an `agreement_execution` is `part_of` exactly one [`agreement_process`][3].

## Subtypes

- [`contract_execution`][4]

## EXPRESS Specification

![Diagram 39](diagrams/diagram_39.png)

### Schema

```
ENTITY agreement_execution
  SUBTYPE OF(socially_constructed_activity);
    SELF\socially_constructed_activity.member_of : OPTIONAL SET [1:?] OF class_of_agreement_execution;
    SELF\socially_constructed_activity.part_of   : SET [1:1] OF agreement_process;
END_ENTITY;
```

[1]: socially_constructed_activity
[2]: class_of_agreement_execution
[3]: agreement_process
[4]: agreement_execution
