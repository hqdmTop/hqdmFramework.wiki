---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#class_of_relationship
name: class_of_relationship
description: A [[class]] that is [[relationship]] or any of its subsets.
supertypes:
  - "[[class_of_abstract_object]]"
subtypes:
  - "[[kind_of_relationship_with_signature]]"
category: class
aliases:
  - Class of Relationship
tags:
  - Class
---

# Class of Relationship

> A [`class`][class] that is [`relationship`][relationship] or any of its subsets.

## Subtypes

- [`kind_of_relationship_with_signature`][kind_of_relationship_with_signature]

## EXPRESS Specification

![Diagram 3](diagrams/diagram_03.png)

### Schema

```
ENTITY class_of_relationship
  SUBTYPE OF (class_of_abstract_object);
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY class_of_relationship;
  ENTITY thing;
    member__of     : OPTIONAL SET [1:?] OF class;
  ENTITY abstract_object;
  ENTITY class;
    member_of      : OPTIONAL SET [1:?] OF class_of_class;
    has_superclass : OPTIONAL SET [1:?] OF class;
  ENTITY class_of_abstract_object;
  ENTITY class_of_relationship;
END_ENTITY;
```

  </p>
</details>

[class]: class
[relationship]: relationship
[kind_of_relationship_with_signature]: kind_of_relationship_with_signature
