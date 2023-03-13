# Kind of Functional System

> A [`class_of_functional_system`][1] that is also a [`kind_of_system`][2] where each `kind_of_functional_system` has members that are of the same kind.

## Attributes

- `has_component_by_class`: A `has_component_by_class` relationship type where each `member_of` the `kind_of_functional_system` has a `member_of` one or more [`kind_of_functional_system_component`][3] as a component.

## EXPRESS Specification

![Diagram 10](../diagrams/diagram_10.png)

### Schema

```
ENTITY kind_of_functional_system
  SUBTYPE OF(class_of_functional_system, kind_of_system);
    SELF\kind_of_system.has_component_by_class : SET [1:?] OF kind_of_functional_system_component;
END_ENTITY;
```

[1]: class_of_functional_system.md
[2]: kind_of_system.md
[3]: kind_of_functional_system_component.md
