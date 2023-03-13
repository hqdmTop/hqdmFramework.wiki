# Class of Functional Object

> A [`class_of_physical_object`][1], [`class_of_intentionally_constructed_object`][2], and [`class_of_state_of_functional_object`][3] that is [`functional_object`][4] or any of its subsets.

## EXPRESS Specification

![Diagram 26](../diagrams/diagram_26.png)

### Schema

```
ENTITY class_of_functional_object
  SUBTYPE OF(class_of_physical_object, class_of_intentionally_constructed_object, class_of_state_of_functional_object);
END_ENTITY;
```

[1]: class_of_physical_object.md
[2]: class_of_intentionally_constructed_object.md
[3]: class_of_state_of_functional_object.md
[4]: functional_object.md
