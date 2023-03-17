# State of Intentionally Constructed Object

> A [`state`][1] that is an [`intentionally_constructed_object`][2] or a `temporal_part_of` an [`intentionally_constructed_object`][2].

## Attributes

- `temporal_part_of`: A `temporal_part_of` relationship type where a `state_of_intentionally_constructed_object` may be a `temporal_part_of` one or more [`intentionally_constructed_object`][2].
- `member_of`: A `member_of` relationship type where a `state_of_intentionally_constructed_object` may be a `member_of` one or more [`class_of_state_of_intentionally_constructed_object`][3].

## Subtypes

- [`intentionally_constructed_object`][2]
- [`state_of_functional_object`][4]
- [`state_of_socially_constructed_object`][5]

## EXPRESS Specification

![Diagram 25](diagrams/diagram_25.png)

### Schema

```
ENTITY state_of_intentionally_constructed_object
  SUBTYPE OF(state);
    SELF\state.temporal_part_of : OPTIONAL SET [1:?] OF intentionally_constructed_object;
    SELF\state.member_of        : OPTIONAL SET [1:?] OF class_of_state_of_intentionally_constructed_object;
END_ENTITY;
```

[1]: state
[2]: intentionally_constructed_object
[3]: class_of_state_of_intentionally_constructed_object
[4]: state_of_functional_object
[5]: state_of_socially_constructed_object
