---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#state_of_amount_of_money
name: state_of_amount_of_money
description: A [[socially_constructed_object]] that is also a [[state_of_physical_object]] that is a `temporal_part_of` an [[amount_of_money]].
supertypes:
  - "[[state_of_physical_object]]"
  - "[[state_of_socially_constructed_object]]"
subtypes:
  - "[[amount_of_money]]"
  - "[[money_asset]]"
temporal_part_of: "[[amount_of_money]]"
member_of: "[[class_of_state_of_amount_of_money]]"
category: state
aliases:
  - State of Amount of Money
tags:
  - State
---

# State of Amount of Money

> A [`socially_constructed_object`][socially_constructed_object] that is also a [`state_of_physical_object`][state_of_physical_object] that is a `temporal_part_of` an [`amount_of_money`][amount_of_money]

## Attributes

- `temporal_part_of`: A `temporal_part_of` relationship type where a `state_of_amount_of_money` may be a `temporal_part_of` one or more [`amount_of_money`][amount_of_money].
- `member_of`: A `member_of` relationship type where a `state_of_amount_of_money` may be a `member_of` one or more [`class_of_state_of_amount_of_money`][class_of_state_of_amount_of_money].

## Subtypes

- [`amount_of_money`][amount_of_money]
- [`money_asset`][money_asset]

## EXPRESS Specification

![Diagram 34](diagrams/diagram_34.png)

### Schema

```
ENTITY state_of_amount_of_money
  SUBTYPE OF(state_of_socially_constructed_object, state_of_physical_object);
    SELF\state_of_socially_constructed_object.temporal_part_of : OPTIONAL SET [1:1] OF amount_of_money;
    SELF\state_of_socially_constructed_object.member_of        : OPTIONAL SET [1:?] OF class_of_state_of_amount_of_money;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY state_of_amount_of_money;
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
  ENTITY state_of_socially_constructed_object;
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
    temporal_part_of       : OPTIONAL SET [1:?] OF physical_object;
    member_of              : OPTIONAL SET [1:?] OF class_of_state_of_physical_object;
  ENTITY state_of_amount_of_money;
    temporal_part_of       : OPTIONAL SET [1:1] OF amount_of_money;
    member_of              : OPTIONAL SET [1:?] OF class_of_state_of_amount_of_money;
END_ENTITY;
```

  </p>
</details>

[socially_constructed_object]: socially_constructed_object
[state_of_physical_object]: state_of_physical_object
[amount_of_money]: amount_of_money
[class_of_state_of_amount_of_money]: class_of_state_of_amount_of_money
[money_asset]: money_asset
