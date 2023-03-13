# Class of Biological Object

> A [`class_of_state_of_biological_object`][1] and [`class_of_physical_object`][2] that is [`biological_object`][3] or any of its subsets.

## EXPRESS Specification

![Diagram 20](../diagrams/diagram_20.png)

### Schema

```
ENTITY class_of_biological_object
  SUBTYPE OF(class_of_state_of_biological_object, class_of_physical_object);
END_ENTITY;
```

[1]: class_of_state_of_biological_object.md
[2]: class_of_physical_object.md
[3]: biological_object.md
