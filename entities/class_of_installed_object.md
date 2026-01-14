---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#class_of_installed_object
name: class_of_installed_object
description: A [[class_of_state_of_system_component]] that is also a [[class_of_state_of_ordinary_physical_object]] that is [[installed_object]] or any of its subsets.
supertypes:
  - "[[class_of_state_of_ordinary_physical_object]]"
  - "[[class_of_state_of_system_component]]"
subtypes:
  - "[[class_of_in_place_biological_component]]"
  - "[[class_of_installed_functional_system_component]]"
  - "[[class_of_person_in_position]]"
category: class
aliases:
  - Class of Installed Object
tags:
  - Class
---

# Class of Installed Object

> A [`class_of_state_of_system_component`][class_of_state_of_system_component] that is also a [`class_of_state_of_ordinary_physical_object`][class_of_state_of_ordinary_physical_object] that is [`installed_object`][installed_object] or any of its subsets.

## Subtypes

- [`class_of_in_place_biological_component`][class_of_in_place_biological_component]
- [`class_of_installed_functional_system_component`][class_of_installed_functional_system_component]
- [`class_of_person_in_position`][class_of_person_in_position]

## EXPRESS Specification

![Diagram 19](diagrams/diagram_19.png)

### Schema

```
ENTITY class_of_installed_object
  SUBTYPE OF(class_of_state_of_system_component, class_of_state_of_ordinary_physical_object);
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY class_of_installed_object;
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
  ENTITY class_of_state_of_physical_object;
  ENTITY class_of_state_of_ordinary_physical_object;
  ENTITY class_of_installed_object;
END_ENTITY;
```

  </p>
</details>

[class_of_state_of_system_component]: class_of_state_of_system_component
[class_of_state_of_ordinary_physical_object]: class_of_state_of_ordinary_physical_object
[installed_object]: installed_object
[class_of_in_place_biological_component]: class_of_in_place_biological_component
[class_of_installed_functional_system_component]: class_of_installed_functional_system_component
[class_of_person_in_position]: class_of_person_in_position
