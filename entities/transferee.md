# Transferee

> A [`state_of_party`][1] and [`participant`][2] receiving ownership in a [`transfer_of_ownership`][3].

## Attributes

- `participant_in`: A `participant_in` relationship type where a `transferee` is a `participant_in` one or more [`transfer_of_ownership`][3].

## EXPRESS Specification

![Diagram 36](../diagrams/diagram_36.png)

### Schema

```
ENTITY transferee
  SUBTYPE OF(state_of_party, participant);
    SELF\participant.participant_in : SET [1:?] OF transfer_of_ownership;
END_ENTITY;
```

[1]: state_of_party.md
[2]: participant.md
[3]: transfer_of_ownership.md
