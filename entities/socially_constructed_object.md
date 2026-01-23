---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#socially_constructed_object
name: socially_constructed_object
description: An [[intentionally_constructed_object]] that is necessarily constructed by agreement or at least acquiescence of many people.
supertypes:
  - "[[intentionally_constructed_object]]"
  - "[[state_of_socially_constructed_object]]"
subtypes:
  - "[[amount_of_money]]"
  - "[[organization_component]]"
  - "[[organization]]"
  - "[[sign]]"
  - "[[socially_constructed_activity]]"
member_of: "[[class_of_socially_constructed_object]]"
member_of_kind: "[[kind_of_socially_constructed_object]]"
category: state
aliases:
  - Socially Constructed Object
tags:
  - State
  - WholeLifeObject
---

# Socially Constructed Object

> An [`intentionally_constructed_object`][intentionally_constructed_object] that is necessarily constructed by agreement or at least acquiescence of many people.

## Attributes

- `member_of`: A `member_of` relationship type where a `socially_constructed_object` may be a member_of one or more [`class_of_socially_constructed_object`][class_of_socially_constructed_object].
- `member_of_kind`: A `member_of_kind` where a `socially_constructed_object` may be a `member_of` one or more [`kind_of_socially_constructed_object`][kind_of_socially_constructed_object].

## Subtypes

- [`amount_of_money`][amount_of_money]
- [`organization`][organization]
- [`organization_component`][organization_component]
- [`sign`][sign]
- [`socially_constructed_activity`][socially_constructed_activity]

## EXPRESS Specification

![Diagram 29](diagrams/diagram_29.png)

### Schema

```
ENTITY socially_constructed_object
  SUBTYPE OF(intentionally_constructed_object, state_of_socially_constructed_object);
    SELF\intentionally_constructed_object.member_of      : OPTIONAL SET [1:?] OF class_of_socially_constructed_object;
    SELF\intentionally_constructed_object.member_of_kind : OPTIONAL SET [1:?] OF kind_of_socially_constructed_object;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY socially_constructed_object;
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
  ENTITY individual;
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
  ENTITY intentionally_constructed_object;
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
  ENTITY socially_constructed_object;
    member_of              : OPTIONAL SET [1:?] OF class_of_socially_constructed_object;
    member_of_kind         : OPTIONAL SET [1:?] OF kind_of_socially_constructed_object;
END_ENTITY;
```

  </p>
</details>

[intentionally_constructed_object]: intentionally_constructed_object
[class_of_socially_constructed_object]: class_of_socially_constructed_object
[kind_of_socially_constructed_object]: kind_of_socially_constructed_object
[amount_of_money]: amount_of_money
[organization]: organization
[organization_component]: organization_component
[sign]: sign
[socially_constructed_activity]: socially_constructed_activity
