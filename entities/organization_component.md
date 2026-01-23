---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#organization_component
name: organization_component
description: A [[state_of_organization_component]], [[system_component]], and [[socially_constructed_object]] that is a `component_of` an [[organization]] that can be completely replaced without losing its identity.
supertypes:
  - "[[socially_constructed_object]]"
  - "[[state_of_organization_component]]"
  - "[[system_component]]"
subtypes:
  - "[[position]]"
component_of: "[[organization]]"
member_of: "[[class_of_organization_component]]"
member_of_kind: "[[kind_of_organization_component]]"
category: state
aliases:
  - Organization Component
tags:
  - State
  - WholeLifeObject
---

# Organization Component

> A [`state_of_organization_component`][state_of_organization_component], [`system_component`][system_component], and [`socially_constructed_object`][socially_constructed_object] that is a `component_of` an [`organization`][organization] that can be completely replaced without losing its identity.

## Attributes

- `component_of`: A `component_of` relationship type where an `organization_component` is a replaceable component of exactly one [`organization`][organization].
- `member_of`: A `member_of` relationship type where an `organization_component` may be a `member_of` one or more [`class_of_organization_component`][class_of_organization_component].
- `member_of_kind`: A `member_of_kind` relationship type where an `organization_component` may be a `member_of` one or more [`kind_of_organization_component`][kind_of_organization_component].

## Subtypes

- [`position`][position]

## EXPRESS Specification

![Diagram 33](diagrams/diagram_33.png)

### Schema

```
ENTITY organization_component
  SUBTYPE OF(state_of_organization_component, system_component, socially_constructed_object);
    SELF\system_component.component_of             : SET [1:1] OF organization;
    SELF\state_of_organization_component.member_of : OPTIONAL SET [1:?] OF class_of_organization_component;
    SELF\physical_object.member_of_kind            : OPTIONAL SET [1:?] OF kind_of_organization_component;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY organization_component;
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
  ENTITY state_of_system_component;
  ENTITY system_component;
    member_of              : OPTIONAL SET [1:?] OF class_of_system_component;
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
  ENTITY state_of_intentionally_constructed_object;
  ENTITY intentionally_constructed_object;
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
  ENTITY socially_constructed_object;
    member_of              : OPTIONAL SET [1:?] OF class_of_socially_constructed_object;
    member_of_kind         : OPTIONAL SET [1:?] OF kind_of_socially_constructed_object;
  ENTITY organization_component;
    component_of           : SET [1:1] OF organization;
    member_of              : OPTIONAL SET [1:?] OF class_of_organization_component;
    member_of_kind         : OPTIONAL SET [1:?] OF kind_of_organization_component;
END_ENTITY;
```

  </p>
</details>

[state_of_organization_component]: state_of_organization_component
[system_component]: system_component
[socially_constructed_object]: socially_constructed_object
[organization]: organization
[class_of_organization_component]: class_of_organization_component
[kind_of_organization_component]: kind_of_organization_component
[position]: position
