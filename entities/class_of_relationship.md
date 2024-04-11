# Class of Relationship

> A [`class`][1] that is [`relationship`][2] or any of its subsets.

## Subtypes

- [`kind_of_relationship_with_signature`][3]

## EXPRESS Specification

![Diagram 3](../diagrams/diagram_03.png)

### Schema

```
ENTITY class_of_relationship
  SUBTYPE OF (class_of_abstract_object);
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY class_of_relationship;
  ENTITY thing;
        member__of     : OPTIONAL SET [1:?] OF class;
  ENTITY abstract_object;
  ENTITY class;
        member_of      : OPTIONAL SET [1:?] OF class_of_class;
        has_superclass : OPTIONAL SET [1:?] OF class;
  ENTITY class_of_abstract_object;
  ENTITY class_of_relationship;
END_ENTITY;
```

  </p>
</details>

[1]: class
[2]: relationship
[3]: kind_of_relationship_with_signature
