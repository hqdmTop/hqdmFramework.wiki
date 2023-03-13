# Class of Class

> A [`class`][1] that is [`class`][1] or any of its subsets.

Note: More formally this means that any `member_of` the powerset of [`class`][1] is a valid `member_of` `class_of_class`.

## EXPRESS Specification

![Diagram 2](../diagrams/diagram_02.png)

### Schema

```
ENTITY class_of_class
  SUBTYPE OF(class_of_abstract_object);
END_ENTITY;
```

[1]: class.md
