# Class of Ordinary Biological Object

> A [`class_of_biological_object`][1], [`class_of_ordinary_physical_object`][2] and [`class_of_state_of_ordinary_biological_object`][3] that is [`ordinary_biological_object`][4] or any of its subsets.

## Subtypes

- [`class_of_biological_system`][5]
- [`kind_of_ordinary_biological_object`][6]

## EXPRESS Specification

![Diagram 21](diagrams/diagram_23.png)

### Schema

```
ENTITY class_of_ordinary_biological_object
  SUBTYPE OF(class_of_biological_object, class_of_state_of_ordinary_biological_object, class_of_ordinary_physical_object);
END_ENTITY;
```

[1]: class_of_biological_object
[2]: class_of_ordinary_physical_object
[3]: class_of_state_of_ordinary_biological_object
[4]: ordinary_biological_object
[5]: class_of_biological_system
[6]: kind_of_ordinary_biological_object
