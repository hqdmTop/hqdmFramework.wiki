# Event

> A [`spatio_temporal_extent`][1] that has zero temporal thickness and may bound some [`spatio_temporal_extent`][1].

## Attributes

- `member_of`: A `member_of` relationship type where an event may be a `member_of` one or more [`class_of_event`][2].

## EXPRESS Specification

![Diagram 5](../diagrams/diagram_05.png)

### Schema

```
ENTITY event
  SUBTYPE OF(spatio_temporal_extent);
    SELF\spatio_temporal_extent.member_of : OPTIONAL SET [1:?] OF class_of_event;
END_ENTITY;
```

[1]: spatio_temporal_extent.md
[2]: class_of_event.md
