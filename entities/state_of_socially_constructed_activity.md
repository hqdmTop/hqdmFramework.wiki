---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#state_of_socially_constructed_activity
name: state_of_socially_constructed_activity
description: Any [[state_of_socially_constructed_object]] that is also a [[state_of_activity]].
supertypes:
  - "[[state_of_activity]]"
  - "[[state_of_socially_constructed_object]]"
category: state
aliases:
  - State of Socially Constructed Activity
tags:
  - State
---

# State of Socially Constructed Activity

> Any [`state_of_socially_constructed_object`][state_of_socially_constructed_object] that is also a [`state_of_activity`][state_of_activity].

## EXPRESS Specification

![Diagram 29](diagrams/diagram_29.png)

### Schema

```
ENTITY state_of_socially_constructed_activity
  SUBTYPE OF(state_of_socially_constructed_object, state_of_activity);
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY state_of_socially_constructed_activity;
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
  ENTITY state_of_activity;
    temporal_part_of       : OPTIONAL SET [1:?] OF activity;
    member_of              : OPTIONAL SET [1:?] OF class_of_state_of_activity;
  ENTITY state_of_socially_constructed_activity;
END_ENTITY;
```

  </p>
</details>

[state_of_socially_constructed_object]: state_of_socially_constructed_object
[state_of_activity]: state_of_activity
