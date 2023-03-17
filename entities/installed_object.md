# Installed Object

> A [`state_of_ordinary_physical_object`][1] that is also a [`state_of_system_component`][2] that is a `temporal_part_of` an [`ordinary_physical_object`][3] from when it is installed as a [`system_component`][4] to when it is removed.

## Attributes

- `member_of`: A `member_of` relationship type where an `installed_object` may be a `member_of` one or more [`class_of_installed_object`][5].

## Subtypes

- [`in_place_biological_component`][6]
- [`installed_functional_system_component`][7]
- [`person_in_position`][8]

## EXPRESS Specification

![Diagram 19](diagrams/diagram_19.png)

### Schema

```
ENTITY installed_object
  SUBTYPE OF(state_of_ordinary_physical_object, state_of_system_component);
    SELF\state_of_ordinary_physical_object.member_of : OPTIONAL SET [1:?] OF class_of_installed_object;
END_ENTITY;
```

[1]: state_of_ordinary_physical_object
[2]: state_of_system_component
[3]: ordinary_physical_object
[4]: system_component
[5]: class_of_installed_object
[6]: in_place_biological_component
[7]: installed_functional_system_component
[8]: person_in_position
