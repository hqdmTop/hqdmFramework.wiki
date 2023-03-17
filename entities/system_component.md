# System Component

> A [`physical_object`][1] that is a `component_of` a [`system`][2] and that can be completely replaced without losing identity.

Note: A `system_component` is existence dependent on the system it is a component of, unlike any [`ordinary_physical_object`][3] that may be installed as the component.

## Attributes

- `component_of`: A `part_of` relationship type where each `system_component` is `part_of` exactly one [`system`][2].
- `member_of`: A `member_of` relationship type where a `system_component` may be a `member_of` one or more [`class_of_system_component`][4].

## Subtypes

- [`biological_system_component`][5]
- [`functional_system_component`][6]
- [`organization_component`][7]

## EXPRESS Specification

![Diagram 18](diagrams/diagram_18.png)

### Schema

```
ENTITY system_component
  SUBTYPE OF(physical_object, state_of_system_component);
    component_of                   : SET [1:1] OF system;
    SELF\physical_object.member_of : OPTIONAL SET [1:?] OF class_of_system_component;
END_ENTITY;
```

[1]: physical_object
[2]: system
[3]: ordinary_physical_object
[4]: class_of_system_component
[5]: biological_system_component
[6]: functional_system_component
[7]: organization_component
