# Class of Position

> A [`class_of_state_of_position`][1] that is also a [`class_of_organization_component`][2] that is [`position`][3] or any of its subsets.

## Subtypes

- [`kind_of_position`][4]

## EXPRESS Specification

![Diagram 33](diagrams/diagram_33.png)

### Schema

```
ENTITY class_of_position
  SUBTYPE OF(class_of_state_of_position, class_of_organization_component);
END_ENTITY;
```

[1]: class_of_state_of_position
[2]: class_of_organization_component
[3]: position
[4]: kind_of_position
