---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#state_of_system
name: state_of_system
description: A [[state_of_ordinary_physical_object]] that is a [[system]] or a `temporal_part_of` a [[system]].
supertypes:
  - "[[state_of_ordinary_physical_object]]"
subtypes:
  - "[[state_of_biological_system]]"
  - "[[state_of_functional_system]]"
  - "[[state_of_party]]"
  - "[[system]]"
temporal_part_of: "[[system]]"
member_of: "[[class_of_state_of_system]]"
category: state
aliases:
  - State of System
tags:
  - State
---

# State of System

> A [`state_of_ordinary_physical_object`][state_of_ordinary_physical_object] that is a [`system`][system] or a `temporal_part_of` a [`system`][system].

## Attributes

- `temporal_part_of`: A `temporal_part_of` relationship type where a `state_of_system` may be a `temporal_part_of` one or more [`system`][system].
- `member_of`: A `member_of` relationship type where a `state_of_system` may be a `member_of` one or more [`class_of_state_of_system`][class_of_state_of_system].

## Subtypes

- [`state_of_biological_system`][state_of_biological_system]
- [`state_of_functional_system`][state_of_functional_system]
- [`state_of_party`][state_of_party]
- [`system`][system]

## EXPRESS Specification

![Diagram 17](diagrams/diagram_17.png)

### Schema

```
ENTITY state_of_system
  SUBTYPE OF(state_of_ordinary_physical_object);
    SELF\state_of_ordinary_physical_object.temporal_part_of : OPTIONAL SET [1:?] OF system;
    SELF\state_of_ordinary_physical_object.member_of        : OPTIONAL SET [1:?] OF class_of_state_of_system;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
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
  ENTITY state_of_physical_object;
  ENTITY state_of_ordinary_physical_object;
  ENTITY state_of_system;
    temporal_part_of       : OPTIONAL SET [1:?] OF system;
    member_of              : OPTIONAL SET [1:?] OF class_of_state_of_system;
END_ENTITY;
```

  </p>
</details>

[state_of_ordinary_physical_object]: state_of_ordinary_physical_object
[system]: system
[class_of_state_of_system]: class_of_state_of_system
[state_of_biological_system]: state_of_biological_system
[state_of_functional_system]: state_of_functional_system
[state_of_party]: state_of_party
