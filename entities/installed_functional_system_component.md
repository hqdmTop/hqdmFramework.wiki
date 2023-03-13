# Installed Functional System Component

> Any [`installed_object`][1] that is also a [`state_of_ordinary_functional_object`][2] and a [`state_of_functional_system_component`][3].

## Attributes

- `member_of`: A `member_of` relationship type where an `installed_functional_system_component` may be a `member_of` one or more [`class_of_installed_functional_system_component`][4].

## EXPRESS Specification

![Diagram 28](../diagrams/diagram_28.png)

### Schema

```
ENTITY installed_functional_system_component
  SUBTYPE OF(state_of_functional_system_component, installed_object, state_of_ordinary_functional_object);
    SELF\state_of_functional_system_component.member_of : OPTIONAL SET [1:?] OF class_of_installed_functional_system_component;
END_ENTITY;
```

[1]: installed_object.md
[2]: state_of_ordinary_functional_object.md
[3]: state_of_functional_system_component.md
[4]: class_of_installed_functional_system_component.md
