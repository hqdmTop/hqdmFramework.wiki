# Class of Physical Object

> A [`class_of_individual`][1] and a [`class_of_state_of_physical_object`][2] that is [`physical_object`][3] or any of its subsets.

## Subtypes

- [`class_of_amount_of_money`][4]
- [`class_of_biological_object`][5]
- [`class_of_functional_object`][6]
- [`class_of_ordinary_physical_object`][7]
- [`class_of_system_component`][8]
- [`kind_of_physical_object`][9]

## EXPRESS Specification

![Diagram 7](diagrams/diagram_07.png)

### Schema

```
ENTITY class_of_physical_object
  SUBTYPE OF(class_of_individual, class_of_state_of_physical_object);
END_ENTITY;
```

[1]: class_of_individual
[2]: class_of_state_of_physical_object
[3]: physical_object
[4]: class_of_amount_of_money
[5]: class_of_biological_object
[6]: class_of_functional_object
[7]: class_of_ordinary_physical_object
[8]: class_of_system_component
[9]: kind_of_physical_object
