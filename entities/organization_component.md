# Organization Component

> A [`state_of_organization_component`][1], [`system_component`][2], and [`socially_constructed_object`][3] that is a `component_of` an [`organization`][4] that can be completely replaced without losing its identity.

## Attributes

- `component_of` : A `component_of` relationship type where an `organization_component` is a replaceable component of exactly one [`organization`][4].
- `member_of` : A `member_of` relationship type where an `organization_component` may be a `member_of` one or more [`class_of_organization_component`][5].
- `member_of_kind` : A `member_of_kind` relationship type where an `organization_component` may be a `member_of` one or more [`kind_of_organization_component`][6].

## Subtypes

- [`position`][7]

## EXPRESS Specification

![Diagram 33](diagrams/diagram_33.png)

### Schema

```
ENTITY organization_component
  SUBTYPE OF(state_of_organization_component, system_component, socially_constructed_object);
    SELF\system_component.component_of             : SET [1:1] OF organization;
    SELF\state_of_organization_component.member_of : OPTIONAL SET [1:?] OF class_of_organization_component;
    SELF\physical_object.member_of_kind            : OPTIONAL SET [1:?] OF kind_of_organization_component;
END_ENTITY;
```

[1]: state_of_organization_component
[2]: system_component
[3]: socially_constructed_object
[4]: organization
[5]: class_of_organization_component
[6]: kind_of_organization_component
[7]: position
