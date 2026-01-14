---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#state_of_functional_system_component
name: state_of_functional_system_component
description: A [[state_of_functional_object]] that is a [[system_component]] or a `temporal_part_of` a [[system_component]].
supertypes:
  - "[[state_of_functional_object]]"
  - "[[state_of_system_component]]"
subtypes:
  - "[[functional_system_component]]"
  - "[[installed_functional_system_component]]"
temporal_part_of: "[[functional_system_component]]"
member_of: "[[class_of_state_of_functional_system_component]]"
category: state
aliases:
  - State of Functional System Component
tags:
  - State
---

# State of Functional System Component

> A [`state_of_functional_object`][state_of_functional_object] and [`state_of_system_component`][state_of_system_component] that is a [`functional_system_component`][functional_system_component] or a `temporal_part_of` a [`functional_system_component`][functional_system_component].

## Attributes

- `temporal_part_of`: A `temporal_part_of` relationship type where a `state_of_functional_system_component` may be a `temporal_part_of` one or more [`functional_system_component`][functional_system_component].
- `member_of`: A `member_of` relationship type where a `state_of_functional_system_component` may be a `member_of` one or more [`class_of_state_of_functional_system_component`][class_of_state_of_functional_system_component].

## Subtypes

- [`functional_system_component`][functional_system_component]
- [`installed_functional_system_component`][installed_functional_system_component]

## EXPRESS Specification

![Diagram 28](diagrams/diagram_28.png)

### Schema

```
ENTITY state_of_functional_system_component
  SUBTYPE OF(state_of_functional_object, state_of_system_component);
    SELF\state_of_functional_object.temporal_part_of : OPTIONAL SET [1:?] OF functional_system_component;
    SELF\state_of_functional_object.member_of        : OPTIONAL SET [1:?] OF class_of_state_of_functional_system_component;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY state_of_functional_system_component;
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
  ENTITY state_of_intentionally_constructed_object;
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
  ENTITY state_of_functional_object;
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
  ENTITY state_of_functional_system_component;
    temporal_part_of       : OPTIONAL SET [1:?] OF functional_system_component;
    member_of              : OPTIONAL SET [1:?] OF class_of_state_of_functional_system_component;
END_ENTITY;
```

  </p>
</details>

[state_of_functional_object]: state_of_functional_object
[state_of_system_component]: state_of_system_component
[functional_system_component]: functional_system_component
[class_of_state_of_functional_system_component]: class_of_state_of_functional_system_component
[installed_functional_system_component]: installed_functional_system_component
