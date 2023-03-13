# In-Place Biological Component

> An [`installed_object`][1] that is also a [`state_of_ordinary_biological_object`][2] and a [`state_of_system_component`][3].

## Attributes

- `member_of`: A `member_of` relationship type where an `in_place_biological_component` may be a `member_of` one or more [`class_of_in_place_biological_component`][4].

## EXPRESS Specification

![Diagram 24](../diagrams/diagram_24.png)

### Schema

```
ENTITY in_place_biological_component
  SUBTYPE OF(state_of_biological_system_component, installed_object, state_of_ordinary_biological_object);
    SELF\state_of_biological_system_component.member_of : OPTIONAL SET [1:?] OF class_of_in_place_biological_component;
END_ENTITY;
```

[1]: installed_object.md
[2]: state_of_ordinary_biological_object.md
[3]: state_of_system_component.md
[4]: class_of_in_place_biological_component.md
