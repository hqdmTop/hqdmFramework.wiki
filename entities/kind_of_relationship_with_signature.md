---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#kind_of_relationship_with_signature
name: kind_of_relationship_with_signature
description: A [[class_of_relationship]] that is a subset of [[defined_relationship]] type where the classifications involved in each [[defined_relationship]] have as classifiers the roles specified by the `kind_of_relationship_with_signature`.
supertypes:
  - "[[class_of_relationship]]"
subtypes:
  - "[[kind_of_relationship_with_restriction]]"
roles: "[[class]]"
category: kind
aliases:
  - Kind of Relationship with Signature
tags:
  - Class
  - Kind
---

# Kind of Relationship with Signature

> A [`class_of_relationship`][class_of_relationship] that is a subset of [`defined_relationship`][defined_relationship] type where the classifications involved in each [`defined_relationship`][defined_relationship] have as classifiers the roles specified by the `kind_of_relationship_with_signature`.

## Attributes

- `roles`: The roles that must be filled by members of a `kind_of_relationship_with_signature`.

## Subtypes

- [`kind_of_relationship_with_restriction`][kind_of_relationship_with_restriction]

## EXPRESS Specification

![Diagram 3](diagrams/diagram_03.png)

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

[class_of_relationship]: class_of_relationship
[defined_relationship]: defined_relationship
[kind_of_relationship_with_restriction]: kind_of_relationship_with_restriction
