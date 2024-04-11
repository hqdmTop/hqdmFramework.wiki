# Participant

> A [`state`][1] that is a `participant_in` an [`activity`][2] or [`association`][3].

## Attributes

- `member_of`: A `member_of` relationship type where a `participant` may be a `member_of` one or more [`class_of_participant`][4].
- `member_of_kind`: A `member_of_kind` relationship type where each `participant` is a `member_of` one or more [`role`][5].

## Subtypes

- [`asset`][6]
- [`employee`][7]
- [`employer`][8]
- [`owner`][9]
- [`recognizing_language_community`][10]
- [`sign`][11]
- [`transferee`][12]
- [`transferor`][13]

## EXPRESS Specification

![Diagram 15](../diagrams/diagram_15.png)

### Schema

```
ENTITY participant
  SUBTYPE OF(state_of_physical_object);
    SELF\state_of_physical_object.member_of : OPTIONAL SET [1:?] OF class_of_participant;
    member_of_kind                          : SET [1:?] OF role;
    participant_in                          : OPTIONAL SET [1:?] OF participant_in_activity_or_association;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY participant;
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
    temporal_part_of       : OPTIONAL SET [1:?] OF physical_object;
  ENTITY participant;
    member_of              : OPTIONAL SET [1:?] OF class_of_participant;
    member_of_kind         : SET [1:?] OF role;
    participant_in         : OPTIONAL SET [1:?] OF participant_in_activity_or_association;
END_ENTITY;
```

  </p>
</details>

[1]: state
[2]: activity
[3]: association
[4]: class_of_participant
[5]: role
[6]: asset
[7]: emmployee
[8]: employer
[9]: owner
[10]: recognizing_language_community
[11]: sign
[12]: transferee
[13]: transferor
