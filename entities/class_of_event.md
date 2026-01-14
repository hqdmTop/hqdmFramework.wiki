# Class of Event

> A [`class_of_spatio_temporal_extent`][class_of_spatio_temporal_extent] that is [`event`][event] or any of its possible subsets.

## Subtypes

- [`class_of_point_in_time`][class_of_point_in_time]

## EXPRESS Specification

![Diagram 5](diagrams/mermaid/diagram_05.md)

### Schema

```
ENTITY class_of_event
  SUBTYPE OF(class_of_spatio_temporal_extent);
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY class_of_event;
  ENTITY thing;
    member__of            : OPTIONAL SET [1:?] OF class;
  ENTITY abstract_object;
  ENTITY class;
    member_of             : OPTIONAL SET [1:?] OF class_of_class;
    has_superclass        : OPTIONAL SET [1:?] OF class;
  ENTITY class_of_spatio_temporal_extent;
    member_of_            : OPTIONAL SET [1:?] OF class_of_class_of_spatio_temporal_extent;
    part__of_by_class     : OPTIONAL SET [1:?] OF class_of_spatio_temporal_extent;
  INVERSE
    consists__of_by_class : SET [1:?] OF class_of_spatio_temporal_extent FOR part__of_by_class;
  ENTITY class_of_event;
END_ENTITY;
```

  </p>
</details>

[class_of_spatio_temporal_extent]: class_of_spatio_temporal_extent
[event]: event
[class_of_point_in_time]: class_of_point_in_time
