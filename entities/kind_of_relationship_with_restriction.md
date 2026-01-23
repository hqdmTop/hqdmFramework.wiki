---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#kind_of_relationship_with_restriction
name: kind_of_relationship_with_restriction
description: A [[kind_of_relationship_with_signature]] where one or more roles have fixed players.
supertypes:
  - "[[kind_of_relationship_with_signature]]"
required_role_player: "[[classification]]"
category: kind
aliases:
  - Kind of Relationship with Restriction
tags:
  - Kind
---

# Kind of Relationship with Restriction

> A [`kind_of_relationship_with_signature`][kind_of_relationship_with_signature] where one or more roles have fixed players.

## Attributes

- `required_role_player`: A relationship type where the [`classification`][classification] is of a required role player for the members of a `kind_of_relationship_with_restriction`.

## EXPRESS Specification

![Diagram 3](diagrams/diagram_03.png)

### Schema

```
ENTITY kind_of_relationship_with_restriction
  SUBTYPE OF(kind_of_relationship_with_signature);
    required_role_player : SET [1:?] OF classification;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY kind_of_relationship_with_restriction;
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
  ENTITY kind_of_relationship_with_restriction;
    required_role_player  : SET [1:?] OF classification;
END_ENTITY;
```

  </p>
</details>

[kind_of_relationship_with_signature]: kind_of_relationship_with_signature
[classification]: classification
