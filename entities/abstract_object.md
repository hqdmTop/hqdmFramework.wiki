---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#abstract_object
name: abstract_object
description: A [[thing]] that does not exist in space or time.
supertypes:
  - "[[thing]]"
subtypes:
  - "[[class]]"
  - "[[relationship]]"
category: entity
aliases:
  - Abstract Object
---

# Abstract Object

> A [`thing`][thing] that does not exist in space or time.

## Subtypes

- [`class`][class]
- [`relationship`][relationship]

## EXPRESS Specification

![Diagram 1](diagrams/diagram_01.png)

### Schema

```
ENTITY abstract_object
  SUPERTYPE OF (ONEOF(class, relationship))
  SUBTYPE OF(thing);
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY abstract_object;
 ENTITY thing;
    member__of : OPTIONAL SET [1:?] OF class;
  ENTITY abstract_object;
END_ENTITY;
```

  </p>
</details>

[thing]: thing
[class]: class
[relationship]: relationship
