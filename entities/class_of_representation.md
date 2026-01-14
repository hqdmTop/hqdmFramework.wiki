---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#class_of_representation
name: class_of_representation
description: A [[class_of_association]] that is [[representation_by_sign]] or any of its subsets.
supertypes:
  - "[[class_of_association]]"
subtypes:
  - "[[representation_by_pattern]]"
category: class
aliases:
  - Class of Representation
tags:
  - Class
---

# Class of Representation

> A [`class_of_association`][class_of_association] that is [`representation_by_sign`][representation_by_sign] or any of its subsets

## Subtypes

- [`representation_by_pattern`][representation_by_pattern]

## EXPRESS Specification

![Diagram 45](diagrams/diagram_45.png)

### Schema

```
ENTITY class_of_representation;
  SUBTYPE OF (class_of_association);
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY class_of_representation;
  SUBTYPE OF (class_of_association);
END_ENTITY;
```

  </p>
</details>

[class_of_association]: class_of_association
[representation_by_sign]: representation_by_sign
[representation_by_pattern]: representation_by_pattern
