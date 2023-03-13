# Class of Agree Contract

> A [`class_of_reaching_agreement`][1] that is [`agree_contract`][2] or any of its subsets.

## Attributes

- `part_of_by_class`: A `part_of_by_class` relationship type where a `member_of` the `class_of_agree_contract` may be a `part_of` a `member_of` one or more [`class_of_contract_process`][3].

## EXPRESS Specification

![Diagram 40](../diagrams/diagram_40.png)

### Schema

```
ENTITY class_of_agree_contract
  SUBTYPE OF(class_of_reaching_agreement);
    SELF\class_of_reaching_agreement.part_of_by_class : OPTIONAL SET [1:?] OF class_of_contract_process;
END_ENTITY;
```

[1]: class_of_reaching_agreement.md
[2]: agree_contract.md
[3]: class_of_contract_process.md
