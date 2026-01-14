---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#state_of_sales_product_instance
name: state_of_sales_product_instance
description: A [[state_of_ordinary_functional_object]] that is a [[sales_product_instance]] or a `temporal_part_of` one.
supertypes:
  - "[[state_of_ordinary_functional_object]]"
subtypes:
  - "[[sales_product_instance]]"
temporal_part_of: "[[sales_product_instance]]"
member_of: "[[class_of_state_of_sales_product_instance]]"
category: state
aliases:
  - State of Sales Product Instance
tags:
  - State
---

# State of Sales Product Instance

> A [`state_of_ordinary_functional_object`][state_of_ordinary_functional_object] that is a [`sales_product_instance`][sales_product_instance] or a `temporal_part_of` one.

## Attributes

- `temporal_part_of`: A `temporal_part_of` relationship type where a `state_of_sales_product_instance` may be a `temporal_part_of` one or more [`sales_product_instance`][sales_product_instance].
- `member_of`: A `member_of` relationship type where a `state_of_sales_product_instance` may be a `member_of` one or more [`class_of_state_of_sales_product_instance`][class_of_state_of_sales_product_instance].

## Subtypes

- [`sales_product_instance`][sales_product_instance]

## EXPRESS Specification

![Diagram 43](diagrams/diagram_43.png)

### Schema

```
ENTITY state_of_sales_product_instance
  SUBTYPE OF(state_of_ordinary_functional_object);
    SELF\state_of_ordinary_functional_object.temporal_part_of : OPTIONAL SET [1:?] OF sales_product_instance;
    SELF\state_of_ordinary_functional_object.member_of        : OPTIONAL SET [1:?] OF class_of_state_of_sales_product_instance;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY state_of_sales_product_instance;
  ENTITY thing;
    member__of             : OPTIONAL SET [1:?] OF class;
  ENTITY spatio_temporal_extent;
    part__of               : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    beginning              : OPTIONAL event;
    ending                 : OPTIONAL event;
    part_of_possible_world : SET [1:?] OF possible_world;
    temporal__part_of      : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    aggregated_into        : OPTIONAL SET [1:?] OF spatio_temporal_extent;
  INVERSE
    consists__of           : SET OF spatio_temporal_extent FOR part__of;
  ENTITY state;
  ENTITY state_of_intentionally_constructed_object;
  ENTITY thing;
    member__of             : OPTIONAL SET [1:?] OF class;
  ENTITY spatio_temporal_extent;
    part__of               : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    beginning              : OPTIONAL event;
    ending                 : OPTIONAL event;
    part_of_possible_world : SET [1:?] OF possible_world;
    temporal__part_of      : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    aggregated_into        : OPTIONAL SET [1:?] OF spatio_temporal_extent;
  INVERSE
    consists__of           : SET OF spatio_temporal_extent FOR part__of;
  ENTITY state;
  ENTITY state_of_physical_object;
  ENTITY state_of_functional_object;
  ENTITY thing;
    member__of             : OPTIONAL SET [1:?] OF class;
  ENTITY spatio_temporal_extent;
    part__of               : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    beginning              : OPTIONAL event;
    ending                 : OPTIONAL event;
    part_of_possible_world : SET [1:?] OF possible_world;
    temporal__part_of      : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    aggregated_into        : OPTIONAL SET [1:?] OF spatio_temporal_extent;
  INVERSE
    consists__of           : SET OF spatio_temporal_extent FOR part__of;
  ENTITY state;
  ENTITY state_of_physical_object;
  ENTITY state_of_ordinary_physical_object;
    temporal_part_of       : OPTIONAL SET [1:?] OF ordinary_physical_object;
    member_of              : OPTIONAL SET [1:?] OF class_of_state_of_ordinary_physical_object;
  ENTITY state_of_ordinary_functional_object;
  ENTITY state_of_sales_product_instance;
    temporal_part_of       : OPTIONAL SET [1:?] OF sales_product_instance;
    member_of              : OPTIONAL SET [1:?] OF class_of_state_of_sales_product_instance;
END_ENTITY;
```

  </p>
</details>

[state_of_ordinary_functional_object]: state_of_ordinary_functional_object
[sales_product_instance]: sales_product_instance
[class_of_state_of_sales_product_instance]: class_of_state_of_sales_product_instance
