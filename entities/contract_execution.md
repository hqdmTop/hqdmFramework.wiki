# Contract Execution

> An [`agreement_execution`][1] that is the provision of some thing in exchange for some consideration.

## Attributes

- `member_of` : A `member_of` relationship type where a `contract_execution` may be a `member_of` one or more [`class_of_contract_execution`][2].
- `part_of` : A `part_of` relationship type where a `contract_execution` is `part_of` exactly one [`contract_process`][3].

## Subtypes

- [`exchange_of_goods_and_money`][4]

## EXPRESS Specification

![Diagram 40](diagrams/diagram_40.png)

### Schema

```
ENTITY contract_execution
  SUBTYPE OF(agreement_execution);
    SELF\agreement_execution.member_of : OPTIONAL SET [1:?] OF class_of_contract_execution;
    SELF\agreement_execution.part_of   : SET [1:1] OF contract_process;
END_ENTITY;
```

[1]: agreement_execution
[2]: class_of_contract_execution
[3]: contract_process
[4]: exchange_of_goods_and_money
