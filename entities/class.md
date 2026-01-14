---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#class
name: class
description: An [[abstract_object]] that has members and whose identity is defined by its membership.
supertypes:
  - "[[abstract_object]]"
subtypes:
  - "[[class_of_abstract_object]]"
  - "[[class_of_spatio_temporal_extent]]"
  - "[[enumerated_class]]"
member_of: "[[class_of_class]]"
has_superclass: "[[class]]"
category: class
aliases:
  - Class
tags:
  - Class
---

# Class

> An [`abstract_object`][abstract_object] that has members and whose identity is defined by its membership.

## Attributes

- `member_of`: A `member_of` relationship type where a class may be a `member_of` one or more [`class_of_class`][class_of_class].
- `has_superclass`: A relationship type where each `member_of` the `class` is a `member_of` the superclass.

## Subtypes

- [`class_of_abstract_object`][class_of_abstract_object]
- [`class_of_spatio_temporal_extent`][class_of_spatio_temporal_extent]
- [`enumerated_class`][enumerated_class]

## EXPRESS Specification

![Diagram 2](diagrams/diagram_02.png)

### Schema

```
ENTITY class
  SUPERTYPE OF (ONEOF(class_of_spatio_temporal_extent, class_of_abstract_object) ANDOR enumerated_class)
  SUBTYPE OF(abstract_object);
    member_of      : OPTIONAL SET [1:?] OF class_of_class;
    has_superclass : OPTIONAL SET [1:?] OF class;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY class;
  ENTITY thing;
        member__of     : OPTIONAL SET [1:?] OF class;
  ENTITY abstract_object;
  ENTITY class;
        member_of      : OPTIONAL SET [1:?] OF class_of_class;
        has_superclass : OPTIONAL SET [1:?] OF class;
END_ENTITY;
```

  </p>
</details>

[abstract_object]: abstract_object
[class_of_class]: class_of_class
[class_of_abstract_object]: class_of_abstract_object
[class_of_spatio_temporal_extent]: class_of_spatio_temporal_extent
[enumerated_class]: enumerated_class
