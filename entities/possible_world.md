---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#possible_world
name: possible_world
description: An [[individual]] that is a complete spatio-temporal history of some possible world.
supertypes:
  - "[[individual]]"
subtypes:
  - "[[plan]]"
member_of: "[[class_of_possible_world]]"
category: state
aliases:
  - Possible World
tags:
  - WholeLifeObject
  - State
---

# Possible World

> An [`individual`][individual] that is a complete spatio-temporal history of some possible world.

## Attributes

- `member_of`: A `member_of` relationship type where a `possible_world` may be a `member_of` one or more [`class_of_possible_world`][class_of_possible_world].

## Subtypes

- [`plan`][plan]

## EXPRESS Specification

![Diagram 11](diagrams/diagram_11.png)

### Schema

```
ENTITY possible_world
  SUBTYPE OF(individual, period_of_time);
    SELF\individual.member_of : OPTIONAL SET [1:?] OF class_of_possible_world;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY possible_world;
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
    temporal_part_of       : OPTIONAL SET [1:?] OF individual;
  ENTITY individual;
    member_of_kind         : OPTIONAL SET [1:?] OF kind_of_individual;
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
    temporal_part_of       : OPTIONAL SET [1:?] OF individual;
  ENTITY period_of_time;
    temporal_part_of_      : OPTIONAL SET [1:?] OF possible_world;
    member_of              : OPTIONAL SET [1:?] OF class_of_period_of_time;
  ENTITY possible_world;
    member_of              : OPTIONAL SET [1:?] OF class_of_possible_world;
END_ENTITY;
```

  </p>
</details>

[individual]: individual
[class_of_possible_world]: class_of_possible_world
[plan]: plan
