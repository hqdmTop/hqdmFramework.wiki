---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#physical_property_range
name: physical_property_range
description: A [[class_of_state]] where each member of the set is a member of a [[physical_property]] within the range.
supertypes:
  - "[[class_of_state]]"
subtypes:
  - "[[physical_quantity_range]]"
ranges_over: "[[physical_property]]"
category: class
aliases:
  - Physical Property Range
tags:
  - Class
---

# Physical Property Range

> A [`class_of_state`][class_of_state] where each member of the set is a member of a [`physical_property`][physical_property] within the range.

Note: The `physical_property_range` is a supertype of each [`physical_property`][physical_property] in the range.

## Attributes

- `ranges_over`: A `supertype_of` relationship type where the members of each [`physical_property`][physical_property] in the `physical_property_range` are members of the `physical_property_range`.

## Subtypes

- [`physical_quantity_range`][physical_quantity_range]

## EXPRESS Specification

![Diagram 46](diagrams/diagram_46.png)

### Schema

```
ENTITY physical_property_range
  SUBTYPE OF(class_of_state);
    ranges_over : SET [1:?] OF physical_property;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY physical_property_range;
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
  ENTITY physical_property_range;
    ranges_over           : SET [1:?] OF physical_property;
END_ENTITY;
```

  </p>
</details>

[class_of_state]: class_of_state
[physical_property]: physical_property
[physical_quantity_range]: physical_quantity_range
