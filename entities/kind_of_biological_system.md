# Kind of Biological System

> A [`class_of_biological_system`][1] that is also a [`kind_of_system`][2] all of whose members have a natural [`role`][3] that they play.

## Attributes

- `natural_role_by_class`: A relationship type where each `member_of` the `kind_of_biological_system` naturally participates in the [`role`][3].
- `has_component_by_class`: A `has_component_by_class` relationship type where each `member_of` a `kind_of_biological_system` has a `member_of` one or more [`kind_of_biological_system_component`][4] as a component.

## EXPRESS Specification

![Diagram 10](../diagrams/diagram_10.png)

### Schema

```
ENTITY kind_of_biological_system
  SUBTYPE OF(class_of_biological_system, kind_of_system);
    natural_role_by_class                      : role;
    SELF\kind_of_system.has_component_by_class : SET [1:?] OF kind_of_biological_system_component;
END_ENTITY;
```

[1]: class_of_biological_system.md
[2]: kind_of_system.md
[3]: role.md
[4]: kind_of_biological_system_component.md
