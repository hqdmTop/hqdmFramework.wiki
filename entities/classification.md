# Classification

> A [`relationship`][1] where a [`thing`][2] is a member of a [`class`][3].

Note: This entity type is replicated as the `member__of` relationship.

## Attributes

- `classifier`: A relationship type where a `classification` has exactly one `classifier`.
- `member`: A relationship type where a `classification` has exactly one `member`.

## EXPRESS Specification

![Diagram 2](../diagrams/diagram_02.png)

### Schema

```
ENTITY classification
  SUBTYPE OF(relationship);
    classifier : class;
    member     : thing;
END_ENTITY;
```

[1]: relationship.md
[2]: thing.md
[3]: class.md
