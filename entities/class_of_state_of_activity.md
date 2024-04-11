# Class of State of Activity

> A [`class_of_state`][1] that is [`state_of_activity`][2] or any of its subsets.

## Subtypes

- [`class_of_activity`][3]
- [`class_of_state_of_socially_constructed_activity`][4]

## EXPRESS Specification

![Diagram 16](../diagrams/diagram_16.png)

### Schema

```
ENTITY class_of_state_of_activity
  SUBTYPE OF(class_of_state);
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY class_of_state_of_activity;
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
END_ENTITY;
```

  </p>
</details>

[1]: class_of_state
[2]: state_of_activity
[3]: class_of_activity
[4]: class_of_state_of_socially_constructed_activity
