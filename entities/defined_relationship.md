---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#defined_relationship
name: defined_relationship
description: A [[relationship]] that is defined by a [[kind_of_relationship_with_signature]].
supertypes:
  - "[[relationship]]"
member_of_kind: "[[kind_of_relationship_with_signature]]"
involves: "[[classification]]"
category: entity
aliases:
  - Defined Relationship
---

# Defined Relationship

> A [`relationship`][relationship] that is defined by a [`kind_of_relationship_with_signature`][kind_of_relationship_with_signature].

## Attributes

- `member_of_kind`: A `member_of` relationship type where each `defined_relationship` is a `member_of` exactly one [`kind_of_relationship_with_signature`][kind_of_relationship_with_signature].
- `involves`: A meta-relationship type where the [`classification`][classification] of some thing in a role is involved in a relationship.

## EXPRESS Specification

![Diagram 3](diagrams/diagram_03.png)

### Schema

```
ENTITY defined_relationship
  SUBTYPE OF(relationship);
    member_of_kind : SET [1:1] OF kind_of_relationship_with_signature;
    involves       : BAG [2:?] OF classification;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY defined_relationship;
  ENTITY thing;
    member__of     : OPTIONAL SET [1:?] OF class;
  ENTITY abstract_object;
  ENTITY relationship;
    member_of      : OPTIONAL SET [1:?] OF class_of_relationship;
  ENTITY defined_relationship;
    member_of_kind : SET [1:1] OF kind_of_relationship_with_signature;
    involves       : BAG [2:?] OF classification;
END_ENTITY;
```

  </p>
</details>

[relationship]: relationship
[kind_of_relationship_with_signature]: kind_of_relationship_with_signature
[classification]: classification
