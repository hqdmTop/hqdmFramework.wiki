# Class of Physical Object

> A [`class_of_individual`][1] and a [`class_of_state_of_physical_object`][2] that is [`physical_object`][3] or any of its subsets.

## EXPRESS Specification

![Diagram 7](../diagrams/diagram_07.png)

### Schema

```
ENTITY class_of_physical_object
  SUBTYPE OF(class_of_individual, class_of_state_of_physical_object);
END_ENTITY;
```

[1]: class_of_individual.md
[2]: class_of_state_of_physical_object.md
[3]: physical_object.md
