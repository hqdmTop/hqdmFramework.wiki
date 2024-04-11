# Employment

> An [`association`][1] that consists of an [`employer`][2] and an [`employee`][3] where the [`employer`][2] pays the [`employee`][3] to work for them.

## Attributes

- `consists_of_participant`: A `consists_of_participant` relationship type where an employment consists of exactly one [`employer`][2].
- `consists_of_participant_`: A `consists_of_participant` relationship type where an employment consists of exactly one [`employee`][3].

## EXPRESS Specification

![Diagram 32](../diagrams/diagram_32.png)

### Schema

```
ENTITY employment
  SUBTYPE OF(association);
  INVERSE
    SELF\association.consists_of_participant : SET [1:1] OF employer FOR participant_in;
    consists_of_participant_                 : SET [1:1] OF employee FOR participant_in;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY employment;
  ENTITY thing;
    member__of               : OPTIONAL SET [1:?] OF class;
  ENTITY spatio_temporal_extent;
    part__of                 : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    beginning                : OPTIONAL event;
    ending                   : OPTIONAL event;
    part_of_possible_world   : SET [1:?] OF possible_world;
    temporal__part_of        : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    aggregated_into          : OPTIONAL SET [1:?] OF spatio_temporal_extent;
  INVERSE
    consists__of             : SET OF spatio_temporal_extent FOR part__of;
  ENTITY state;
  ENTITY individual;
  ENTITY thing;
    member__of               : OPTIONAL SET [1:?] OF class;
  ENTITY spatio_temporal_extent;
    part__of                 : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    beginning                : OPTIONAL event;
    ending                   : OPTIONAL event;
    part_of_possible_world   : SET [1:?] OF possible_world;
    temporal__part_of        : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    aggregated_into          : OPTIONAL SET [1:?] OF spatio_temporal_extent;
  INVERSE
    consists__of             : SET OF spatio_temporal_extent FOR part__of;
  ENTITY state;
  ENTITY state_of_association;
    temporal_part_of         : OPTIONAL SET [1:?] OF association;
    member_of                : OPTIONAL SET [1:?] OF class_of_state_of_association;
  ENTITY association;
    member_of                : OPTIONAL SET [1:?] OF class_of_association;
    member_of_kind           : SET [1:?] OF kind_of_association;
  ENTITY employment;
  INVERSE
    consists_of_participant  : SET [1:1] OF employer FOR participant_in;
    consists_of_participant_ : SET [1:1] OF employee FOR participant_in;
END_ENTITY;
```

  </p>
</details>

[1]: association
[2]: employer
[3]: employee
