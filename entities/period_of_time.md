# Period of Time

> A [`state`][1] that is a `temporal_part_of` some [`possible_world`][2].

## Attributes

- `temporal_part_of_`: A `temporal_part_of` relationship type where a `period_of_time` may be a `temporal_part_of` one or more [`possible_world`][2].
- `member_of`: A `member_of` relationship type where a `period_of_time` may be a `member_of` one or more [`class_of_period_of_time`][3].

## Subtypes

- [`possible_world`][2]

## EXPRESS Specification

![Diagram 11](diagrams/diagram_11.png)

### Schema

```
ENTITY period_of_time
  SUBTYPE OF(state);
    temporal_part_of_    : OPTIONAL SET [1:?] OF possible_world;
    SELF\state.member_of : OPTIONAL SET [1:?] OF class_of_period_of_time;
END_ENTITY;
```

[1]: state
[2]: possible_world
[3]: class_of_period_of_time
