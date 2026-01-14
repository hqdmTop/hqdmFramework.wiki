---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#state_of_ordinary_functional_object
name: state_of_ordinary_functional_object
description: Any [[state_of_functional_object]] that is also a [[state_of_ordinary_physical_object]].
supertypes:
  - "[[state_of_functional_object]]"
  - "[[state_of_ordinary_physical_object]]"
subtypes:
  - "[[installed_functional_system_component]]"
  - "[[ordinary_functional_object]]"
  - "[[state_of_functional_system]]"
  - "[[state_of_sales_product_instance]]"
temporal_part_of: "[[ordinary_functional_object]]"
member_of: "[[class_of_state_of_ordinary_functional_object]]"
category: state
aliases:
  - State of Ordinary Functional Object
tags:
  - State
---

# State of Ordinary Functional Object

> Any [`state_of_functional_object`][state_of_functional_object] that is also a [`state_of_ordinary_physical_object`][state_of_ordinary_physical_object].

## Attributes

- `temporal_part_of`: A `temporal_part_of` relationship type where a `state_of_ordinary_functional_object` may be a temporal part of one or more [`ordinary_functional_object`][ordinary_functional_object].
- `member_of`: A `member_of` relationship type where a `state_of_ordinary_functional_object` may be a `member_of` one or more [`class_of_state_of_ordinary_functional_object`][class_of_state_of_ordinary_functional_object].

## Subtypes

- [`installed_functional_system_component`][installed_functional_system_component]
- [`ordinary_functional_object`][ordinary_functional_object]
- [`state_of_functional_system`][state_of_functional_system]
- [`state_of_sales_product_instance`][state_of_sales_product_instance]

## EXPRESS Specification

![Diagram 27](diagrams/diagram_27.png)

### Schema

```
ENTITY state_of_ordinary_functional_object
  SUBTYPE OF(state_of_functional_object, state_of_ordinary_physical_object);
    SELF\state_of_functional_object.temporal_part_of : OPTIONAL SET [1:?] OF ordinary_functional_object;
    SELF\state_of_functional_object.member_of        : OPTIONAL SET [1:?] OF class_of_state_of_ordinary_functional_object;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY state_of_ordinary_functional_object;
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
    temporal_part_of       : OPTIONAL SET [1:?] OF ordinary_functional_object;
    member_of              : OPTIONAL SET [1:?] OF class_of_state_of_ordinary_functional_object;
END_ENTITY;
```

  </p>
</details>

[state_of_functional_object]: state_of_functional_object
[state_of_ordinary_physical_object]: state_of_ordinary_physical_object
[ordinary_functional_object]: ordinary_functional_object
[class_of_state_of_ordinary_functional_object]: class_of_state_of_ordinary_functional_object
[installed_functional_system_component]: installed_functional_system_component
[state_of_functional_system]: state_of_functional_system
[state_of_sales_product_instance]: state_of_sales_product_instance
