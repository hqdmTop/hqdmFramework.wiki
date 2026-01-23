---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#money_asset
name: money_asset
description: An [[asset]] that is a [[state_of_amount_of_money]].
supertypes:
  - "[[asset]]"
  - "[[state_of_amount_of_money]]"
category: state
aliases:
  - Money Asset
tags:
  - State
---

# Money Asset

> An [`asset`][asset] that is a [`state_of_amount_of_money`][state_of_amount_of_money].

## EXPRESS Specification

![Diagram 36](diagrams/diagram_36.png)

### Schema

```
ENTITY money_asset
  SUBTYPE OF(asset, state_of_amount_of_money);
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY money_asset;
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
  ENTITY participant;
    member_of              : OPTIONAL SET [1:?] OF class_of_participant;
    member_of_kind         : SET [1:?] OF role;
  ENTITY asset;
    participant_in         : SET [1:1] OF ownership;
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
  ENTITY state_of_amount_of_money;
    temporal_part_of       : OPTIONAL SET [1:1] OF amount_of_money;
    member_of              : OPTIONAL SET [1:?] OF class_of_state_of_amount_of_money;
  ENTITY money_asset;
END_ENTITY;
```

  </p>
</details>

[asset]: asset
[state_of_amount_of_money]: state_of_amount_of_money
