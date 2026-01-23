---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#definition
name: definition
description: A [[representation_by_pattern]] that defines a [[class]].
supertypes:
  - "[[representation_by_pattern]]"
represented: "[[class]]"
category: class
aliases:
  - Definition
tags:
  - Class
---

# Definition

> A [`representation_by_pattern`][representation_by_pattern] that defines a [`class`][class].

## Attributes

- `represented`: A relationship type where exactly one [`class`][class] is defined by the `definition`.

## EXPRESS Specification

![Diagram 45](diagrams/diagram_45.png)

### Schema

```
ENTITY definition
  SUBTYPE OF(representation_by_pattern);
    SELF\representation_by_pattern.represented : SET [1:1] OF class;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY definition;
  ENTITY class_of_representation;
  ENTITY representation_by_pattern;
    consists_of_by_class   : SET [1:1] OF pattern;
    consists_of_in_members : SET [1:?] OF recognizing_language_community;
  ENTITY definition;
    represented            : SET [1:1] OF class;
END_ENTITY;
```

  </p>
</details>

[representation_by_pattern]: representation_by_pattern
[class]: class
