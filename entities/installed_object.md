# Installed Object

> A [`state_of_ordinary_physical_object`][1] that is also a [`state_of_system_component`][2] that is a `temporal_part_of` an [`ordinary_physical_object`][3] from when it is installed as a [`system_component`][4] to when it is removed.

## Attributes

- `member_of`: A `member_of` relationship type where an `installed_object` may be a `member_of` one or more [`class_of_installed_object`][5].

## EXPRESS Specification

![Diagram 19](../diagrams/diagram_19.png)

### Schema

```
ENTITY installed_object
  SUBTYPE OF(state_of_ordinary_physical_object, state_of_system_component);
    SELF\state_of_ordinary_physical_object.member_of : OPTIONAL SET [1:?] OF class_of_installed_object;
END_ENTITY;
```

[1]: state_of_ordinary_physical_object.md
[2]: state_of_system_component.md
[3]: ordinary_physical_object.md
[4]: system_component.md
[5]: class_of_installed_object.md
