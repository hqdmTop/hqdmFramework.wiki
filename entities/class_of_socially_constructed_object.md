---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#class_of_socially_constructed_object
name: class_of_socially_constructed_object
description: A [[class_of_intentionally_constructed_object]] that is [[socially_constructed_object]] or any of its subsets.
supertypes:
  - "[[class_of_intentionally_constructed_object]]"
  - "[[class_of_state_of_socially_constructed_object]]"
subtypes:
  - "[[class_of_amount_of_money]]"
  - "[[class_of_organization_component]]"
  - "[[class_of_organization]]"
  - "[[class_of_sign]]"
  - "[[class_of_socially_constructed_activity]]"
  - "[[kind_of_socially_constructed_object]]"
category: class
aliases:
  - Class of Socially Constructed Object
tags:
  - Class
---

# Class of Socially Constructed Object

> A [`class_of_intentionally_constructed_object`][class_of_intentionally_constructed_object] that is [`socially_constructed_object`][socially_constructed_object] or any of its subsets.

## Subtypes

- [`class_of_amount_of_money`][class_of_amount_of_money]
- [`class_of_organization`][class_of_organization]
- [`class_of_organization_component`][class_of_organization_component]
- [`class_of_sign`][class_of_sign]
- [`class_of_socially_constructed_activity`][class_of_socially_constructed_activity]
- [`kind_of_socially_constructed_object`][kind_of_socially_constructed_object]

## EXPRESS Specification

![Diagram 29](diagrams/diagram_29.png)

### Schema

```
ENTITY class_of_socially_constructed_object
  SUBTYPE OF(class_of_intentionally_constructed_object, class_of_state_of_socially_constructed_object);
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY class_of_socially_constructed_object;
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
  ENTITY class_of_state_of_intentionally_constructed_object;
  ENTITY class_of_intentionally_constructed_object;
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
  ENTITY class_of_state_of_intentionally_constructed_object;
  ENTITY class_of_state_of_socially_constructed_object;
  ENTITY class_of_socially_constructed_object;
END_ENTITY;
```

  </p>
</details>

[class_of_intentionally_constructed_object]: class_of_intentionally_constructed_object
[socially_constructed_object]: socially_constructed_object
[class_of_amount_of_money]: class_of_amount_of_money
[class_of_organization]: class_of_organization
[class_of_organization_component]: class_of_organization_component
[class_of_sign]: class_of_sign
[class_of_socially_constructed_activity]: class_of_socially_constructed_activity
[kind_of_socially_constructed_object]: kind_of_socially_constructed_object
