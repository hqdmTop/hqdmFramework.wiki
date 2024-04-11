# Class of Event

> A [`class_of_spatio_temporal_extent`][1] that is [`event`][2] or any of its possible subsets.

## Subtypes

- [`class_of_point_in_time`][3]

## EXPRESS Specification

![Diagram 5](../diagrams/diagram_05.png)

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

[1]: class_of_spatio_temporal_extent
[2]: event
[3]: class_of_point_in_time
