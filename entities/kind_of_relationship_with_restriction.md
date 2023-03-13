# Kind of Relationship with Restriction

> A [`kind_of_relationship_with_signature`][1] where one or more roles have fixed players.

## Attributes

- `required_role_player`: A relationship type where the [`classification`][2] is of a required role player for the members of a `kind_of_relationship_with_restriction`.

## EXPRESS Specification

![Diagram 3](../diagrams/diagram_03.png)

### Schema

```
ENTITY kind_of_relationship_with_restriction
  SUBTYPE OF(kind_of_relationship_with_signature);
    required_role_player : SET [1:?] OF classification;
END_ENTITY;
```

[1]: kind_of_relationship_with_signature.md
[2]: classification.md
