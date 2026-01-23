---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#association
name: association
description: An [[individual]] that `consists_of` the participants that are associated, and where the participants are `part_of` the same [[period_of_time]].
supertypes:
  - "[[individual]]"
  - "[[state_of_association]]"
subtypes:
  - "[[employment]]"
  - "[[ownership]]"
  - "[[representation_by_sign]]"
category: state
aliases:
  - Association
member_of: "[[class_of_association]]"
member_of_kind: "[[kind_of_association]]"
consists_of_participant: "[[participant]]"
tags:
  - State
  - WholeLifeObject
---

# Association

> An [`individual`][individual] that `consists_of` the participants that are associated, and where the participants are `part_of` the same [`period_of_time`][period_of_time].

## Attributes

- `member_of`: A `member_of` relationship type where an `association` may be a `member_of` one or more [`class_of_association`][class_of_association].
- `member_of_kind`: A `member_of_kind` relationship type where each `association` is a `member_of` one or more [`kind_of_association`][kind_of_association].
- `consists_of_participant`: A `consists_of` relationship type where each `association` consists of two or more [`participant`][participant]s.
  - Note: The cardinality constraint shows a minimum cardinality of one because this relationship will be retyped for particular participants in an association.

## Subtypes

- [`employment`][employment]
- [`ownership`][ownership]
- [`representation_by_sign`][representation_by_sign]

## EXPRESS Specification

![Diagram 13](diagrams/diagram_13.png)

### Schema

```
ENTITY association
  SUBTYPE OF(individual, state_of_association);
    SELF\individual.member_of      : OPTIONAL SET [1:?] OF class_of_association;
    SELF\individual.member_of_kind : SET [1:?] OF kind_of_association;
INVERSE
    consists_of_participant        : SET [1:?] OF participant FOR participant_in;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY association;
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
  ENTITY state_of_association;
    temporal_part_of        : OPTIONAL SET [1:?] OF association;
    member_of               : OPTIONAL SET [1:?] OF class_of_state_of_association;
  ENTITY association;
    member_of               : OPTIONAL SET [1:?] OF class_of_association;
    member_of_kind          : SET [1:?] OF kind_of_association;
  INVERSE
    consists_of_participant : SET [1:?] OF participant FOR participant_in;
END_ENTITY;
```

  </p>
</details>

[individual]: individual
[period_of_time]: period_of_time
[class_of_association]: class_of_association
[kind_of_association]: kind_of_association
[participant]: participant
[employment]: employment
[ownership]: ownership
[representation_by_sign]: representation_by_sign
