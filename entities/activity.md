# Activity

> An [`individual`][1] that consists of its participants and causes some [`event`][2].

## Attributes

- `references`: A relationship type where an `activity` may reference one or more [`thing`][3].
- `determines`: A relationship type where an `activity` may determine one or more [`thing`][3] to be the case.
- `causes`: A relationship type where each `activity` is the cause of one or more [`event`][2].
- `member_of`: A `member_of` relationship type where an `activity` may be a `member_of` one or more [`class_of_activity`][4].
- `part_of`: A `part_of` relationship type where one `activity` may be a `part_of` one or more others.
- `member_of_kind`: A `member_of_kind` relationship type where each `activity` is a `member_of` one or more [`kind_of_activity`][5].
- `consists_of`: A `consists_of` relationship type where an `activity` may `consists_of` one or more other `activity`.
- `consists_of_participant`: A `consists_of` relationship type where an `activity` `consists_of` one or more [`participant`s][6].

## Subtypes

- [`socially_constructed_activity`][7]

## EXPRESS Specification

![Diagram 14](diagrams/diagram_14.png)

### Schema

```
ENTITY activity
  SUBTYPE OF (individual, state_of_activity);
    references                     : OPTIONAL SET [1:?] OF thing;
    determines                     : OPTIONAL SET [1:?] OF thing;
    causes                         : SET [1:?] OF event;
    SELF\individual.member_of      : OPTIONAL SET [1:?] OF class_of_activity;
    part_of                        : OPTIONAL SET [1:?] OF activity;
    SELF\individual.member_of_kind : SET [1:?] OF kind_of_activity;
  INVERSE
    consists_of                    : SET OF activity FOR part_of;
    consists_of_participant        : SET [1:?] OF participant FOR participant_in;
END_ENTITY;
```

[1]: individual
[2]: event
[3]: thing
[4]: class_of_activity
[5]: kind_of_activity
[6]: participant
[7]: socially_constructed_activity
