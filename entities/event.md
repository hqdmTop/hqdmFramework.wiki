# Event

> A [`spatio_temporal_extent`][1] that has zero temporal thickness and may bound some [`spatio_temporal_extent`][1].

## Attributes

- `member_of`: A `member_of` relationship type where an event may be a `member_of` one or more [`class_of_event`][2].

## Subtypes

- [`beginning_of_ownership`][3]
- [`ending_of_ownership`][4]
- [`point_in_time`][5]

## EXPRESS Specification

![Diagram 5](diagrams/diagram_05.png)

### Schema

```
ENTITY event
  SUBTYPE OF(spatio_temporal_extent);
    SELF\spatio_temporal_extent.member_of : OPTIONAL SET [1:?] OF class_of_event;
END_ENTITY;
```

[1]: spatio_temporal_extent
[2]: class_of_event
[3]: beginning_of_ownership
[4]: ending_of_ownership
[5]: point_in_time
