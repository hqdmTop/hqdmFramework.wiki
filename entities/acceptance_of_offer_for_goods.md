# Acceptance of Offer for Goods

> A [`reaching_agreement`][1] that consists of an [`offer`][2] of some thing in exchange for some consideration, and an [`acceptance_of_offer`][3].

## Attributes

- `member_of`: A `member_of` relationship type where an [`agree_contract`][4] may be a `member_of` one or more `class_of_agree_contract`.
- `part_of`: A `part_of` relationship type where an [`agree_contract`][4] is `part_of` exactly one [`contract_process`][5].
- `consists_of_`: A `consists_of` relationship type where an [`agree_contract`][4] `consists_of` exactly one `offer`.
- `consists_of`: A `consists_of` relationship type where the [`agree_contract`][4] `consists_of` exactly one [`acceptance_of_offer`][3].

## EXPRESS Specification

![Diagram 40](../diagrams/diagram_40.png)

### Schema

```
ENTITY agree_contract
  SUBTYPE OF (reaching_agreement);
    SELF\reaching_agreement.member_of : OPTIONAL SET [1:?] OF class_of_agree_contract;
    SELF\reaching_agreement.part_of   : SET [1:1] OF contract_process;
  INVERSE
    consists_of_              : SET [1:1] OF offer FOR part_of;
    SELF\activity.consists_of : SET [1:1] OF acceptance_of_offer FOR part_of;
END_ENTITY;
```

[1]: reaching_agreement.md
[2]: offer.md
[3]: acceptance_of_offer.md
[4]: agree_contract.md
[5]: contract_process.md
