---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#identification
name: identification
description: A [[representation_by_pattern]] that is a surrogate for the [[thing]] represented.
supertypes:
  - "[[representation_by_pattern]]"
subtypes:
  - "[[identification_of_physical_quantity]]"
category: state
aliases:
  - Identification
tags:
  - Class
---

# Identification

> A [`representation_by_pattern`][representation_by_pattern] that is a surrogate for the [`thing`][thing] represented.

## Subtypes

- [`identification_of_physical_quantity`][identification_of_physical_quantity]

## EXPRESS Specification

![Diagram 45](diagrams/diagram_45.png)

### Schema

```
ENTITY identification
  SUBTYPE OF(representation_by_pattern);
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY identification;
  ENTITY class_of_representation;
  ENTITY representation_by_pattern;
    represented            : SET [1:?] OF thing;
    consists_of_by_class   : SET [1:1] OF pattern;
    consists_of_in_members : SET [1:?] OF recognizing_language_community;
  ENTITY identification;
END_ENTITY;
```

  </p>
</details>

[representation_by_pattern]: representation_by_pattern
[thing]: thing
[identification_of_physical_quantity]: identification_of_physical_quantity
