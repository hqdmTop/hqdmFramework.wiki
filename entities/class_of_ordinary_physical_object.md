# Class of Ordinary Physical Object

> A [`class_of_state_of_ordinary_physical_object`][1] that is also a [`class_of_physical_object`][2] that is [`ordinary_physical_object`][3] or any of its subsets.

## Subtypes

- [`class_of_ordinary_biological_object`][4]
- [`class_of_ordinary_functional_object`][5]
- [`class_of_system`][6]
- [`kind_of_ordinary_physical_object`][7]

## EXPRESS Specification

![Diagram 8](diagrams/diagram_08.png)

### Schema

```
ENTITY class_of_ordinary_physical_object
  SUBTYPE OF(class_of_state_of_ordinary_physical_object, class_of_physical_object);
END_ENTITY;
```

[1]: class_of_state_of_ordinary_physical_object
[2]: class_of_physical_object
[3]: ordinary_physical_object
[4]: class_of_ordinary_biological_object
[5]: class_of_ordinary_functional_object
[6]: class_of_system
[7]: kind_of_ordinary_physical_object
