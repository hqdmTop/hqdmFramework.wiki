---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#state_of_party
name: state_of_party
description: A [[state_of_system]] that is a party or a `temporal_part_of` a [[party]].
supertypes:
  - "[[state_of_system]]"
subtypes:
  - "[[employer]]"
  - "[[owner]]"
  - "[[party]]"
  - "[[state_of_organization]]"
  - "[[state_of_person]]"
  - "[[transferee]]"
  - "[[transferor]]"
temporal_part_of: "[[party]]"
member_of: "[[class_of_state_of_party]]"
category: state
aliases:
  - State of Party
tags:
  - Abstract
  - State
---

# State of Party

> A [`state_of_system`][state_of_system] that is a party or a `temporal_part_of` a [`party`][party].

## Attributes

- `temporal_part_of`: A `temporal_part_of` relationship type where a `state_of_party` may be a `temporal_part_of` one or more [`party`][party].
- `member_of`: A `member_of` relationship type where a `state_of_party` may be a `member_of` one or more [`class_of_state_of_party`][class_of_state_of_party].

## Subtypes

- [`employer`][employer]
- [`owner`][owner]
- [`party`][party]
- [`state_of_organization`][state_of_organization]
- [`state_of_person`][state_of_person]
- [`transferee`][transferee]
- [`transferor`][transferor]

## EXPRESS Specification

![Diagram 30](diagrams/diagram_30.png)

### Schema

```
ENTITY state_of_party
  ABSTRACT
  SUBTYPE OF(state_of_system);
    SELF\state_of_system.temporal_part_of : OPTIONAL SET [1:?] OF party;
    SELF\state_of_system.member_of        : OPTIONAL SET [1:?] OF class_of_state_of_party;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY state_of_party;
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
    member_of              : OPTIONAL SET [1:?] OF class_of_state_of_party;
END_ENTITY;
```

  </p>
</details>

[state_of_system]: state_of_system
[party]: party
[class_of_state_of_party]: class_of_state_of_party
[employer]: employer
[owner]: owner
[state_of_organization]: state_of_organization
[state_of_person]: state_of_person
[transferee]: transferee
[transferor]: transferor
