# Class of Point in Time

> A [`class_of_event`][1] that is [`point_in_time`][2] or any of its subsets.

## EXPRESS Specification

![Diagram 5](../diagrams/diagram_05.png)

### Schema

```
ENTITY class_of_point_in_time
  SUBTYPE OF(class_of_event);
END_ENTITY;
```

[1]: class_of_event.md
[2]: point_in_time.md
