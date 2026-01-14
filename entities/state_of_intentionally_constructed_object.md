---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#state_of_intentionally_constructed_object
name: state_of_intentionally_constructed_object
description: A [[state]] that is an [[intentionally_constructed_object]] or a `temporal_part_of` an [[intentionally_constructed_object]].
supertypes:
  - "[[state]]"
subtypes:
  - "[[intentionally_constructed_object]]"
  - "[[state_of_functional_object]]"
  - "[[state_of_socially_constructed_object]]"
temporal_part_of: "[[intentionally_constructed_object]]"
member_of: "[[class_of_state_of_intentionally_constructed_object]]"
category: state
aliases:
  - State of Intentionally Constructed Object
tags:
  - State
---

# State of Intentionally Constructed Object

> A [`state`][state] that is an [`intentionally_constructed_object`][intentionally_constructed_object] or a `temporal_part_of` an [`intentionally_constructed_object`][intentionally_constructed_object].

## Attributes

- `temporal_part_of`: A `temporal_part_of` relationship type where a `state_of_intentionally_constructed_object` may be a `temporal_part_of` one or more [`intentionally_constructed_object`][intentionally_constructed_object].
- `member_of`: A `member_of` relationship type where a `state_of_intentionally_constructed_object` may be a `member_of` one or more [`class_of_state_of_intentionally_constructed_object`][class_of_state_of_intentionally_constructed_object].

## Subtypes

- [`intentionally_constructed_object`][intentionally_constructed_object]
- [`state_of_functional_object`][state_of_functional_object]
- [`state_of_socially_constructed_object`][state_of_socially_constructed_object]

## EXPRESS Specification

![Diagram 25](diagrams/diagram_25.png)

### Schema

```
ENTITY state_of_intentionally_constructed_object
  SUBTYPE OF(state);
    SELF\state.temporal_part_of : OPTIONAL SET [1:?] OF intentionally_constructed_object;
    SELF\state.member_of        : OPTIONAL SET [1:?] OF class_of_state_of_intentionally_constructed_object;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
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
  ENTITY state_of_intentionally_constructed_object;
    temporal_part_of       : OPTIONAL SET [1:?] OF intentionally_constructed_object;
    member_of              : OPTIONAL SET [1:?] OF class_of_state_of_intentionally_constructed_object;
END_ENTITY;
```

  </p>
</details>

[state]: state
[intentionally_constructed_object]: intentionally_constructed_object
[class_of_state_of_intentionally_constructed_object]: class_of_state_of_intentionally_constructed_object
[state_of_functional_object]: state_of_functional_object
[state_of_socially_constructed_object]: state_of_socially_constructed_object
