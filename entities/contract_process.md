---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#contract_process
name: contract_process
description: An [[agreement_process]] that consists of an [[agree_contract]] and a [[contract_execution]].
supertypes:
  - "[[agreement_process]]"
subtypes:
  - "[[sale_of_goods]]"
member_of: "[[class_of_contract_process]]"
consists_of_: "[[contract_execution]]"
consists_of: "[[agree_contract]]"
category: state
aliases:
  - Contract Process
tags:
  - State
  - WholeLifeObject
---

# Contract Process

> An [`agreement_process`][agreement_process] that consists of an [`agree_contract`][agree_contract] and a [`contract_execution`][contract_execution].

## Attributes

- `member_of`: A `member_of` relationship type where a `contract_process` may be a `member_of` one or more [`class_of_contract_process`][class_of_contract_process].
- `consists_of_`: A `consists_of_` relationship type where a `contract_process` `consists_of` exactly one [`contract_execution`][contract_execution].
- `consists_of`: A `consists_of` relationship type where a `contract_process` `consists_of` exactly one [`agree_contract`][agree_contract].

## Subtypes

- [`sale_of_goods`][sale_of_goods]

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

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY contract_process;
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
  ENTITY state_of_activity;
    temporal_part_of        : OPTIONAL SET [1:?] OF activity;
    member_of               : OPTIONAL SET [1:?] OF class_of_state_of_activity;
  ENTITY activity;
    references              : OPTIONAL SET [1:?] OF thing;
    determines              : OPTIONAL SET [1:?] OF thing;
    causes                  : SET [1:?] OF event;
    member_of_kind          : SET [1:?] OF kind_of_activity;
  INVERSE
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
    part_of                 : OPTIONAL SET [1:?] OF reaching_agreement;
    part_of_                : OPTIONAL SET [1:?] OF agreement_execution;
  ENTITY agreement_process;
  ENTITY contract_process;
    member_of               : OPTIONAL SET [1:?] OF class_of_contract_process;
  INVERSE
    consists_of_            : SET [1:1] OF contract_execution FOR part_of;
    consists_of             : SET [1:1] OF agree_contract FOR part_of;
END_ENTITY;
```

  </p>
</details>

[agreement_process]: agreement_process
[agree_contract]: agree_contract
[contract_execution]: contract_execution
[class_of_contract_process]: class_of_contract_process
[agree_contract]: agree_contract
[sale_of_goods]: sale_of_goods
