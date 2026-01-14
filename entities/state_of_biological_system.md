---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#state_of_biological_system
name: state_of_biological_system
description: A [[state_of_ordinary_biological_object]] and [[state_of_system]] that is [[biological_system]] or a `temporal_part_of` a [[biological_system]].
supertypes:
  - "[[state_of_ordinary_biological_object]]"
  - "[[state_of_system]]"
subtypes:
  - "[[biological_system]]"
  - "[[state_of_person]]"
temporal_part_of: "[[biological_system]]"
member_of: "[[class_of_state_of_biological_system]]"
category: state
aliases:
  - State of Biological System
tags:
  - State
---

# State of Biological System

> A `state_of_ordinary_biological_object` and [`state_of_system`][state_of_system] that is [`biological_system`][biological_system] or a `temporal_part_of` a [`biological_system`][biological_system].

## Attributes

- `temporal_part_of`: A `temporal_part_of` relationship type where a `state_of_biological_system` may be a `temporal_part_of` one or more [`biological_system`][biological_system].
- `member_of`: A `member_of_relationship` type where a `state_of_biological_system` may be a `member_of` one or more [`class_of_state_of_biological_system`][class_of_state_of_biological_system].

## Subtypes

- [`biological_system`][biological_system]
- [`state_of_person`][state_of_person]

## EXPRESS Specification

![Diagram 22](diagrams/diagram_22.png)

### Schema

```
ENTITY state_of_biological_system
  SUBTYPE OF(state_of_ordinary_biological_object, state_of_system);
    SELF\state_of_ordinary_biological_object.temporal_part_of : OPTIONAL SET [1:?] OF biological_system;
    SELF\state_of_ordinary_biological_object.member_of        : OPTIONAL SET [1:?] OF class_of_state_of_biological_system;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY state_of_biological_system;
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
  ENTITY state_of_biological_object;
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
  ENTITY state_of_ordinary_biological_object;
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
    temporal_part_of       : OPTIONAL SET [1:?] OF system;
    member_of              : OPTIONAL SET [1:?] OF class_of_state_of_system;
  ENTITY state_of_biological_system;
    temporal_part_of       : OPTIONAL SET [1:?] OF biological_system;
    member_of              : OPTIONAL SET [1:?] OF class_of_state_of_biological_system;
END_ENTITY;
```

  </p>
</details>

[state_of_system]: state_of_system
[biological_system]: biological_system
[class_of_state_of_biological_system]: class_of_state_of_biological_system
[state_of_person]: state_of_person
