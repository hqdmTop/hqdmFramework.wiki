# Class of State of Biological Object

> A [`class_of_state_of_physical_object`][1] that is [`state_of_biological_object`][2] or any of its subsets.

## Subtypes

- [`class_of_biological_object`][3]
- [`class_of_state_of_biological_system_component`][4]
- [`class_of_state_of_ordinary_biological_object`][5]

## EXPRESS Specification

![Diagram 20](diagrams/diagram_20.png)

### Schema

```
ENTITY class_of_state_of_biological_object
  SUBTYPE OF(class_of_state_of_physical_object);
END_ENTITY;
```

[1]: class_of_state_of_physical_object
[2]: state_of_biological_object
[3]: class_of_biological_object
[4]: class_of_state_of_biological_system_component
[5]: class_of_state_of_ordinary_biological_object
