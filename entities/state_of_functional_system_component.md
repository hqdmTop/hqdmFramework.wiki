# State of Functional System Component

> A [`state_of_intentionally_constructed_object`][1] that is a [`system_component`][2] or a `temporal_part_of` a [`system_component`][2].

## Attributes

- `temporal_part_of`: A `temporal_part_of` relationship type where a `state_of_functional_system_component` may be a `temporal_part_of` one or more [`functional_system_component`][3].
- `member_of`: A `member_of` relationship type where a `state_of_functional_system_component` may be a `member_of` one or more [`class_of_functional_system_component`][4].

## Subtypes

- [`functional_system`][5]

## EXPRESS Specification

![Diagram 28](diagrams/diagram_28.png)

### Schema

```
ENTITY state_of_functional_system_component
  SUBTYPE OF(state_of_functional_object, state_of_system_component);
    SELF\state_of_functional_object.temporal_part_of : OPTIONAL SET [1:?] OF functional_system_component;
    SELF\state_of_functional_object.member_of        : OPTIONAL SET [1:?] OF class_of_state_of_functional_system_component;
END_ENTITY;
```

[1]: state_of_intentionally_constructed_object
[2]: system_component
[3]: functional_system_component
[4]: class_of_functional_system_component
[5]: functional_system
