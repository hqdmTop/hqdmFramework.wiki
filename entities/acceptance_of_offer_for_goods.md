---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#acceptance_of_offer_for_goods
name: acceptance_of_offer_for_goods
description: A [[reaching_agreement]] that consists of an [[offer]] of some thing in exchange for some consideration, and an [[acceptance_of_offer]].
supertypes:
  - "[[reaching_agreement]]"
member_of: "[[class_of_agree_contract]]"
part_of: "[[contract_process]]"
consists_of_: "[[offer]]"
consists_of: "[[acceptance_of_offer]]"
category: state
aliases:
  - Acceptance of Offer for Goods
tags:
  - State
  - WholeLifeObject
---

# Acceptance of Offer for Goods

> A [`reaching_agreement`][reaching_agreement] that consists of an [`offer`][offer] of some thing in exchange for some consideration, and an [`acceptance_of_offer`][acceptance_of_offer].

## Attributes

- `member_of`: A `member_of` relationship type where an [`agree_contract`][agree_contract] may be a `member_of` one or more [`class_of_agree_contract`][class_of_agree_contract].
- `part_of`: A `part_of` relationship type where an [`agree_contract`][agree_contract] is `part_of` exactly one [`contract_process`][contract_process].
- `consists_of_`: A `consists_of` relationship type where an [`agree_contract`][agree_contract] `consists_of` exactly one [`offer`][offer].
- `consists_of`: A `consists_of` relationship type where the [`agree_contract`][agree_contract] `consists_of` exactly one [`acceptance_of_offer`][acceptance_of_offer].

## EXPRESS Specification

![Diagram 42](diagrams/diagram_42.png)

### Schema

```
ENTITY agree_contract
  SUBTYPE OF (reaching_agreement);
    SELF\reaching_agreement.member_of : OPTIONAL SET [1:?] OF class_of_agree_contract;
    SELF\reaching_agreement.part_of   : SET [1:1] OF contract_process;
  INVERSE
    consists_of_                      : SET [1:1] OF offer FOR part_of;
    SELF\activity.consists_of         : SET [1:1] OF acceptance_of_offer FOR part_of;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY acceptance_of_offer_for_goods;
  ENTITY thing;
    member__of              : OPTIONAL SET [1:?] OF class;
  ENTITY spatio_temporal_extent;
    part__of                : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    beginning               : OPTIONAL event;
    ending                  : OPTIONAL event;
    part_of_possible_world  : SET [1:?] OF possible_world;
    temporal__part_of       : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    aggregated_into         : OPTIONAL SET [1:?] OF spatio_temporal_extent;
  INVERSE
    consists__of            : SET OF spatio_temporal_extent FOR part__of;
  ENTITY state;
  ENTITY individual;
  ENTITY thing;
    member__of              : OPTIONAL SET [1:?] OF class;
  ENTITY spatio_temporal_extent;
    part__of                : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    beginning               : OPTIONAL event;
    ending : OPTIONAL event;
    part_of_possible_world  : SET [1:?] OF possible_world;
    temporal__part_of       : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    aggregated_into         : OPTIONAL SET [1:?] OF spatio_temporal_extent;
  INVERSE
    consists__of            : SET OF spatio_temporal_extent FOR part__of;
  ENTITY state;
  ENTITY state_of_activity;
    temporal_part_of        : OPTIONAL SET [1:?] OF activity;
    member_of               : OPTIONAL SET [1:?] OF class_of_state_of_activity;
  ENTITY activity;
    determines              : OPTIONAL SET [1:?] OF thing;
    causes                  : SET [1:?] OF event;
    member_of_kind          : SET [1:?] OF kind_of_activity;
  INVERSE
    consists_of             : SET OF activity FOR part_of;
    consists_of_participant : SET [1:?] OF participant FOR participant_in;
  ENTITY thing;
    member__of              : OPTIONAL SET [1:?] OF class;
  ENTITY spatio_temporal_extent;
    part__of                : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    beginning               : OPTIONAL event;
    ending                  : OPTIONAL event;
    part_of_possible_world  : SET [1:?] OF possible_world;
    temporal__part_of       : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    aggregated_into         : OPTIONAL SET [1:?] OF spatio_temporal_extent;
  INVERSE
    consists__of            : SET OF spatio_temporal_extent FOR part__of;
  ENTITY state;
  ENTITY individual;
  ENTITY thing;
    member__of              : OPTIONAL SET [1:?] OF class;
  ENTITY spatio_temporal_extent;
    part__of                : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    beginning               : OPTIONAL event;
    ending                  : OPTIONAL event;
    part_of_possible_world  : SET [1:?] OF possible_world;
    temporal__part_of       : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    aggregated_into         : OPTIONAL SET [1:?] OF spatio_temporal_extent;
  INVERSE
    consists__of            : SET OF spatio_temporal_extent FOR part__of;
  ENTITY state;
  ENTITY state_of_intentionally_constructed_object;
  ENTITY intentionally_constructed_object;
  ENTITY thing;
    member__of              : OPTIONAL SET [1:?] OF class;
  ENTITY spatio_temporal_extent;
    part__of                : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    beginning               : OPTIONAL event;
    ending                  : OPTIONAL event;
    part_of_possible_world  : SET [1:?] OF possible_world;
    temporal__part_of       : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    aggregated_into         : OPTIONAL SET [1:?] OF spatio_temporal_extent;
  INVERSE
    consists__of            : SET OF spatio_temporal_extent FOR part__of;
  ENTITY state;
  ENTITY state_of_intentionally_constructed_object;
  ENTITY state_of_socially_constructed_object;
    member_of               : OPTIONAL SET [1:?] OF class_of_state_of_socially_constructed_object;
    temporal_part_of        : OPTIONAL SET [1:?] OF socially_constructed_object;
  ENTITY socially_constructed_object;
    member_of               : OPTIONAL SET [1:?] OF class_of_socially_constructed_object;
    member_of_kind          : OPTIONAL SET [1:?] OF kind_of_socially_constructed_object;
  ENTITY socially_constructed_activity;
    member_of               : OPTIONAL SET [1:?] OF class_of_socially_constructed_activity;
    part_of_                : OPTIONAL SET [1:?] OF agreement_execution;
  ENTITY acceptance_of_offer;
  ENTITY acceptance_of_offer_for_goods;
    references              : SET [1:1] OF offer_for_goods;
    part_of                 : SET [1:1] OF offer_and_acceptance_for_goods;
END_ENTITY;
```

  </p>
</details>

[reaching_agreement]: reaching_agreement
[offer]: offer
[acceptance_of_offer]: acceptance_of_offer
[agree_contract]: agree_contract
[contract_process]: contract_process
[class_of_agree_contract]: class_of_agree_contract
[offer]: offer
