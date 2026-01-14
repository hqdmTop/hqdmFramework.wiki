---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#state_of_sign
name: state_of_sign
description: A [[state_of_socially_constructed_object]] that is a [[sign]] or a `temporal_part_of` a [[sign]].
supertypes:
  - "[[state_of_socially_constructed_object]]"
subtypes:
  - "[[sign]]"
temporal_part_of: "[[sign]]"
member_of: "[[class_of_state_of_sign]]"
category: state
aliases:
  - State of Sign
tags:
  - State
---

# State of Sign

> A [`state_of_socially_constructed_object`][state_of_socially_constructed_object] that is a [`sign`][sign] or a `temporal_part_of` a [`sign`][sign].

## Attributes

- `temporal_part_of`: A `temporal_part_of` relationship type where a `state_of_sign` may be a `temporal_part_of` one or more [`sign`][sign].
- `member_of`: A `member_of` relationship type where a `state_of_sign` may be a `member_of` one or more [`class_of_state_of_sign`][class_of_state_of_sign].

## Subtypes

- [`sign`][sign]

## EXPRESS Specification

![Diagram 45](diagrams/diagram_45.png)

### Schema

```
ENTITY state_of_sign
  SUBTYPE OF(state_of_socially_constructed_object);
    SELF\state_of_socially_constructed_object.temporal_part_of : OPTIONAL SET [1:?] OF sign;
    SELF\state_of_socially_constructed_object.member_of        : OPTIONAL SET [1:?] OF class_of_state_of_sign;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY state_of_sign;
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
  ENTITY state_of_sign;
    temporal_part_of       : OPTIONAL SET [1:?] OF sign;
    member_of              : OPTIONAL SET [1:?] OF class_of_state_of_sign;
END_ENTITY;
```

  </p>
</details>

[state_of_socially_constructed_object]: state_of_socially_constructed_object
[sign]: sign
[class_of_state_of_sign]: class_of_state_of_sign
