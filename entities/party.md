---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#party
name: party
description: A [[state_of_party]] that is also a [[system]] that is a [[person]] or an [[organization]].
supertypes:
  - "[[state_of_party]]"
  - "[[system]]"
subtypes:
  - "[[organization]]"
  - "[[person]]"
category: state
aliases:
  - Party
tags:
  - Abstract
  - State
  - WholeLifeObject
---

# Party

> A [`state_of_party`][state_of_party] that is also a [`system`][system] that is a [`person`][person] or an [`organization`][organization].

## Attributes

- `member_of`: A `member_of` relationship type where a `party` may be a `member_of` one or more [`class_of_party`][class_of_party].
- `member_of_kind`: A `member_of_kind` relationship type where each `party` may be a `member_of` one or more [`kind_of_party`][kind_of_party].

## Subtypes

- [`organization`][organization]
- [`person`][person]

## EXPRESS Specification

![Diagram 30](diagrams/diagram_30.png)

### Schema

```
ENTITY party
  ABSTRACT
  SUBTYPE OF(state_of_party, system);
    SELF\state_of_party.member_of : OPTIONAL SET [1:?] OF class_of_party;
    SELF\system.member_of_kind    : OPTIONAL SET [1:?] OF kind_of_party;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY party;
  ENTITY thing;
    member__of             : OPTIONAL SET [1:?] OF class;
  ENTITY spatio_temporal_extent;
    part__of               : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    beginning              : OPTIONAL event;
    ending                 : OPTIONAL event;
    part_of_possible_world : SET [1:?] OF possible_world;
    temporal__part_of      : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    aggregated_into        : OPTIONAL SET [1:?] OF spatio_temporal_extent;
  INVERSE
    consists__of           : SET OF spatio_temporal_extent FOR part__of;
  ENTITY state;
  ENTITY state_of_physical_object;
  ENTITY state_of_ordinary_physical_object;
  ENTITY state_of_system;
  ENTITY state_of_party;
    temporal_part_of       : OPTIONAL SET [1:?] OF party;
  ENTITY thing;
    member__of             : OPTIONAL SET [1:?] OF class;
  ENTITY spatio_temporal_extent;
    part__of               : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    beginning              : OPTIONAL event;
    ending                 : OPTIONAL event;
    part_of_possible_world : SET [1:?] OF possible_world;
    temporal__part_of      : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    aggregated_into        : OPTIONAL SET [1:?] OF spatio_temporal_extent;
  INVERSE
    consists__of           : SET OF spatio_temporal_extent FOR part__of;
  ENTITY state;
  ENTITY state_of_physical_object;
  ENTITY state_of_ordinary_physical_object;
  ENTITY state_of_system;
  ENTITY thing;
    member__of             : OPTIONAL SET [1:?] OF class;
  ENTITY spatio_temporal_extent;
    part__of               : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    beginning              : OPTIONAL event;
    ending                 : OPTIONAL event;
    part_of_possible_world : SET [1:?] OF possible_world;
    temporal__part_of      : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    aggregated_into        : OPTIONAL SET [1:?] OF spatio_temporal_extent;
  INVERSE
    consists__of           : SET OF spatio_temporal_extent FOR part__of;
  ENTITY state;
  ENTITY individual;
  ENTITY thing;
    member__of             : OPTIONAL SET [1:?] OF class;
  ENTITY spatio_temporal_extent;
    part__of               : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    beginning              : OPTIONAL event;
    ending                 : OPTIONAL event;
    part_of_possible_world : SET [1:?] OF possible_world;
    temporal__part_of      : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    aggregated_into        : OPTIONAL SET [1:?] OF spatio_temporal_extent;
  INVERSE
    consists__of           : SET OF spatio_temporal_extent FOR part__of;
  ENTITY state;
  ENTITY state_of_physical_object;
  ENTITY physical_object;
  ENTITY thing;
    member__of             : OPTIONAL SET [1:?] OF class;
  ENTITY spatio_temporal_extent;
    part__of               : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    beginning              : OPTIONAL event;
    ending                 : OPTIONAL event;
    part_of_possible_world : SET [1:?] OF possible_world;
    temporal__part_of      : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    aggregated_into        : OPTIONAL SET [1:?] OF spatio_temporal_extent;
  INVERSE
    consists__of           : SET OF spatio_temporal_extent FOR part__of;
  ENTITY state;
  ENTITY state_of_physical_object;
  ENTITY state_of_ordinary_physical_object;
  ENTITY ordinary_physical_object;
    member_of              : OPTIONAL SET [1:?] OF class_of_ordinary_physical_object;
  ENTITY system;
    member_of              : OPTIONAL SET [1:?] OF class_of_system;
  ENTITY party;
    member_of              : OPTIONAL SET [1:?] OF class_of_party;
    member_of_kind         : OPTIONAL SET [1:?] OF kind_of_party;
END_ENTITY;
```

  </p>
</details>

[state_of_party]: state_of_party
[system]: system
[person]: person
[organization]: organization
[class_of_party]: class_of_party
[kind_of_party]: kind_of_party
[organization]: organization
[person]: person
