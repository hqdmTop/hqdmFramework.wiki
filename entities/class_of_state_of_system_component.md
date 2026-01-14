---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#class_of_state_of_system_component
name: class_of_state_of_system_component
description: A [[class_of_state_of_physical_object]] that is [[state_of_system_component]] or any of its subsets.
supertypes:
  - "[[class_of_state_of_physical_object]]"
subtypes:
  - "[[class_of_installed_functional_system_component]]"
  - "[[class_of_installed_object]]"
  - "[[class_of_state_of_biological_system_component]]"
  - "[[class_of_state_of_organization_component]]"
  - "[[class_of_system_component]]"
category: class
aliases:
  - Class of State of System Component
tags:
  - Class
---

# Class of State of System Component

> A [`class_of_state_of_physical_object`][class_of_state_of_physical_object] that is [`state_of_system_component`][state_of_system_component] or any of its subsets.

## Subtypes

- [`class_of_installed_object`][class_of_installed_object]
- [`class_of_state_of_biological_system_component`][class_of_state_of_biological_system_component]
- [`class_of_state_of_functional_system_component`][class_of_state_of_functional_system_component]
- [`class_of_state_of_organization_component`][class_of_state_of_organization_component]
- [`class_of_system_component`][class_of_system_component]

## EXPRESS Specification

![Diagram 18](diagrams/diagram_18.png)

### Schema

```
ENTITY class_of_state_of_system_component
  SUBTYPE OF(class_of_state_of_physical_object);
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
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
  ENTITY class_of_state_of_physical_object;
  ENTITY class_of_state_of_system_component;
END_ENTITY;
```

  </p>
</details>

[class_of_state_of_physical_object]: class_of_state_of_physical_object
[state_of_system_component]: state_of_system_component
[class_of_installed_object]: class_of_installed_object
[class_of_state_of_biological_system_component]: class_of_state_of_biological_system_component
[class_of_state_of_functional_system_component]: class_of_state_of_functional_system_component
[class_of_state_of_organization_component]: class_of_state_of_organization_component
[class_of_system_component]: class_of_system_component
