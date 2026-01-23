---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#kind_of_physical_object
name: kind_of_physical_object
description: A [[class_of_physical_object]] that is also a [[kind_of_individual]] where each [[physical_object]] has members that are of the same kind.
supertypes:
  - "[[class_of_physical_object]]"
  - "[[kind_of_individual]]"
subtypes:
  - "[[kind_of_biological_object]]"
  - "[[kind_of_functional_object]]"
  - "[[kind_of_ordinary_physical_object]]"
  - "[[kind_of_system_component]]"
category: kind
aliases:
  - Kind of Physical Object
tags:
  - Class
  - Kind
---

# Kind of Physical Object

> A [`class_of_physical_object`][class_of_physical_object] that is also a [`kind_of_individual`][kind_of_individual] where each [`physical_object`][physical_object] has members that are of the same kind.

## Subtypes

- [`kind_of_biological_object`][kind_of_biological_object]
- [`kind_of_functional_object`][kind_of_functional_object]
- [`kind_of_ordinary_physical_object`][kind_of_ordinary_physical_object]
- [`kind_of_system_component`][kind_of_system_component]

## EXPRESS Specification

![Diagram 9](diagrams/diagram_09.png)

### Schema

```
ENTITY kind_of_physical_object
  SUBTYPE OF(class_of_physical_object, kind_of_individual);
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY kind_of_physical_object;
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
  ENTITY kind_of_individual;
  ENTITY kind_of_physical_object;
END_ENTITY;
```

  </p>
</details>

[class_of_physical_object]: class_of_physical_object
[kind_of_individual]: kind_of_individual
[physical_object]: physical_object
[kind_of_biological_object]: kind_of_biological_object
[kind_of_functional_object]: kind_of_functional_object
[kind_of_ordinary_physical_object]: kind_of_ordinary_physical_object
[kind_of_system_component]: kind_of_system_component
