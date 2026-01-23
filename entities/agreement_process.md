---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#agreement_process
name: agreement_process
description: A [[socially_constructed_activity]] that consists of a [[reaching_agreement]] and an [[agreement_execution]], where the [[agreement_execution]] is the course of action agreed to in the [[reaching_agreement]].
supertypes:
  - "[[socially_constructed_activity]]"
subtypes:
  - "[[contract_process]]"
member_of: "[[class_of_agreement_process]]"
consists_of_: "[[agreement_execution]]"
consists_of: "[[reaching_agreement]]"
category: state
aliases:
  - Agreement Process
tags:
  - State
  - WholeLifeObject
---

# Agreement Process

> A [`socially_constructed_activity`][socially_constructed_activity] that consists of a [`reaching_agreement`][reaching_agreement] and an [`agreement_execution`][agreement_execution], where the [`agreement_execution`][agreement_execution] is the course of action agreed to in the [`reaching_agreement`][reaching_agreement].

## Attributes

- `member_of`: A `member_of` relationship type where an `agreement_process` may be a `member_of` one or more [`class_of_agreement_process`][class_of_agreement_process].
- `consists_of_`: A `consists_of` relationship type where an `agreement_process` consists of at least one [`agreement_execution`][agreement_execution].
- `consists_of`: A `consists_of` relationship type where an `agreement_process` consists of exactly one [`reaching_agreement`][reaching_agreement].

## Subtypes

- [`contract_process`][contract_process]

## EXPRESS Specification

![Diagram 39](diagrams/diagram_39.png)

### Schema

```
ENTITY agreement_process
  SUBTYPE OF(socially_constructed_activity);
    SELF\socially_constructed_activity.member_of : OPTIONAL SET [1:?] OF class_of_agreement_process;
  INVERSE
    consists_of_                                 : SET [1:?] OF agreement_execution FOR part_of;
    SELF\activity.consists_of                    : SET [1:1] OF reaching_agreement FOR part_of;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY agreement_process;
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
    member_of               : OPTIONAL SET [1:?] OF class_of_agreement_process;
  INVERSE
    consists_of_            : SET [1:?] OF agreement_execution FOR part_of;
    consists_of             : SET [1:1] OF reaching_agreement FOR part_of;
END_ENTITY;
```

  </p>
</details>

[socially_constructed_activity]: socially_constructed_activity
[reaching_agreement]: reaching_agreement
[agreement_execution]: agreement_execution
[class_of_agreement_process]: class_of_agreement_process
[contract_process]: contract_process
