# Installed Object

> A [`state_of_ordinary_physical_object`][1] that is also a [`state_of_system_component`][2] that is a `temporal_part_of` an [`ordinary_physical_object`][3] from when it is installed as a [`system_component`][4] to when it is removed.

## Attributes

- `member_of`: A `member_of` relationship type where an `installed_object` may be a `member_of` one or more [`class_of_installed_object`][5].

## Subtypes

- [`in_place_biological_component`][6]
- [`installed_functional_system_component`][7]
- [`person_in_position`][8]

## EXPRESS Specification

![Diagram 19](../diagrams/diagram_19.png)

### Schema

```
ENTITY installed_object
  SUBTYPE OF(state_of_ordinary_physical_object, state_of_system_component);
    SELF\state_of_ordinary_physical_object.member_of : OPTIONAL SET [1:?] OF class_of_installed_object;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY installed_object;
  ENTITY thing;
    member__of             : OPTIONAL SET [1:?] OF class;
  ENTITY spatio_temporal_extent;
    part__of               : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    beginning              : OPTIONAL event;
    ending                 : OPTIONAL event;
    part_of_possible_world : SET [1:?] OF possible_world;
    temporal__part_of      : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    aggregated_into        : OPTIONAL SET [1:?] OF spatio_temporal_extent;
  INVERSE
    consists__of           : SET OF spatio_temporal_extent FOR part__of;
  ENTITY state;
  ENTITY state_of_physical_object;
  ENTITY state_of_ordinary_physical_object;
    temporal_part_of       : OPTIONAL SET [1:?] OF ordinary_physical_object;
  ENTITY thing;
    member__of             : OPTIONAL SET [1:?] OF class;
  ENTITY spatio_temporal_extent;
    part__of               : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    beginning              : OPTIONAL event;
    ending                 : OPTIONAL event;
    part_of_possible_world : SET [1:?] OF possible_world;
    temporal__part_of      : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    aggregated_into        : OPTIONAL SET [1:?] OF spatio_temporal_extent;
  INVERSE
    consists__of           : SET OF spatio_temporal_extent FOR part__of;
  ENTITY state;
  ENTITY state_of_physical_object;
  ENTITY state_of_system_component;
    temporal_part_of       : OPTIONAL SET [1:?] OF system_component;
    member_of              : OPTIONAL SET [1:?] OF class_of_state_of_system_component;
  ENTITY installed_object;
    member_of              : OPTIONAL SET [1:?] OF class_of_installed_object;
END_ENTITY;
```

  </p>
</details>

[1]: state_of_ordinary_physical_object
[2]: state_of_system_component
[3]: ordinary_physical_object
[4]: system_component
[5]: class_of_installed_object
[6]: in_place_biological_component
[7]: installed_functional_system_component
[8]: person_in_position
