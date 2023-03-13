# Functional System Component

> An [`intentionally_constructed_object`][1] that is a replaceable `component_of` a [`functional_system`][2].

## Attributes

- `component_of`: A `component_of` relationship type where each `functional_system_component` is a component of exactly one [`functional_system`][2].
- `member_of`: A `member_of` relationship type where a `functional_system_component` may be a `member_of` one or more [`class_of_functional_system_component`][3].
- `member_of_kind`: A `member_of_kind` relationship type where a `functional_system_component` is a `member_of` at least one [`kind_of_functional_system_component`][4].

## EXPRESS Specification

![Diagram 28](../diagrams/diagram_28.png)

### Schema

```
ENTITY functional_system_component
  SUBTYPE OF(functional_object, state_of_functional_system_component, system_component);
    SELF\system_component.component_of    : SET [1:1] OF functional_system;
    SELF\functional_object.member_of      : OPTIONAL SET [1:?] OF class_of_functional_system_component;
    SELF\functional_object.member_of_kind : SET [1:?] OF kind_of_functional_system_component;
END_ENTITY;
```

[1]: intentionally_constructed_object.md
[2]: functional_system.md
[3]: class_of_functional_system_component.md
[4]: kind_of_functional_system_component.md
