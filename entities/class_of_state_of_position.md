---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#class_of_state_of_position
name: class_of_state_of_position
description: A [[class_of_state_of_organization_component]] that is [[state_of_position]] and any of its subsets.
supertypes:
  - "[[class_of_state_of_organization_component]]"
subtypes:
  - "[[class_of_person_in_position]]"
  - "[[class_of_position]]"
category: class
aliases:
  - Class of State of Position
tags:
  - Class
---

# Class of State of Position

> A [`class_of_state_of_organization_component`][class_of_state_of_organization_component] that is [`state_of_position`][state_of_position] and any of its subsets.

## Subtypes

- [`class_of_person_in_position`][class_of_person_in_position]
- [`class_of_position`][class_of_position]

## EXPRESS Specification

![Diagram 33](diagrams/diagram_33.png)

### Schema

```
ENTITY class_of_state_of_position
  SUBTYPE OF(class_of_state_of_organization_component);
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY class_of_state_of_position;
  ENTITY thing;
    member__of            : OPTIONAL SET [1:?] OF class;
  ENTITY abstract_object;
  ENTITY class;
    member_of             : OPTIONAL SET [1:?] OF class_of_class;
    has_superclass        : OPTIONAL SET [1:?] OF class;
  ENTITY class_of_spatio_temporal_extent;
    member_of_            : OPTIONAL SET [1:?] OF class_of_class_of_spatio_temporal_extent;
    part__of_by_class     : OPTIONAL SET [1:?] OF class_of_spatio_temporal_extent;
  INVERSE
    consists__of_by_class : SET [1:?] OF class_of_spatio_temporal_extent FOR part__of_by_class;
  ENTITY class_of_state;
  ENTITY class_of_state_of_physical_object;
  ENTITY class_of_state_of_system_component;
  ENTITY thing;
    member__of            : OPTIONAL SET [1:?] OF class;
  ENTITY abstract_object;
  ENTITY class;
    member_of             : OPTIONAL SET [1:?] OF class_of_class;
    has_superclass        : OPTIONAL SET [1:?] OF class;
  ENTITY class_of_spatio_temporal_extent;
    member_of_            : OPTIONAL SET [1:?] OF class_of_class_of_spatio_temporal_extent;
    part__of_by_class     : OPTIONAL SET [1:?] OF class_of_spatio_temporal_extent;
  INVERSE
    consists__of_by_class : SET [1:?] OF class_of_spatio_temporal_extent FOR part__of_by_class;
  ENTITY class_of_state;
  ENTITY class_of_state_of_intentionally_constructed_object;
  ENTITY class_of_state_of_socially_constructed_object;
  ENTITY class_of_state_of_organization_component;
  ENTITY class_of_state_of_position;
END_ENTITY;
```

  </p>
</details>

[class_of_state_of_organization_component]: class_of_state_of_organization_component
[state_of_position]: state_of_position
[class_of_person_in_position]: class_of_person_in_position
[class_of_position]: class_of_position
