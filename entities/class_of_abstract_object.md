# Class of Abstract Object

> A [`class`][1] that is [`abstract_object`][2] or any its subsets.

## Subtypes

- [`class_of_class`][3]

## EXPRESS Specification

![Diagram 2](diagrams/diagram_02.png)

### Schema

```
ENTITY class_of_abstract_object
  SUPERTYPE OF (ONEOF(class_of_relationship, class_of_class))
  SUBTYPE OF(class);
END_ENTITY;
```

[1]: class
[2]: abstract_object
[3]: class_of_class
