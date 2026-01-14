---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#class_of_physical_quantity
name: class_of_physical_quantity
description: A [[class_of_physical_property]] that is [[physical_quantity]] or any of its subsets.
supertypes:
  - "[[class_of_physical_property]]"
subtypes:
  - "[[kind_of_physical_quantity]]"
category: class
aliases:
  - Class of Physical Quantity
tags:
  - Class
---

# Class of Physical Quantity

> A [`class_of_physical_property`][class_of_physical_property] that is [`physical_quantity`][physical_quantity] or any of its subsets.

## Subtypes

- [`kind_of_physical_quantity`][kind_of_physical_quantity]

## EXPRESS Specification

![Diagram 12](diagrams/diagram_12.png)

### Schema

```
ENTITY class_of_physical_quantity
  SUBTYPE OF(class_of_physical_property);
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY class_of_physical_quantity;
  ENTITY thing;
    member__of     : OPTIONAL SET [1:?] OF class;
  ENTITY abstract_object;
  ENTITY class;
    member_of      : OPTIONAL SET [1:?] OF class_of_class;
    has_superclass : OPTIONAL SET [1:?] OF class;
  ENTITY class_of_abstract_object;
  ENTITY class_of_class;
  ENTITY class_of_class_of_spatio_temporal_extent;
  ENTITY class_of_physical_property;
  ENTITY class_of_physical_quantity;
END_ENTITY;
```

  </p>
</details>

[class_of_physical_property]: class_of_physical_property
[physical_quantity]: physical_quantity
[kind_of_physical_quantity]: kind_of_physical_quantity
