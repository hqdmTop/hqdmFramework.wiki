# Class of Person in Position

> A [`class_of_installed_object`][1] that is also a [`class_of_state_of_position`][2] that is [`person_in_position`][3] or any of its subsets.

## EXPRESS Specification

![Diagram 33](../diagrams/diagram_33.png)

### Schema

```
ENTITY class_of_person_in_position
  SUBTYPE OF(class_of_installed_object, class_of_state_of_position);
END_ENTITY;
```

[1]: class_of_installed_object.md
[2]: class_of_state_of_position.md
[3]: person_in_position.md
