# Point in Time

> An [`event`][1] that is the whole of space at an instant from some viewpoint.

## Attributes

- `member_of`: A `member_of` relationship type where a `point_in_time` may be a `member_of` one or more [`class_of_point_in_time`][2].

## EXPRESS Specification

![Diagram 5](../diagrams/diagram_05.png)

### Schema

```
ENTITY point_in_time
  SUBTYPE OF(event);
    SELF\event.member_of : OPTIONAL SET [1:?] OF class_of_point_in_time;
END_ENTITY;
```

[1]: event.md
[2]: class_of_point_in_time.md
