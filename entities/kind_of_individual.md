---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#kind_of_individual
name: kind_of_individual
description: A [[class_of_individual]] where all the members possess attributes in common.
supertypes:
  - "[[class_of_individual]]"
subtypes:
  - "[[kind_of_activity]]"
  - "[[kind_of_association]]"
  - "[[kind_of_intentionally_constructed_object]]"
  - "[[kind_of_physical_object]]"
category: kind
aliases:
  - Kind of Individual
tags:
  - Class
  - Kind
---

# Kind of Individual

> A [`class_of_individual`][class_of_individual] where all the members possess attributes in common.

## Subtypes

- [`kind_of_activity`][kind_of_activity]
- [`kind_of_association`][kind_of_association]
- [`kind_of_intentionally_constructed_object`][kind_of_intentionally_constructed_object]
- [`kind_of_physical_object`][kind_of_physical_object]

## EXPRESS Specification

![Diagram 9](diagrams/diagram_09.png)

### Schema

```
ENTITY kind_of_individual
  SUBTYPE OF(class_of_individual);
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY kind_of_individual;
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
END_ENTITY;
```

  </p>
</details>

[class_of_individual]: class_of_individual
[kind_of_intentionally_constructed_object]: kind_of_intentionally_constructed_object
[kind_of_physical_object]: kind_of_physical_object
[kind_of_activity]: kind_of_activity
[kind_of_association]: kind_of_association
