# Specialization

> A [`relationship`][1] where each `member__of` the subclass is a `member__of` the superclass.

## Attributes

- `superclass`: A relationship type where each `specialization` has exactly one [`class`][2] as `superclass`.
- `subclass`: A relationship type where each `specialization` has exactly one [`class`][2] as `subclass`.

## EXPRESS Specification

![Diagram 2](../diagrams/diagram_02.png)

### Schema

```
ENTITY specialization
  SUBTYPE OF(relationship);
    superclass : class;
    subclass   : class;
END_ENTITY;
```

[1]: relationship.md
[2]: class.md
