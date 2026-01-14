---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#class_of_abstract_object
name: class_of_abstract_object
description: A [[class]] that is [[abstract_object]] or any its subsets.
supertypes:
  - "[[class]]"
subtypes:
  - "[[class_of_class]]"
category: class
aliases:
  - Class of Abstract Object
tags:
  - Class
---

# Class of Abstract Object

> A [`class`][class] that is [`abstract_object`][abstract_object] or any its subsets.

## Subtypes

- [`class_of_class`][class_of_class]
- [`class_of_relationship`][class_of_relationship]

## EXPRESS Specification

![Diagram 2](diagrams/diagram_02.png)

### Schema

```
ENTITY class_of_abstract_object
  SUPERTYPE OF (ONEOF(class_of_relationship, class_of_class))
  SUBTYPE OF(class);
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY class_of_abstract_object;
  ENTITY thing;
    member__of     : OPTIONAL SET [1:?] OF class;
  ENTITY abstract_object;
  ENTITY class;
    member_of      : OPTIONAL SET [1:?] OF class_of_class;
    has_superclass : OPTIONAL SET [1:?] OF class;
  ENTITY class_of_abstract_object;
END_ENTITY;
```

  </p>
</details>

[class]: class
[abstract_object]: abstract_object
[class_of_class]: class_of_class
[class_of_relationship]: class_of_relationship
