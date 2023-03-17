# Abstract Object

> A [`thing`][1] that does not exist in space or time.

## Subtypes

- [`class`][2]
- [`relationship`][3]

## EXPRESS Specification

![Diagram 1](diagrams/diagram_01.png)

### Schema

```
ENTITY abstract_object
  SUPERTYPE OF (ONEOF(class, relationship))
  SUBTYPE OF(thing);
END_ENTITY;
```

[1]: thing
[2]: class
[3]: relationship
