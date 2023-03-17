# Kind of Relationship with Signature

> A [`class_of_relationship`][1] that is a subset of [`defined_relationship`][2] type where the classifications involved in each [`defined_relationship`][2] have as classifiers the roles specified by the `kind_of_relationship_with_signature`.

## Attributes

- `roles`: The roles that must be filled by members of a `kind_of_relationship_with_signature`.

## Subtypes

- [`kind_of_relationship_with_restriction`][3]

## EXPRESS Specification

![Diagram 3](diagrams/diagram_03.png)

### Schema

```
ENTITY kind_of_relationship_with_signature
  SUBTYPE OF(class_of_relationship);
    roles : BAG [2:?] OF class;
END_ENTITY;
```

[1]: class_of_relationship
[2]: defined_relationship
[3]: kind_of_relationship_with_restriction
