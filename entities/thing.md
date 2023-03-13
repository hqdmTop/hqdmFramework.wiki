# Thing

> Anything that exists, real or imagined.

## Attributes

- `member__of`: A relationship type where a `thing` may be a member of one or more [`class`][1].
  - Note: This relationship is the same as the entity type classification.

## EXPRESS Specification

![Diagram 1](../diagrams/diagram_01.png)

### Schema

```
ENTITY thing
 (ONEOF(spatio_temporal_extent, abstract_object));
    member__of : OPTIONAL SET [1:?] OF class;
END_ENTITY;
```

[1]: class.md
