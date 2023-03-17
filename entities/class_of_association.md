# Class of Association

> A [`class_of_state_of_association`][1] that is also a [`class_of_individual`][2] that is [`association`][3] or any of its subsets.

## Subtypes

- [`kind_of_association`][4]

## EXPRESS Specification

![Diagram 16](diagrams/diagram_16.png)

### Schema

```
ENTITY class_of_association
  SUBTYPE OF(class_of_individual, class_of_state_of_association);
END_ENTITY;
```

[1]: class_of_state_of_association
[2]: class_of_individual
[3]: association
[4]: kind_of_association
