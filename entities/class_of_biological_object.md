---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#class_of_biological_object
name: class_of_biological_object
description: A [[class_of_state_of_biological_object]] and [[class_of_physical_object]] that is [[biological_object]] or any of its subsets.
supertypes:
  - "[[class_of_physical_object]]"
  - "[[class_of_state_of_biological_object]]"
subtypes:
  - "[[class_of_biological_system_component]]"
  - "[[class_of_ordinary_biological_object]]"
  - "[[kind_of_biological_object]]"
category: class
aliases:
  - Class of Biological Object
tags:
  - Class
---

# Class of Biological Object

> A [`class_of_state_of_biological_object`][class_of_state_of_biological_object] and [`class_of_physical_object`][class_of_physical_object] that is [`biological_object`][biological_object] or any of its subsets.

## Subtypes

- [`class_of_biological_system_component`][class_of_biological_system_component]
- [`class_of_ordinary_biological_object`][class_of_ordinary_biological_object]
- [`kind_of_biological_object`][kind_of_biological_object]

## EXPRESS Specification

![Diagram 20](diagrams/diagram_20.png)

### Schema

```
ENTITY class_of_biological_object
  SUBTYPE OF(class_of_state_of_biological_object, class_of_physical_object);
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY class_of_biological_object;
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
  ENTITY class_of_individual;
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
  ENTITY class_of_physical_object;
  ENTITY class_of_biological_object;
END_ENTITY;
```

  </p>
</details>

[class_of_state_of_biological_object]: class_of_state_of_biological_object
[class_of_physical_object]: class_of_physical_object
[biological_object]: biological_object
[class_of_biological_system_component]: class_of_biological_system_component
[class_of_ordinary_biological_object]: class_of_ordinary_biological_object
[kind_of_biological_object]: kind_of_biological_object
