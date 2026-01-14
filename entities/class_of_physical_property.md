# Class of Physical Property

> A [`class_of_class_of_spatio_temporal_extent`][class_of_class_of_spatio_temporal_extent] that is [`physical_property`][physical_property] or any of its subsets.

## Subtypes

- [`class_of_physical_quantity`][class_of_physical_quantity]
- [`kind_of_physical_property`][kind_of_physical_property]

## EXPRESS Specification

![Diagram 12](diagrams/mermaid/diagram_12.md)

### Schema

```
ENTITY class_of_physical_property
  SUBTYPE OF(class_of_class_of_spatio_temporal_extent);
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY class_of_physical_property;
  ENTITY thing;
    member__of     : OPTIONAL SET [1:?] OF class;
  ENTITY abstract_object;
  ENTITY class;
    member_of      : OPTIONAL SET [1:?] OF class_of_class;
    has_superclass : OPTIONAL SET [1:?] OF class;
  ENTITY class_of_abstract_object;
  ENTITY class_of_class;
  ENTITY class_of_class_of_spatio_temporal_extent;
  ENTITY class_of_physical_property;
END_ENTITY;
```

  </p>
</details>

[class_of_class_of_spatio_temporal_extent]: class_of_class_of_spatio_temporal_extent
[physical_property]: physical_property
[class_of_physical_quantity]: class_of_physical_quantity
[kind_of_physical_property]: kind_of_physical_property
