# Biological System Component

> A [`biological_object`][1], [`state_of_biological_system_component`][2] and [`system_component`][3] that is any [`biological_object`][1] that is also a [`system_component`][3].

## Attributes

- `component_of`: A `component_of` relationship type where a `biological_system_component` is a `component_of` exactly one [`biological_system`][4].
- `member_of`: A `member_of` relationship type where a `biological_system_component` may be a `member_of` one or more [`class_of_biological_system_component`][5].

## EXPRESS Specification

![Diagram 24](../diagrams/diagram_24.png)

### Schema

```
ENTITY biological_system_component
  SUBTYPE OF(biological_object, state_of_biological_system_component, system_component);
    SELF\system_component.component_of : SET [1:1] OF biological_system;
    SELF\biological_object.member_of   : OPTIONAL SET [1:?] OF class_of_biological_system_component;
END_ENTITY;
```

[1]: biological_object.md
[2]: state_of_biological_system_component.md
[3]: system_component.md
[4]: biological_system.md
[5]: class_of_biological_system_component.md
