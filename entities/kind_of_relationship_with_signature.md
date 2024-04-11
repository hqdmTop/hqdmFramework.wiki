# Kind of Relationship with Signature

> A [`class_of_relationship`][1] that is a subset of [`defined_relationship`][2] type where the classifications involved in each [`defined_relationship`][2] have as classifiers the roles specified by the `kind_of_relationship_with_signature`.

## Attributes

- `roles`: The roles that must be filled by members of a `kind_of_relationship_with_signature`.

## Subtypes

- [`kind_of_relationship_with_restriction`][3]

## EXPRESS Specification

![Diagram 3](../diagrams/diagram_03.png)

### Schema

```
ENTITY kind_of_relationship_with_signature
  SUBTYPE OF(class_of_relationship);
    roles : BAG [2:?] OF class;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY kind_of_relationship_with_signature;
  ENTITY thing;
    member__of            : OPTIONAL SET [1:?] OF class;
  ENTITY abstract_object;
  ENTITY class;
    member_of             : OPTIONAL SET [1:?] OF class_of_class;
    has_superclass        : OPTIONAL SET [1:?] OF class;
  ENTITY class_of_abstract_object;
  ENTITY class_of_relationship;
  ENTITY kind_of_relationship_with_signature;
    roles                 : BAG [2:?] OF class;
END_ENTITY;
```

  </p>
</details>

[1]: class_of_relationship
[2]: defined_relationship
[3]: kind_of_relationship_with_restriction
