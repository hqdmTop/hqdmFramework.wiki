---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#system_component
name: system_component
description: A [[physical_object]] that is a `component_of` a [[system]] and that can be completely replaced without losing identity.
supertypes:
  - "[[physical_object]]"
  - "[[state_of_system_component]]"
subtypes:
  - "[[biological_system_component]]"
  - "[[functional_system_component]]"
  - "[[organization_component]]"
component_of: "[[system]]"
member_of: "[[class_of_system_component]]"
category: state
aliases:
  - System Component
tags:
  - State
  - WholeLifeObject
---

# System Component

> A [`physical_object`][physical_object] that is a `component_of` a [`system`][system] and that can be completely replaced without losing identity.

Note: A `system_component` is existence dependent on the system it is a component of, unlike any [`ordinary_physical_object`][ordinary_physical_object] that may be installed as the component.

## Attributes

- `component_of`: A `part_of` relationship type where each `system_component` is `part_of` exactly one [`system`][system].
- `member_of`: A `member_of` relationship type where a `system_component` may be a `member_of` one or more [`class_of_system_component`][class_of_system_component].

## Subtypes

- [`biological_system_component`][biological_system_component]
- [`functional_system_component`][functional_system_component]
- [`organization_component`][organization_component]

## EXPRESS Specification

![Diagram 18](diagrams/diagram_18.png)

### Schema

```
ENTITY system_component
  SUBTYPE OF(physical_object, state_of_system_component);
    component_of                   : SET [1:1] OF system;
    SELF\physical_object.member_of : OPTIONAL SET [1:?] OF class_of_system_component;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY system_component;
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
    member_of_kind         : OPTIONAL SET [1:?] OF kind_of_physical_object;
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
  ENTITY system_component;
    component_of           : SET [1:1] OF system;
    member_of              : OPTIONAL SET [1:?] OF class_of_system_component;
END_ENTITY;
```

  </p>
</details>

[physical_object]: physical_object
[system]: system
[ordinary_physical_object]: ordinary_physical_object
[class_of_system_component]: class_of_system_component
[biological_system_component]: biological_system_component
[functional_system_component]: functional_system_component
[organization_component]: organization_component
