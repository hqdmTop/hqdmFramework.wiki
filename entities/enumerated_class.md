---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#enumerated_class
name: enumerated_class
description: A [[class]] where each `member__of` the [[class]] is known.
supertypes:
  - "[[class]]"
category: class
aliases:
  - Enumerated Class
tags:
  - Class
---

# Enumerated Class

> A [`class`][class] where each `member__of` the [`class`][class] is known.

## EXPRESS Specification

![Diagram 2](diagrams/diagram_02.png)

### Schema

```
ENTITY enumerated_class
  SUBTYPE OF(class);
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY enumerated_class;
  ENTITY thing;
    member__of     : OPTIONAL SET [1:?] OF class;
  ENTITY abstract_object;
  ENTITY class;
    member_of      : OPTIONAL SET [1:?] OF class_of_class;
    has_superclass : OPTIONAL SET [1:?] OF class;
  ENTITY enumerated_class;
END_ENTITY;
```

  </p>
</details>

[class]: class
[file]: file
