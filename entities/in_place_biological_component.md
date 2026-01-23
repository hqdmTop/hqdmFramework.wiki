---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#in_place_biological_component
name: In-Place Biological Component
description: An [[installed_object]] that is also a [[state_of_ordinary_biological_object]] and a [[state_of_system_component]].
supertypes:
  - "[[installed_object]]"
  - "[[state_of_biological_system_component]]"
  - "[[state_of_ordinary_biological_object]]"
  - "[[state_of_system_component]]"
member_of: "[[class_of_in_place_biological_component]]"
category: state
aliases:
  - In-Place Biological Component
tags:
  - State
---

# In-Place Biological Component

> An [`installed_object`][installed_object] that is also a [`state_of_ordinary_biological_object`][state_of_ordinary_biological_object] and a [`state_of_system_component`][state_of_system_component].

## Attributes

- `member_of`: A `member_of` relationship type where an `in_place_biological_component` may be a `member_of` one or more [`class_of_in_place_biological_component`][class_of_in_place_biological_component].

## EXPRESS Specification

![Diagram 24](diagrams/diagram_24.png)

### Schema

```
ENTITY in_place_biological_component
  SUBTYPE OF(state_of_biological_system_component, installed_object, state_of_ordinary_biological_object);
    SELF\state_of_biological_system_component.member_of : OPTIONAL SET [1:?] OF class_of_in_place_biological_component;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY in_place_biological_component;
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
  ENTITY state_of_system_component;
    temporal_part_of       : OPTIONAL SET [1:?] OF system_component;
    member_of              : OPTIONAL SET [1:?] OF class_of_state_of_system_component;
  ENTITY state_of_biological_system_component;
    temporal_part_of       : OPTIONAL SET [1:?] OF biological_system_component;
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
    temporal_part_of       : OPTIONAL SET [1:?] OF ordinary_physical_object;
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
  ENTITY state_of_system_component;
    temporal_part_of       : OPTIONAL SET [1:?] OF system_component;
    member_of              : OPTIONAL SET [1:?] OF class_of_state_of_system_component;
  ENTITY installed_object;
    member_of              : OPTIONAL SET [1:?] OF class_of_installed_object;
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
    temporal_part_of       : OPTIONAL SET [1:?] OF ordinary_physical_object;
  ENTITY state_of_ordinary_biological_object;
    temporal_part_of       : OPTIONAL SET [1:?] OF ordinary_biological_object;
    member_of              : OPTIONAL SET [1:?] OF class_of_state_of_ordinary_biological_object;
  ENTITY in_place_biological_component;
    member_of              : OPTIONAL SET [1:?] OF class_of_in_place_biological_component;
END_ENTITY;
```

  </p>
</details>

[installed_object]: installed_object
[state_of_ordinary_biological_object]: state_of_ordinary_biological_object
[state_of_system_component]: state_of_system_component
[class_of_in_place_biological_component]: class_of_in_place_biological_component
