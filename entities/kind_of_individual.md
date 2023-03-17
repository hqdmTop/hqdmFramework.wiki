# Kind of Individual

> A [`class_of_individual`][1] where all the members possess attributes in common.

## Subtypes

- [`kind_of_intentionally_constructed_object`][2]
- [`kind_of_physical_object`][3]

## EXPRESS Specification

![Diagram 9](diagrams/diagram_09.png)

### Schema

```
ENTITY kind_of_individual
  SUBTYPE OF(class_of_individual);
END_ENTITY;
```

[1]: class_of_individual
[2]: kind_of_intentionally_constructed_object
[3]: kind_of_physical_object
