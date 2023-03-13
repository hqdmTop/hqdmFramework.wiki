# Class of Contract Execution

> A [`class_of_agreement_execution`][1] that is [`contract_execution`][2] or any of its subsets.

## Attributes

- `part_of_by_class`: A `part_of_by_class` relationship type where a `member_of` the `class_of_contract_execution` may be a `part_of` a `member_of` the [`class_of_contract_process`][3].

## EXPRESS Specification

![Diagram 40](../diagrams/diagram_40.png)

### Schema

```
ENTITY class_of_contract_execution
  SUBTYPE OF(class_of_agreement_execution);
    SELF\class_of_agreement_execution.part_of_by_class : OPTIONAL SET [1:?] OF class_of_contract_process;
END_ENTITY;
```

[1]: class_of_agreement_execution.md
[2]: contract_execution.md
[3]: class_of_contract_process.md
