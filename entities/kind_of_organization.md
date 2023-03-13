# Kind of Organization

> A [`class_of_organization`][1], that is also a [`kind_of_party`][2], and a [`kind_of_socially_constructed_object`][3] whose members are all of the same kind.

## EXPRESS Specification

![Diagram 31](../diagrams/diagram_31.png)

### Schema

```
ENTITY kind_of_organization
  SUBTYPE OF(class_of_organization, kind_of_party, kind_of_socially_constructed_object);
    component_by_class : SET [1:1] OF kind_of_organization_component;
END_ENTITY;
```

[1]: class_of_organization.md
[2]: kind_of_party.md
[3]: kind_of_socially_constructed_object.md
