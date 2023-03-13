# Recognizing Language Community

> A [`state_of_language_community`][1] that recognizes what a [`pattern`][2] is intended to represent.

## Attributes

- `participant_in` : A `participant_in` relationship type where a `recognizing_language_community` is a `participant_in` one or more [`representation_by_sign`][3].

## EXPRESS Specification

![Diagram 45](../diagrams/diagram_45.png)

### Schema

```
ENTITY recognizing_language_community
  SUBTYPE OF(state_of_language_community, participant);
    SELF\participant.participant_in : OPTIONAL SET [1:?] OF representation_by_sign;
END_ENTITY;
```

[1]: state_of_language_community.md
[2]: pattern.md
[3]: representation_by_sign.md
