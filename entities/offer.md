---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#offer
name: offer
description: A [[socially_constructed_activity]] that proposes an exchange of some thing for some consideration.
supertypes:
  - "[[socially_constructed_activity]]"
subtypes:
  - "[[offer_for_goods]]"
member_of: "[[class_of_offer]]"
part_of: "[[agree_contract]]"
category: state
aliases:
  - Offer
tags:
  - State
  - WholeLifeObject
---

# Offer

> A [`socially_constructed_activity`][socially_constructed_activity] that proposes an exchange of some thing for some consideration.

## Attributes

- `member_of`: A `member_of` relationship type where an `offer` may be a `member_of` one or more [`class_of_offer`][class_of_offer].
- `part_of`: A `part_of` relationship type where an `offer` may be `part_of` at most one [`agree_contract`][agree_contract].

## Subtypes

- [`offer_for_goods`][offer_for_goods]

## EXPRESS Specification

![Diagram 41](diagrams/diagram_41.png)

### Schema

```
ENTITY offer
  SUBTYPE OF(socially_constructed_activity);
    SELF\socially_constructed_activity.member_of : OPTIONAL SET [1:?] OF class_of_offer;
    SELF\socially_constructed_activity.part_of   : OPTIONAL SET [1:1] OF agree_contract;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY offer;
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
    part_of_                : OPTIONAL SET [1:?] OF agreement_execution;
  ENTITY offer;
    member_of               : OPTIONAL SET [1:?] OF class_of_offer;
    part_of                 : OPTIONAL SET [1:1] OF agree_contract;
END_ENTITY;
```

  </p>
</details>

[socially_constructed_activity]: socially_constructed_activity
[class_of_offer]: class_of_offer
[agree_contract]: agree_contract
[offer_for_goods]: offer_for_goods
