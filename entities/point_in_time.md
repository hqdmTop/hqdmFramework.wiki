---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#point_in_time
name: point_in_time
description: An [[event]] that is the whole of space at an instant from some viewpoint.
supertypes:
  - "[[event]]"
member_of: "[[class_of_point_in_time]]"
category: entity
aliases:
  - Point in Time
---

# Point in Time

> An [`event`][event] that is the whole of space at an instant from some viewpoint.

## Attributes

- `member_of`: A `member_of` relationship type where a `point_in_time` may be a `member_of` one or more [`class_of_point_in_time`][class_of_point_in_time].

## EXPRESS Specification

![Diagram 5](diagrams/diagram_05.png)

### Schema

```
ENTITY point_in_time
  SUBTYPE OF(event);
    SELF\event.member_of : OPTIONAL SET [1:?] OF class_of_point_in_time;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY point_in_time;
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
  ENTITY event;
  ENTITY point_in_time;
    member_of              : OPTIONAL SET [1:?] OF class_of_point_in_time;
END_ENTITY;
```

  </p>
</details>

[event]: event
[class_of_point_in_time]: class_of_point_in_time
