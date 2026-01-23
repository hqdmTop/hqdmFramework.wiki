---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#amount_of_money
name: amount_of_money
description: A [[state_of_amount_of_money]], that is also a [[socially_constructed_object]], and a [[physical_object]] that is intended and accepted for use as a means of exchange.
supertypes:
  - "[[physical_object]]"
  - "[[socially_constructed_object]]"
  - "[[state_of_amount_of_money]]"
member_of: "[[class_of_amount_of_money]]"
member_of_currency: "[[currency]]"
category: state
aliases:
  - Amount of Money
tags:
  - State
  - WholeLifeObject
---

# Amount of Money

> A [`state_of_amount_of_money`][state_of_amount_of_money], that is also a [`socially_constructed_object`][socially_constructed_object], and a [`physical_object`][physical_object] that is intended and accepted for use as a means of exchange.

## Attributes

- `member_of`: A `member_of` relationship type where an `amount_of_money` may be a `member_of` one or more [`class_of_amount_of_money`][class_of_amount_of_money].
- `member_of_currency`: A `member_of` relationship type where an `amount_of_money` may be a `member_of` exactly one [`currency`][currency].

## EXPRESS Specification

![Diagram 34](diagrams/diagram_34.png)

### Schema

```
ENTITY amount_of_money
  SUBTYPE OF(state_of_amount_of_money, socially_constructed_object, physical_object);
    SELF\state_of_amount_of_money.member_of : OPTIONAL SET [1:?] OF class_of_amount_of_money;
    member_of_currency                      : OPTIONAL SET [1:1] OF currency;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY amount_of_money;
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
  ENTITY socially_constructed_object;
    member_of              : OPTIONAL SET [1:?] OF class_of_socially_constructed_object;
    member_of_kind         : OPTIONAL SET [1:?] OF kind_of_socially_constructed_object;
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
  ENTITY state_of_physical_object;
    temporal_part_of       : OPTIONAL SET [1:?] OF physical_object;
    member_of              : OPTIONAL SET [1:?] OF class_of_state_of_physical_object;
  ENTITY physical_object;
    member_of              : OPTIONAL SET [1:?] OF class_of_physical_object;
    member_of_kind         : OPTIONAL SET [1:?] OF kind_of_physical_object;
  ENTITY amount_of_money;
    member_of              : OPTIONAL SET [1:?] OF class_of_amount_of_money;
    member_of_currency     : OPTIONAL SET [1:1] OF currency;
END_ENTITY;
```

  </p>
</details>

[state_of_amount_of_money]: state_of_amount_of_money
[socially_constructed_object]: socially_constructed_object
[physical_object]: physical_object
[class_of_amount_of_money]: class_of_amount_of_money
[currency]: currency
