# Function

> A one-to-many [`relationship`][1].

## Subtypes

- [`scale`][2]
- [`unit_of_measure`][3]

## EXPRESS Specification

![Diagram 12](diagrams/diagram_12.png)

### Schema

```
ENTITY function_
  SUBTYPE OF(relationship);
END_ENTITY;
```

[1]: relationship
[2]: scale
[3]: unit_of_measure
