---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#class_of_class_of_spatio_temporal_extent
name: Class_of_Class_of_Spatio-Temporal Extent
description: A [[class_of_class]] that is [[class_of_spatio_temporal_extent]] or any of its subsets.
supertypes:
  - "[[class_of_class]]"
subtypes:
  - "[[class_of_physical_property]]"
category: class
aliases:
  - Class of Class of Spatio-Temporal Extent
tags:
  - Class
---

# Class of Class of Spatio-Temporal Extent

> A [`class_of_class`][class_of_class] that is [`class_of_spatio_temporal_extent`][class_of_spatio_temporal_extent] or any of its subsets.

## Subtypes

- [`class_of_physical_property`][class_of_physical_property]

## EXPRESS Specification

![Diagram 4](diagrams/diagram_04.png)

### Schema

```
ENTITY class_of_class_of_spatio_temporal_extent
  SUBTYPE OF(class_of_class);
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY class_of_class_of_spatio_temporal_extent;
  ENTITY thing;
    member__of     : OPTIONAL SET [1:?] OF class;
  ENTITY abstract_object;
  ENTITY class;
    member_of      : OPTIONAL SET [1:?] OF class_of_class;
    has_superclass : OPTIONAL SET [1:?] OF class;
  ENTITY class_of_abstract_object;
  ENTITY class_of_class;
  ENTITY class_of_class_of_spatio_temporal_extent;
END_ENTITY;
```

  </p>
</details>

[class_of_class]: class_of_class
[class_of_spatio_temporal_extent]: class_of_spatio_temporal_extent
[class_of_physical_property]: class_of_physical_property
