# Definition

> A [`representation_by_pattern`][1] that defines a [`class`][2].

## Attributes

- `represented`: A relationship type where exactly one [`class`][2] is defined by the `definition`.

## EXPRESS Specification

![Diagram 45](../diagrams/diagram_45.png)

### Schema

```
ENTITY definition
  SUBTYPE OF(representation_by_pattern);
    SELF\representation_by_pattern.represented : SET [1:1] OF class;
END_ENTITY;
```

[1]: representation_by_pattern.md
[2]: class.md
