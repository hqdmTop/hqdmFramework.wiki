# State of Functional System

> Any [`state_of_ordinary_functional_object`][1] that is also a [`state_of_system`][2].

## Attributes

- `temporal_part_of`: A `temporal_part_of` relationship type where a `state_of_functional_system` may be a `temporal_part_of` one or more [`functional_system`][3].
- `member_of`: A `member_of` relationship type where a `state_of_functional_system` may be a `member_of` one or more [`class_of_state_of_functional_system`][4].

## EXPRESS Specification

![Diagram 28](../diagrams/diagram_28.png)

### Schema

```
ENTITY state_of_functional_system
  SUBTYPE OF(state_of_system, state_of_ordinary_functional_object);
    SELF\state_of_system.temporal_part_of : OPTIONAL SET [1:?] OF functional_system;
    SELF\state_of_system.member_of        : OPTIONAL SET [1:?] OF class_of_state_of_functional_system;
END_ENTITY;
```

[1]: state_of_ordinary_functional_object.md
[2]: state_of_system.md
[3]: functional_system.md
[4]: class_of_state_of_functional_system.md
