---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#state_of_socially_constructed_object
name: state_of_socially_constructed_object
description: A [[state_of_intentionally_constructed_object]] that is a [[socially_constructed_object]] or a `temporal_part_of` a [[socially_constructed_object]].
supertypes:
  - "[[state_of_intentionally_constructed_object]]"
subtypes:
  - "[[socially_constructed_object]]"
  - "[[state_of_amount_of_money]]"
  - "[[state_of_organization_component]]"
  - "[[state_of_organization]]"
  - "[[state_of_sign]]"
  - "[[state_of_socially_constructed_activity]]"
temporal_part_of: "[[socially_constructed_object]]"
member_of: "[[class_of_state_of_socially_constructed_object]]"
category: state
aliases:
  - State of Socially Constructed Object
tags:
  - State
---

# State of Socially Constructed Object

> A [`state_of_intentionally_constructed_object`][state_of_intentionally_constructed_object] that is a [`socially_constructed_object`][socially_constructed_object] or a `temporal_part_of` a [`socially_constructed_object`][socially_constructed_object].

## Attributes

- `member_of`: A `member_of` relationship type where a `state_of_socially_constructed_object` may be a `member_of` one or more [`class_of_state_of_socially_constructed_object`][class_of_state_of_socially_constructed_object].
- `temporal_part_of`: A `temporal_part_of` relationship type where a `state_of_socially_constructed_object` may be a `temporal_part_of` one or more [`socially_constructed_object`][socially_constructed_object].

## Subtypes

- [`socially_constructed_object`][socially_constructed_object]
- [`state_of_amount_of_money`][state_of_amount_of_money]
- [`state_of_organization`][state_of_organization]
- [`state_of_organization_component`][state_of_organization_component]
- [`state_of_sign`][state_of_sign]
- [`state_of_socially_constructed_activity`][state_of_socially_constructed_activity]

## EXPRESS Specification

![Diagram 29](diagrams/diagram_29.png)

### Schema

```
ENTITY state_of_socially_constructed_object
  SUBTYPE OF(state_of_intentionally_constructed_object);
    SELF\state_of_intentionally_constructed_object.member_of : OPTIONAL SET [1:?] OF class_of_state_of_socially_constructed_object;
    SELF\state_of_intentionally_constructed_object.temporal_part_of       : OPTIONAL SET [1:?] OF socially_constructed_object;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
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
  ENTITY state_of_intentionally_constructed_object;
  ENTITY state_of_socially_constructed_object;
    member_of              : OPTIONAL SET [1:?] OF class_of_state_of_socially_constructed_object;
    temporal_part_of       : OPTIONAL SET [1:?] OF socially_constructed_object;
END_ENTITY;
```

  </p>
</details>

[state_of_intentionally_constructed_object]: state_of_intentionally_constructed_object
[socially_constructed_object]: socially_constructed_object
[class_of_state_of_socially_constructed_object]: class_of_state_of_socially_constructed_object
[state_of_amount_of_money]: state_of_amount_of_money
[state_of_organization]: state_of_organization
[state_of_organization_component]: state_of_organization_component
[state_of_sign]: state_of_sign
[state_of_socially_constructed_activity]: state_of_socially_constructed_activity
