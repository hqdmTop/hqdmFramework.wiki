---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#intentionally_constructed_object
name: intentionally_constructed_object
description: An [[individual]] and [[state_of_intentionally_constructed_object]] that is intentionally constructed.
supertypes:
  - "[[individual]]"
  - "[[state_of_intentionally_constructed_object]]"
subtypes:
  - "[[functional_object]]"
  - "[[socially_constructed_object]]"
member_of: "[[class_of_intentionally_constructed_object]]"
member_of_kind: "[[kind_of_intentionally_constructed_object]]"
category: state
aliases:
  - Intentionally Constructed Object
tags:
  - State
  - WholeLifeObject
---

# Intentionally Constructed Object

> An [`individual`][individual] and [`state_of_intentionally_constructed_object`][state_of_intentionally_constructed_object] that is intentionally constructed.

Note: being intentionally constructed means that it is an act of will or agreement that makes it what it is.

## Attributes

- `member_of`: A `member_of` relationship type where an `intentionally_constructed_object` may be a `member_of` one or more [`class_of_intentionally_constructed_object`][class_of_intentionally_constructed_object].
- `member_of_kind`: A `member_of_kind` relationship type where an `intentionally_constructed_object` may be a `member_of` one or more [`kind_of_intentionally_constructed_object`][kind_of_intentionally_constructed_object].

## Subtypes

- [`functional_object`][functional_object]
- [`socially_constructed_object`][socially_constructed_object]

## EXPRESS Specification

![Diagram 25](diagrams/diagram_25.png)

### Schema

```
ENTITY intentionally_constructed_object
  SUBTYPE OF(individual, state_of_intentionally_constructed_object);
    SELF\individual.member_of      : OPTIONAL SET [1:?] OF class_of_intentionally_constructed_object;
    SELF\individual.member_of_kind : OPTIONAL SET [1:?] OF kind_of_intentionally_constructed_object;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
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
    temporal_part_of       : OPTIONAL SET [1:?] OF intentionally_constructed_object;
    member_of              : OPTIONAL SET [1:?] OF class_of_state_of_intentionally_constructed_object;
  ENTITY intentionally_constructed_object;
    member_of              : OPTIONAL SET [1:?] OF class_of_intentionally_constructed_object;
    member_of_kind         : OPTIONAL SET [1:?] OF kind_of_intentionally_constructed_object;
END_ENTITY;
```

  </p>
</details>

[individual]: individual
[state_of_intentionally_constructed_object]: state_of_intentionally_constructed_object
[class_of_intentionally_constructed_object]: class_of_intentionally_constructed_object
[kind_of_intentionally_constructed_object]: kind_of_intentionally_constructed_object
[functional_object]: functional_object
[socially_constructed_object]: socially_constructed_object
