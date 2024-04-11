# Class of Installed Object

> A [`class_of_state_of_system_component`][1] that is also a [`class_of_state_of_ordinary_physical_object`][2] that is [`installed_object`][3] or any of its subsets.

## Subtypes

- [`class_of_in_place_biological_component`][4]
- [`class_of_installed_functional_system_component`][5]
- [`class_of_person_in_position`][6]

## EXPRESS Specification

![Diagram 19](../diagrams/diagram_19.png)

### Schema

```
ENTITY class_of_installed_object
  SUBTYPE OF(class_of_state_of_system_component, class_of_state_of_ordinary_physical_object);
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY class_of_installed_object;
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
  ENTITY class_of_state_of_system_component;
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
  ENTITY class_of_installed_object;
END_ENTITY;
```

  </p>
</details>

[1]: class_of_state_of_system_component
[2]: class_of_state_of_ordinary_physical_object
[3]: installed_object
[4]: class_of_in_place_biological_component
[5]: class_of_installed_functional_system_component
[6]: class_of_person_in_position
