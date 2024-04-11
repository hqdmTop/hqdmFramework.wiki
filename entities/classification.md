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

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY classification;
  ENTITY thing;
    member__of : OPTIONAL SET [1:?] OF class;
  ENTITY abstract_object;
  ENTITY relationship;
    member_of  : OPTIONAL SET [1:?] OF class_of_relationship;
  ENTITY classification;
    classifier : class;
    member     : thing;
END_ENTITY;
```

  </p>
</details>

[1]: relationship
[2]: thing
[3]: class
