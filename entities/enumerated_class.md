# Enumerated Class

> A [`class`][1] where each `member__of` the [`class`][1] is known.

## EXPRESS Specification

![Diagram 2](../diagrams/diagram_02.png)

### Schema

```
ENTITY enumerated_class
  SUBTYPE OF(class);
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY enumerated_class;
  ENTITY thing;
    member__of     : OPTIONAL SET [1:?] OF class;
  ENTITY abstract_object;
  ENTITY class;
    member_of      : OPTIONAL SET [1:?] OF class_of_class;
    has_superclass : OPTIONAL SET [1:?] OF class;
  ENTITY enumerated_class;
END_ENTITY;
```

  </p>
</details>

[1]: class
[2]: file
