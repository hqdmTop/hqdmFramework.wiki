---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#classification
name: classification
description: A [[relationship]] where a [[thing]] is a member of a [[class]].
supertypes:
  - "[[relationship]]"
classifier: "[[class]]"
member: "[[thing]]"
category: entity
aliases:
  - Classification
---

# Classification

> A [`relationship`][relationship] where a [`thing`][thing] is a member of a [`class`][class].

Note: This entity type is replicated as the `member__of` relationship.

## Attributes

- `classifier`: A relationship type where a `classification` has exactly one `classifier`.
- `member`: A relationship type where a `classification` has exactly one `member`.

## EXPRESS Specification

![Diagram 2](diagrams/diagram_02.png)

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

[relationship]: relationship
[thing]: thing
[class]: class
