# Function

> A one-to-many [`relationship`][1].

## Subtypes

- [`scale`][2]
- [`unit_of_measure`][3]

## EXPRESS Specification

![Diagram 12](../diagrams/diagram_12.png)

### Schema

```
ENTITY function_
  SUBTYPE OF(relationship);
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY function_;
  ENTITY thing;
    member__of : OPTIONAL SET [1:?] OF class;
  ENTITY abstract_object;
  ENTITY relationship;
    member_of  : OPTIONAL SET [1:?] OF class_of_relationship;
  ENTITY function_;
END_ENTITY;
```

  </p>
</details>

[1]: relationship
[2]: scale
[3]: unit_of_measure
