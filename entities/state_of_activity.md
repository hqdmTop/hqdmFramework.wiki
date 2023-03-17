# State of Activity

> A state that is an [`activity`][1] or a `temporal_part_of` an [`activity`][1].

## Attributes

- `temporal_part_of`: A `temporal_part_of` relationship type where a `state_of_activity` may be a `temporal_part_of` one or more [`activity`][1].
- `member_of`: A `member_of` relationship type where a `state_of_activity` may be a `member_of` one or more [`class_of_state_of_activity`][2].

## Subtypes

- [`activity`][1]

## EXPRESS Specification

![Diagram 14](diagrams/diagram_14.png)

### Schema

```
ENTITY state_of_activity
  SUBTYPE OF(state);
    SELF\state.temporal_part_of : OPTIONAL SET [1:?] OF activity;
    SELF\state.member_of        : OPTIONAL SET [1:?] OF class_of_state_of_activity;
END_ENTITY;
```

[1]: activity
[2]: class_of_state_of_activity
