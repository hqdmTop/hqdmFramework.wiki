# Class of Abstract Object

> A [`class`][1] that is [`abstract_object`][2] or any its subsets.

## Subtypes

- [`class_of_class`][3]
- [`class_of_relationship][4]

## EXPRESS Specification

![Diagram 2](diagrams/diagram_02.png)

### Schema

```
ENTITY class_of_abstract_object
  SUPERTYPE OF (ONEOF(class_of_relationship, class_of_class))
  SUBTYPE OF(class);
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY class_of_abstract_object;
  ENTITY thing;
    member__of     : OPTIONAL SET [1:?] OF class;
  ENTITY abstract_object;
  ENTITY class;
    member_of      : OPTIONAL SET [1:?] OF class_of_class;
    has_superclass : OPTIONAL SET [1:?] OF class;
  ENTITY class_of_abstract_object;
END_ENTITY;
```

  </p>
</details>

[1]: class
[2]: abstract_object
[3]: class_of_class
[4]: class_of_relationship
