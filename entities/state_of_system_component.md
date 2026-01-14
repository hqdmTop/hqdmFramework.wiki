---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#state_of_system_component
name: state_of_system_component
description: A [[state_of_physical_object]] that is a [[system_component]] or a `temporal_part_of` a [[system_component]].
supertypes:
  - "[[state_of_physical_object]]"
subtypes:
  - "[[installed_object]]"
  - "[[state_of_biological_system_component]]"
  - "[[state_of_functional_system_component]]"
  - "[[state_of_organization_component]]"
  - "[[system_component]]"
temporal_part_of: "[[system_component]]"
member_of: "[[class_of_state_of_system_component]]"
category: state
aliases:
  - State of System Component
tags:
  - State
---

# State of System Component

> A [`state_of_physical_object`][state_of_physical_object] that is a [`system_component`][system_component] or a `temporal_part_of` a [`system_component`][system_component].

## Attributes

- `temporal_part_of`: A `temporal_part_of` relationship type where a `state_of_system_component` may be a `temporal_part_of` one or more [`system_component`][system_component].
- `member_of`: A `member_of` relationship type where a `state_of_system_component` may be a `member_of` one or more [`class_of_state_of_system_component`][class_of_state_of_system_component].

## Subtypes

- [`installed_object`][installed_object]
- [`state_of_biological_system_component`][state_of_biological_system_component]
- [`state_of_functional_system_component`][state_of_functional_system_component]
- [`state_of_organization_component`][state_of_organization_component]
- [`system_component`][system_component]

## EXPRESS Specification

![Diagram 18](diagrams/diagram_18.png)

### Schema

```
ENTITY state_of_system_component
  SUBTYPE OF(state_of_physical_object);
    SELF\state_of_physical_object.temporal_part_of : OPTIONAL SET [1:?] OF system_component;
    SELF\state_of_physical_object.member_of        : OPTIONAL SET [1:?] OF class_of_state_of_system_component;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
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
  ENTITY state_of_physical_object;
  ENTITY state_of_system_component;
    temporal_part_of       : OPTIONAL SET [1:?] OF system_component;
    member_of              : OPTIONAL SET [1:?] OF class_of_state_of_system_component;
END_ENTITY;
```

  </p>
</details>

[state_of_physical_object]: state_of_physical_object
[system_component]: system_component
[class_of_state_of_system_component]: class_of_state_of_system_component
[installed_object]: installed_object
[state_of_biological_system_component]: state_of_biological_system_component
[state_of_functional_system_component]: state_of_functional_system_component
[state_of_organization_component]: state_of_organization_component
