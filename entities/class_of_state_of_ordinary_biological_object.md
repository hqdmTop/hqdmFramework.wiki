---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#class_of_state_of_ordinary_biological_object
name: class_of_state_of_ordinary_biological_object
description: A [[class_of_state_of_biological_object]] that is also a [[class_of_state_of_ordinary_physical_object]] that is [[state_of_ordinary_biological_object]] or any of its subsets.
supertypes:
  - "[[class_of_state_of_biological_object]]"
  - "[[class_of_state_of_ordinary_physical_object]]"
subtypes:
  - "[[class_of_in_place_biological_component]]"
  - "[[class_of_ordinary_biological_object]]"
  - "[[class_of_state_of_biological_system]]"
category: class
aliases:
  - Class of State of Ordinary Biological Object
tags:
  - Class
---

# Class of State of Ordinary Biological Object

> A [`class_of_state_of_biological_object`][class_of_state_of_biological_object] that is also a [`class_of_state_of_ordinary_physical_object`][class_of_state_of_ordinary_physical_object] that is [`state_of_ordinary_biological_object`][state_of_ordinary_biological_object] or any of its subsets

## Subtypes

- [`class_of_in_place_biological_component`][class_of_in_place_biological_component]
- [`class_of_ordinary_biological_object`][class_of_ordinary_biological_object]
- [`class_of_state_of_biological_system`][class_of_state_of_biological_system]

## EXPRESS Specification

![Diagram 21](diagrams/diagram_21.png)

### Schema

```
ENTITY class_of_state_of_ordinary_biological_object
  SUBTYPE OF(class_of_state_of_biological_object, class_of_state_of_ordinary_physical_object);
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY class_of_state_of_ordinary_biological_object;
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
  ENTITY class_of_state_of_biological_object;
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
  ENTITY class_of_state_of_ordinary_biological_object;
END_ENTITY;
```

  </p>
</details>

[class_of_state_of_biological_object]: class_of_state_of_biological_object
[class_of_state_of_ordinary_physical_object]: class_of_state_of_ordinary_physical_object
[state_of_ordinary_biological_object]: state_of_ordinary_biological_object
[class_of_in_place_biological_component]: class_of_in_place_biological_component
[class_of_ordinary_biological_object]: class_of_ordinary_biological_object
[class_of_state_of_biological_system]: class_of_state_of_biological_system
