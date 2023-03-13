# Kind of Association

> A [`class_of_association`][1] where all the members are of the same kind.

## Attributes

- `consists_of_by_class` : A `consists_of_by_class` relationship type where a `member_of` the `kind_of_association` has a `member_of` the role as a part.

## EXPRESS Specification

![Diagram 16](../diagrams/diagram_16.png)

### Schema

```
ENTITY kind_of_association
  SUBTYPE OF(class_of_association);
  INVERSE
    consists_of_by_class : SET [2:?] OF role FOR part_of_by_class_;
END_ENTITY;
```

[1]: class_of_association.md
