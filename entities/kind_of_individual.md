# Kind of Individual

> A [`class_of_individual`][1] where all the members possess attributes in common.

## Subtypes

- [`kind_of_activity`][4]
- [`kind_of_association`][5]
- [`kind_of_intentionally_constructed_object`][2]
- [`kind_of_physical_object`][3]

## EXPRESS Specification

![Diagram 9](diagrams/diagram_09.png)

### Schema

```
ENTITY kind_of_individual
  SUBTYPE OF(class_of_individual);
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY kind_of_individual;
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
  ENTITY kind_of_individual;
END_ENTITY;
```

  </p>
</details>

[1]: class_of_individual
[2]: kind_of_intentionally_constructed_object
[3]: kind_of_physical_object
[4]: kind_of_activity
[5]: kind_of_association
