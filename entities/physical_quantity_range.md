---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#physical_quantity_range
name: physical_quantity_range
description: A [[physical_property_range]] that ranges over [[physical_quantity]] values.
supertypes:
  - "[[physical_property_range]]"
upper_bound: "[[physical_quantity]]"
lower_bound: "[[physical_quantity]]"
category: class
aliases:
  - Physical Quantity Range
tags:
  - Class
---

# Physical Quantity Range

> A [`physical_property_range`][physical_property_range] that ranges over [`physical_quantity`][physical_quantity] values.

## Attributes

- `upper_bound`: A `supertype_of` relationship type where each `physical_quantity_range` must have as `upper_bound` exactly one [`physical_quantity`][physical_quantity].
- `lower_bound`: A `supertype_of` relationship type where each `physical_quantity_range` must have as `lower_bound` exactly one [`physical_quantity`][physical_quantity].

## EXPRESS Specification

![Diagram 46](diagrams/diagram_46.png)

### Schema

```
ENTITY physical_quantity_range
  SUBTYPE OF(physical_property_range);
    upper_bound : physical_quantity;
    lower_bound : physical_quantity;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY physical_quantity_range;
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
  ENTITY physical_quantity_range;
    upper_bound           : physical_quantity;
    lower_bound           : physical_quantity;
END_ENTITY;
```

  </p>
</details>

[physical_property_range]: physical_property_range
[physical_quantity]: physical_quantity
