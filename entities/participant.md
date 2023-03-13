# Participant

> A [`state`][1] that is a `participant_in` an [`activity`][2] or [`association`][3].

## Attributes

- `member_of`: A `member_of` relationship type where a `participant` may be a `member_of` one or more [`class_of_participant`][4].
- `member_of_kind`: A `member_of_kind` relationship type where each `participant` is a `member_of` one or more [`role`][5].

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

[1]: state.md
[2]: activity.md
[3]: association.md
[4]: class_of_participant.md
[5]: role.md
