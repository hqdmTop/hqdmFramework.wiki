---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#kind_of_physical_property
name: kind_of_physical_property
description: A [[class_of_physical_property]] where each `member_of` a [[kind_of_physical_property]] is of the same kind.
supertypes:
  - "[[class_of_physical_property]]"
subtypes:
  - "[[kind_of_physical_quantity]]"
category: kind
aliases:
  - Kind of Physical Property
tags:
  - Class
  - Kind
---

# Kind of Physical Property

> A [`class_of_physical_property`][class_of_physical_property] where each `member_of` a [`kind_of_physical_property`][kind_of_physical_property] is of the same kind.

Example: Color, with members including red, green, and blue.

## Subtypes

- [`kind_of_physical_quantity`][kind_of_physical_quantity]

## EXPRESS Specification

![Diagram 12](diagrams/diagram_12.png)

### Schema

```
ENTITY kind_of_physical_property
  SUBTYPE OF(class_of_physical_property);
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY kind_of_physical_property;
  ENTITY thing;
    member__of            : OPTIONAL SET [1:?] OF class;
  ENTITY abstract_object;
  ENTITY class;
    member_of             : OPTIONAL SET [1:?] OF class_of_class;
    has_superclass        : OPTIONAL SET [1:?] OF class;
  ENTITY class_of_abstract_object;
  ENTITY class_of_class;
  ENTITY class_of_class_of_spatio_temporal_extent;
  ENTITY class_of_physical_property;
  ENTITY kind_of_physical_property;
END_ENTITY;
```

  </p>
</details>

[class_of_physical_property]: class_of_physical_property
[kind_of_physical_property]: kind_of_physical_property
[kind_of_physical_quantity]: kind_of_physical_quantity
