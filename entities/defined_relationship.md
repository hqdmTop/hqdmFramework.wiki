# Defined Relationship

> A [`relationship`][1] that is defined by a [`kind_of_relationship_with_signature`][2].

## Attributes

- `member_of_kind`: A `member_of` relationship type where each `defined_relationship` is a `member_of` exactly one [`kind_of_relationship_with_signature`][2].
- `involves`: A meta-relationship type where the [`classification`][3] of some thing in a role is involved in a relationship.

## EXPRESS Specification

![Diagram 3](../diagrams/diagram_03.png)

### Schema

```
ENTITY defined_relationship
  SUBTYPE OF(relationship);
    member_of_kind : SET [1:1] OF kind_of_relationship_with_signature;
    involves       : BAG [2:?] OF classification;
END_ENTITY;
```

[1]: relationship.md
[2]: kind_of_relationship_with_signature.md
[3]: classification.md
