# State of Association

> A [`state`][1] that is an [`association`][2] or a `temporal_part_of` an [`association`][2].

## Attributes

- `temporal_part_of`: A `temporal_part_of` relationship type where a `state_of_association` may be a `temporal_part_of` one or more [`association`][2].
- `member_of`: A `member_of` relationship type where a `state_of_association` may be a `member_of` one or more [`class_of_state_of_association`][3].

## Subtypes

- [`association`][2]

## EXPRESS Specification

![Diagram 13](diagrams/diagram_13.png)

### Schema

```
ENTITY state_of_association
  SUBTYPE OF(state);
    SELF\state.temporal_part_of : OPTIONAL SET [1:?] OF association;
    SELF\state.member_of        : OPTIONAL SET [1:?] OF class_of_state_of_association;
END_ENTITY;
```

[1]: state
[2]: association
[3]: class_of_state_of_association
