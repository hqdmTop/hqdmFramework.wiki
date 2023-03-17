# Class of Event

> A [`class_of_spatio_temporal_extent`][1] that is [`event`][2] or any of its possible subsets.

## Subtypes

- [`class_of_point_in_time`][3]

## EXPRESS Specification

![Diagram 5](diagrams/diagram_05.png)

### Schema

```
ENTITY class_of_event
  SUBTYPE OF(class_of_spatio_temporal_extent);
END_ENTITY;
```

[1]: class_of_spatio_temporal_extent
[2]: event
[3]: class_of_point_in_time
