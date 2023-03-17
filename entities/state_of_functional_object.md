# State of Functional Object

> A [`state_of_intentionally_constructed_object`][1] and [`state_of_physical_object`][2] that is a [`functional_object`][3] or a `temporal_part_of` a [`functional_object`][3].

## Attributes

- `temporal_part_of`: A `temporal_part_of` relationship type where a `state_of_functional_object` may be a temporal_part_of one or more [`functional_object`][3].
- `member_of`: A `member_of` relationship type where a `state_of_functional_object` may be a `member_of` one or more [`class_of_state_of_functional_object`][4].

## Subtypes

- [`functional_object`][3]
- [`state_of_functional_system_component`][5]
- [`state_of_ordinary_functional_object`][6]

## EXPRESS Specification

![Diagram 26](diagrams/diagram_26.png)

### Schema

```
ENTITY state_of_functional_object
  SUBTYPE OF(state_of_intentionally_constructed_object, state_of_physical_object);
    SELF\state_of_intentionally_constructed_object.temporal_part_of : OPTIONAL SET [1:?] OF functional_object;
    SELF\state_of_intentionally_constructed_object.member_of        : OPTIONAL SET [1:?] OF class_of_state_of_functional_object;
END_ENTITY;
```

[1]: state_of_intentionally_constructed_object
[2]: state_of_physical_object
[3]: functional_object
[4]: class_of_state_of_functional_object
[5]: state_of_functional_system_component
[6]: state_of_ordinary_functional_object
