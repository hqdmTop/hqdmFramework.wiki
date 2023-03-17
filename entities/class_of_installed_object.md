# Class of Installed Object

> A [`class_of_state_of_system_component`][1] that is also a [`class_of_state_of_ordinary_physical_object`][2] that is [`installed_object`][3] or any of its subsets.

## Subtypes

- [`class_of_in_place_biological_component`][4]
- [`class_of_installed_functional_system_component`][5]
- [`class_of_person_in_position`][6]

## EXPRESS Specification

![Diagram 19](diagrams/diagram_19.png)

### Schema

```
ENTITY class_of_installed_object
  SUBTYPE OF(class_of_state_of_system_component, class_of_state_of_ordinary_physical_object);
END_ENTITY;
```

[1]: class_of_state_of_system_component
[2]: class_of_state_of_ordinary_physical_object
[3]: installed_object
[4]: class_of_in_place_biological_component
[5]: class_of_installed_functional_system_component
[6]: class_of_person_in_position
