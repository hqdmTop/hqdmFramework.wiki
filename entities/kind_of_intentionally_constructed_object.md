# Kind of Intentionally Constructed Object

> A [`class_of_intentionally_constructed_object`][1] that is also a [`kind_of_individual`][2] where each `member_of` a `kind_of_intentionally_constructed_object` is of the same kind.

## Subtypes

- [`kind_of_functional_object`][3]
- [`kind_of_socially_constructed_object`][4]

## EXPRESS Specification

![Diagram 9](diagrams/diagram_09.png)

### Schema

```
ENTITY kind_of_intentionally_constructed_object
  SUBTYPE OF(class_of_intentionally_constructed_object, kind_of_individual);
END_ENTITY;
```

[1]: class_of_intentionally_constructed_object
[2]: kind_of_individual
[3]: kind_of_functional_object
[4]: kind_of_socially_constructed_object
