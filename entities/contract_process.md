# Contract Process

> An [`agreement_process`][1] that consists of an [`agree_contract`][2] and a [`contract_execution`][3].

## Attributes

- `member_of`: A `member_of` relationship type where a `contract_process` may be a `member_of` one or more [`class_of_contract_process`][4].
- `consists_of_`: A `consists_of_` relationship type where a `contract_process` `consists_of` exactly one [`contract_execution`][3].
- `consists_of`: A `consists_of` relationship type where a `contract_process` `consists_of` exactly one [`agree_contract`][5].

## Subtypes

- [`sale_of_goods`][6]

## EXPRESS Specification

![Diagram 40](diagrams/diagram_40.png)

### Schema

```
ENTITY contract_process
  SUBTYPE OF(agreement_process);
    SELF\agreement_process.member_of    : OPTIONAL SET [1:?] OF class_of_contract_process;
  INVERSE
    SELF\agreement_process.consists_of_ : SET [1:1] OF contract_execution FOR part_of;
    SELF\agreement_process.consists_of  : SET [1:1] OF agree_contract FOR part_of;
END_ENTITY;
```

[1]: agreement_process
[2]: agree_contract
[3]: contract_execution
[4]: class_of_contract_process
[5]: agree_contract
[6]: sale_of_goods
