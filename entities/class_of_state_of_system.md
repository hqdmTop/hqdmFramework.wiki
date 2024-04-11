# Class of State of System

> A [`class_of_state_of_ordinary_physical_object`][1] that is [`state_of_system`][2] or any of its subsets.

## Subtypes

- [`class_of_state_of_biological_system`][3]
- [`class_of_state_of_functional_system`][4]
- [`class_of_state_of_party`][5]
- [`class_of_system`][6]

## EXPRESS Specification

![Diagram 17](../diagrams/diagram_17.png)

### Schema

```
ENTITY class_of_state_of_system
  SUBTYPE OF(class_of_state_of_ordinary_physical_object);
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY class_of_state_of_system;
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
  ENTITY class_of_state_of_physical_object;
  ENTITY class_of_state_of_ordinary_physical_object;
  ENTITY class_of_state_of_system;
END_ENTITY;
```

  </p>
</details>

[1]: class_of_state_of_ordinary_physical_object
[2]: state_of_system
[3]: class_of_state_of_biological_system
[4]: class_of_state_of_functional_system
[5]: class_of_state_of_party
[6]: class_of_system
