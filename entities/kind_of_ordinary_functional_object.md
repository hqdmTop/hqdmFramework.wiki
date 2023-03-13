# Kind of Ordinary Functional Object

> A [`class_of_ordinary_biological_object`][1], that is also a [`kind_of_ordinary_physical_object`][2], and a [`kind_of_biological_object`][3] where each `member_of` a [`kind_of_ordinary_biological_object`][4] is of the same kind.

## EXPRESS Specification

![Diagram 9](../diagrams/diagram_09.png)

### Schema

```
ENTITY kind_of_ordinary_functional_object
  SUBTYPE OF(class_of_ordinary_functional_object, kind_of_ordinary_physical_object, kind_of_functional_object);
END_ENTITY;
```

[1]: class_of_ordinary_biological_object.md
[2]: kind_of_ordinary_physical_object.md
[3]: kind_of_biological_object.md
[4]: kind_of_ordinary_biological_object.md
