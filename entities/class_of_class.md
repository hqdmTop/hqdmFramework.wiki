# Class of Class

> A [`class`][class] that is [`class`][class] or any of its subsets.

Note: More formally this means that any `member_of` the powerset of [`class`][class] is a valid `member_of` `class_of_class`.

## Subtypes

- [`class_of_class_of_spatio_temporal_extent`][class_of_class_of_spatio_temporal_extent]

## EXPRESS Specification

![Diagram 2](diagrams/mermaid/diagram_02.md)

### Schema

```
ENTITY class_of_class
  SUBTYPE OF(class_of_abstract_object);
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY class_of_class;
  ENTITY thing;
    member__of     : OPTIONAL SET [1:?] OF class;
  ENTITY abstract_object;
  ENTITY class;
    member_of      : OPTIONAL SET [1:?] OF class_of_class;
    has_superclass : OPTIONAL SET [1:?] OF class;
  ENTITY class_of_abstract_object;
  ENTITY class_of_class;
END_ENTITY;
```

  </p>
</details>

[class]: class
[class_of_class_of_spatio_temporal_extent]: class_of_class_of_spatio_temporal_extent
