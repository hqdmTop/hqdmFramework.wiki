---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#socially_constructed_activity
name: socially_constructed_activity
description: Any [[socially_constructed_object]] that is also an [[activity]].
supertypes:
  - "[[activity]]"
  - "[[socially_constructed_object]]"
subtypes:
  - "[[acceptance_of_offer]]"
  - "[[agreement_execution]]"
  - "[[agreement_process]]"
  - "[[offer]]"
  - "[[reaching_agreement]]"
  - "[[transfer_of_ownership]]"
member_of: "[[class_of_socially_constructed_activity]]"
part_of: "[[reaching_agreement]]"
part_of_: "[[agreement_execution]]"
category: state
aliases:
  - Socially Constructed Activity
tags:
  - State
  - WholeLifeObject
---

# Socially Constructed Activity

> Any [`socially_constructed_object`][socially_constructed_object] that is also an [`activity`][activity].

## Attributes

- `member_of`: A `member_of` relationship type where a `socially_constructed_activity` may be a `member_of` one or more [`class_of_socially_constructed_activity`][class_of_socially_constructed_activity].
- `part_of`: A `part_of` relationship type where a `socially_constructed_activity` may be a `part_of` one or more [`reaching_agreement`][reaching_agreement].
- `part_of_`: A `part_of` relationship type where a `socially_constructed_activity` may be a `part_of` one or more [`agreement_execution`][agreement_execution].

## Subtypes

- [`acceptance_of_offer`][acceptance_of_offer]
- [`agreement_execution`][agreement_execution]
- [`agreement_process`][agreement_process]
- [`offer`][offer]
- [`reaching_agreement`][reaching_agreement]
- [`transfer_of_ownership`][transfer_of_ownership]

## EXPRESS Specification

![Diagram 37](diagrams/diagram_37.png)

### Schema

```
ENTITY socially_constructed_activity
  SUBTYPE OF(activity, socially_constructed_object);
    SELF\activity.member_of : OPTIONAL SET [1:?] OF class_of_socially_constructed_activity;
    SELF\activity.part_of   : OPTIONAL SET [1:?] OF reaching_agreement;
    part_of_                : OPTIONAL SET [1:?] OF agreement_execution;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY socially_constructed_activity;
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
    part_of                 : OPTIONAL SET [1:?] OF reaching_agreement;
    part_of_                : OPTIONAL SET [1:?] OF agreement_execution;
END_ENTITY;
```

  </p>
</details>

[socially_constructed_object]: socially_constructed_object
[activity]: activity
[class_of_socially_constructed_activity]: class_of_socially_constructed_activity
[reaching_agreement]: reaching_agreement
[acceptance_of_offer]: acceptance_of_offer
[agreement_execution]: agreement_execution
[agreement_process]: agreement_process
[offer]: offer
[transfer_of_ownership]: transfer_of_ownership
