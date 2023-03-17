# Class of Intentionally Constructed Object

> A [`class_of_individual`][1] that is also a [`class_of_state_of_intentionally_constructed_object`][2] that is [`intentionally_constructed_object`][3] or any of its subsets.

## Subtypes

- [`class_of_functional_object`][4]
- [`class_of_socially_constructed_object`][5]
- [`kind_of_intentionally_constructed_object`][6]

## EXPRESS Specification

![Diagram 25](diagrams/diagram_25.png)

### Schema

```
ENTITY class_of_intentionally_constructed_object
  SUBTYPE OF(class_of_individual, class_of_state_of_intentionally_constructed_object);
END_ENTITY;
```

[1]: class_of_individual
[2]: class_of_state_of_intentionally_constructed_object
[3]: intentionally_constructed_object
[4]: class_of_functional_object
[5]: class_of_socially_constructed_object
[6]: kind_of_intentionally_constructed_object
