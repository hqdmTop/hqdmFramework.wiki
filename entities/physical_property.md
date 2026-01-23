---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#physical_property
name: physical_property
description: A [[class_of_state]] that is some characteristic that is the same for each state that possesses it (is a `member_of` it).
supertypes:
  - "[[class_of_state]]"
subtypes:
  - "[[physical_quantity]]"
member_of: "[[class_of_physical_property]]"
member_of_kind: "[[kind_of_physical_property]]"
category: class
aliases:
  - Physical Property
tags:
  - Class
---

# Physical Property

> A [`class_of_state`][class_of_state] that is some characteristic that is the same for each state that possesses it (is a `member_of` it).

Example: The color red is a `physical_property`.

## Attributes

- `member_of`: A `member_of` relationship type where a `physical_property` may be a `member_of` one or more [`class_of_physical_property`][class_of_physical_property].
- `member_of_kind`: A `member_of` relationship type where a `physical_property` is a `member_of` exactly one [`kind_of_physical_property`][kind_of_physical_property].

## Subtypes

- [`physical_quantity`][physical_quantity]

## EXPRESS Specification

![Diagram 12](diagrams/diagram_12.png)

### Schema

```
ENTITY physical_property
  SUBTYPE OF(class_of_state);
    SELF\class.member_of : OPTIONAL SET [1:?] OF class_of_physical_property;
    member_of_kind       : kind_of_physical_property;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY physical_property;
  ENTITY thing;
    member__of            : OPTIONAL SET [1:?] OF class;
  ENTITY abstract_object;
  ENTITY class;
    has_superclass        : OPTIONAL SET [1:?] OF class;
  ENTITY class_of_spatio_temporal_extent;
    member_of_            : OPTIONAL SET [1:?] OF class_of_class_of_spatio_temporal_extent;
    part__of_by_class     : OPTIONAL SET [1:?] OF class_of_spatio_temporal_extent;
  INVERSE
    consists__of_by_class : SET [1:?] OF class_of_spatio_temporal_extent FOR part__of_by_class;
  ENTITY class_of_state;
  ENTITY physical_property;
    member_of             : OPTIONAL SET [1:?] OF class_of_physical_property;
    member_of_kind        : kind_of_physical_property;
END_ENTITY;
```

  </p>
</details>

[class_of_state]: class_of_state
[class_of_physical_property]: class_of_physical_property
[kind_of_physical_property]: kind_of_physical_property
[physical_quantity]: physical_quantity
