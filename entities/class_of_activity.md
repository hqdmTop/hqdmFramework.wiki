# Class of Activity

> A [`class_of_individual`][class_of_individual] and a [`class_of_state_of_activity`][class_of_state_of_activity] that is [`activity`][activity] or any of its possible subsets.

## Subtypes

- [`class_of_socially_constructed_activity`][class_of_socially_constructed_activity]
- [`kind_of_activity`][kind_of_activity]

## EXPRESS Specification

![Diagram 16](diagrams/mermaid/diagram_16.md)

### Schema

```
ENTITY class_of_activity
  SUBTYPE OF(class_of_individual, class_of_state_of_activity);
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY class_of_activity;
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
  ENTITY class_of_state;
  ENTITY class_of_individual;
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
  ENTITY class_of_state;
  ENTITY class_of_state_of_activity;
  ENTITY class_of_activity;
END_ENTITY;
```

  </p>
</details>

[class_of_individual]: class_of_individual
[class_of_state_of_activity]: class_of_state_of_activity
[activity]: activity
[class_of_socially_constructed_activity]: class_of_socially_constructed_activity
[kind_of_activity]: kind_of_activity
