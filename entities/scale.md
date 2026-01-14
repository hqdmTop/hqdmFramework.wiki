---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#scale
name: scale
description: A `scale` is a function from [[kind_of_physical_quantity]] to the real numbers.
supertypes:
  - "[[function_]]"
unit: "[[unit_of_measure]]"
domain: "[[kind_of_physical_quantity]]"
category: entity
aliases:
  - Scale
---

# Scale

> A `scale` is a [`function_`][function_] from [`kind_of_physical_quantity`][kind_of_physical_quantity] to the real numbers.

Example: the Celsius scale is a mapping from temperature to real number.

## Attributes

- `unit`: A scale may have at most one [`unit_of_measure`][unit_of_measure].
  - Note 1: A [`unit_of_measure`][unit_of_measure] may apply to more than one `scale`.
  - Note 2: A `scale` may not have a [`unit_of_measure`][unit_of_measure]. To have a [`unit_of_measure`][unit_of_measure] the points on the scale must be evenly placed so that adding one means the same thing. This is not true for some scales such as Rockwell Hardness where the points on the scale are an arbitrary distance apart. A scale will also not have a [`unit_of_measure`][unit_of_measure] when it is a dimensionless scale.
- `domain`: A `scale` has exactly one [`kind_of_physical_quantity`][kind_of_physical_quantity] as its domain.

## EXPRESS Specification

![Diagram 12](diagrams/diagram_12.png)

### Schema

```
ENTITY scale
  SUBTYPE OF(function_);
    unit   : OPTIONAL unit_of_measure;
    domain : kind_of_physical_quantity;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY scale;
  ENTITY thing;
    member__of : OPTIONAL SET [1:?] OF class;
  ENTITY abstract_object;
  ENTITY relationship;
    member_of  : OPTIONAL SET [1:?] OF class_of_relationship;
  ENTITY function_;
  ENTITY scale;
    unit       : OPTIONAL unit_of_measure;
    domain     : kind_of_physical_quantity;
END_ENTITY;
```

  </p>
</details>

[kind_of_physical_quantity]: kind_of_physical_quantity
[unit_of_measure]: unit_of_measure
[function_]: function_
