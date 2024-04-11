# Class of Individual

> A [`class_of_state`][1] that is [`individual`][2] or any of its subsets.

Note: Only classes that necessarily apply to an [`individual`][2] for the whole of its life are valid members. Others are members of [`class_of_state`][1] and apply to the [`state`][3] that is the [`individual`][2] for the period of time that the class applies for.

## Subtypes

- [`class_of_activity`][4]
- [`class_of_association`][5]
- [`class_of_intentionally_constructed_object`][6]
- [`class_of_physical_object`][7]
- [`class_of_possible_world`][8]
- [`kind_of_individual`][9]

## EXPRESS Specification

![Diagram 6](../diagrams/diagram_06.png)

### Schema

```
ENTITY class_of_individual
  SUBTYPE OF(class_of_state);
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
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
  ENTITY class_of_individual;
END_ENTITY;
```

  </p>
</details>

[1]: class_of_state
[2]: individual
[3]: state
[4]: class_of_activity
[5]: class_of_association
[6]: class_of_intentionally_constructed_object
[7]: class_of_physical_object
[8]: class_of_possible_world
[9]: kind_of_individual
