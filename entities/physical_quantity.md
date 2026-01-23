---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#physical_quantity
name: physical_quantity
description: A [[physical_property]] that is a measurable quantity of a [[kind_of_physical_quantity]].
supertypes:
  - "[[physical_property]]"
member_of: "[[class_of_physical_quantity]]"
member_of_kind: "[[kind_of_physical_quantity]]"
category: class
aliases:
  - Physical Quantity
tags:
  - Class
---

# Physical Quantity

> A [`physical_property`][physical_property] that is a measurable quantity of a [`kind_of_physical_quantity`][kind_of_physical_quantity].

Example: The degree of hotness known as 20 Celsius is a `physical_quantity`.

## Attributes

- `member_of`: A `member_of` relationship type where a `physical_quantity` may be a `member_of` one or more [`class_of_physical_quantity`][class_of_physical_quantity].
- `member_of_kind`: A `member_of` relationship type where a `physical_quantity` is a `member_of` exactly one [`kind_of_physical_quantity`][kind_of_physical_quantity].

## EXPRESS Specification

![Diagram 12](diagrams/diagram_12.png)

### Schema

```
ENTITY physical_quantity
  SUBTYPE OF(physical_property);
    SELF\physical_property.member_of      : OPTIONAL SET [1:?] OF class_of_physical_quantity;
    SELF\physical_property.member_of_kind : kind_of_physical_quantity;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY physical_quantity;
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
  ENTITY physical_quantity;
    member_of             : OPTIONAL SET [1:?] OF class_of_physical_quantity;
    member_of_kind        : kind_of_physical_quantity;
END_ENTITY;
```

  </p>
</details>

[physical_property]: physical_property
[kind_of_physical_quantity]: kind_of_physical_quantity
[class_of_physical_quantity]: class_of_physical_quantity
