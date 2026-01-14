---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#state_of_organization_component
name: state_of_organization_component
description: A [[state_of_system_component]] that is also a [[state_of_socially_constructed_object]] that is a `temporal_part_of` an [[organization_component]].
supertypes:
  - "[[state_of_socially_constructed_object]]"
  - "[[state_of_system_component]]"
subtypes:
  - "[[organization_component]]"
  - "[[state_of_position]]"
temporal_part_of: "[[organization_component]]"
member_of: "[[class_of_state_of_organization_component]]"
category: state
aliases:
  - State of Organization Component
tags:
  - State
---

# State of Organization Component

> A [`state_of_system_component`][state_of_system_component] that is also a [`state_of_socially_constructed_object`][state_of_socially_constructed_object] that is a `temporal_part_of` an [`organization_component`][organization_component].

## Attributes

- `temporal_part_of`: A `temporal_part_of` relationship type where a `state_of_organization_component` may be a `temporal_part_of` one or more [`organization_component`][organization_component].
- `member_of`: A `member_of` relationship type where a `state_of_organization_component` may be a `member_of` one or more [`class_of_state_of_organization_component`][class_of_state_of_organization_component].

## Subtypes

- [`organization_component`][organization_component]
- [`state_of_position`][state_of_position]

## EXPRESS Specification

![Diagram 33](diagrams/diagram_33.png)

### Schema

```
ENTITY state_of_organization_component
  SUBTYPE OF(state_of_system_component, state_of_socially_constructed_object);
    SELF\state_of_system_component.temporal_part_of : OPTIONAL SET [1:?] OF organization_component;
    SELF\state_of_system_component.member_of        : OPTIONAL SET [1:?] OF class_of_state_of_organization_component;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY state_of_organization_component;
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
  ENTITY state_of_socially_constructed_object;
    member_of              : OPTIONAL SET [1:?] OF class_of_state_of_socially_constructed_object;
    temporal_part_of       : OPTIONAL SET [1:?] OF socially_constructed_object;
  ENTITY state_of_organization_component;
    temporal_part_of       : OPTIONAL SET [1:?] OF organization_component;
    member_of              : OPTIONAL SET [1:?] OF class_of_state_of_organization_component;
END_ENTITY;
```

  </p>
</details>

[state_of_system_component]: state_of_system_component
[state_of_socially_constructed_object]: state_of_socially_constructed_object
[organization_component]: organization_component
[class_of_state_of_organization_component]: class_of_state_of_organization_component
[state_of_position]: state_of_position
