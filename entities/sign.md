# Sign

> A [`state_of_sign`][1], that is also a [`socially_constructed_object`][2], and a [`participant`][3] that represents some [`thing`][4] for some community in one or more [`representations_by_sign`][5].

## Attributes

- `member_of`: A `member_of` relationship type where a `sign` may be a `member_of` one or more [`class_of_sign`][1].
- `member_of_`: A `member_of` relationship type where a `sign` is a `member_of` one or more [`pattern`][3].
- `participant_in`: A `participant_in` relationship type where a `sign` is a `participant_in` one or more [`representation_by_sign`][5].

## EXPRESS Specification

![Diagram 45](../diagrams/diagram_45.png)

### Schema

```
ENTITY sign
  SUBTYPE OF(socially_constructed_object, state_of_sign, participant);
    SELF\socially_constructed_object.member_of : OPTIONAL SET [1:?] OF class_of_sign;
    member_of_                                 : SET [1:1] OF pattern;
    SELF\participant.participant_in            : SET [1:?] OF representation_by_sign;
END_ENTITY;
```

[1]: state_of_sign.md
[2]: socially_constructed_object.md
[3]: participant.md
[4]: thing.md
[5]: representation_by_sign.md
