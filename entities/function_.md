# Function

> A one-to-many [`relationship`][relationship].

## Subtypes

- [`scale`][scale]
- [`unit_of_measure`][unit_of_measure]

## EXPRESS Specification

![Diagram 12](diagrams/mermaid/diagram_12.md)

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

[relationship]: relationship
[scale]: scale
[unit_of_measure]: unit_of_measure
