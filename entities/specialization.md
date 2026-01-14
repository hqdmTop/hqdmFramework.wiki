---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#specialization
name: specialization
description: A [[relationship]] where each `member__of` the subclass is a `member__of` the superclass.
supertypes:
  - "[[relationship]]"
superclass: "[[class]]"
subclass: "[[class]]"
category: entity
aliases:
  - Specialization
---

# Specialization

> A [`relationship`][relationship] where each `member__of` the subclass is a `member__of` the superclass.

## Attributes

- `superclass`: A relationship type where each `specialization` has exactly one [`class`][class] as `superclass`.
- `subclass`: A relationship type where each `specialization` has exactly one [`class`][class] as `subclass`.

## EXPRESS Specification

![Diagram 2](diagrams/diagram_02.png)

### Schema

```
ENTITY specialization
  SUBTYPE OF(relationship);
    superclass : class;
    subclass   : class;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY specialization;
  ENTITY thing;
    member__of : OPTIONAL SET [1:?] OF class;
  ENTITY abstract_object;
  ENTITY relationship;
    member_of  : OPTIONAL SET [1:?] OF class_of_relationship;
  ENTITY specialization;
    superclass : class;
    subclass   : class;
END_ENTITY;
```

  </p>
</details>

[relationship]: relationship
[class]: class
