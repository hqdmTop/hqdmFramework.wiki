# Transferor

> A [`state_of_party`][1] that is also a [`participant`][2] that is a `temporal_part_of` an [`owner`][3] that is a `participant_in` one or more [`transfers_of_ownership`][4].

## Attributes

- `temporal_part_of`: A `temporal_part_of` relationship type where a `transferor` is a `temporal_part_of` exactly one [`owner`][3].
- `participant_in`: A `participant_in` relationship type where a `transferor` is `participant_in` one or more [`transfer_of_ownership`][4].

## EXPRESS Specification

![Diagram 36](../diagrams/diagram_36.png)

### Schema

```
ENTITY transferor
  SUBTYPE OF(state_of_party, participant);
    SELF\state_of_party.temporal_part_of : OPTIONAL SET [1:1] OF owner;
    SELF\participant.participant_in      : SET [1:?] OF transfer_of_ownership;
END_ENTITY;
```

[1]: state_of_party.md
[2]: participant.md
[3]: owner.md
[4]: transfer_of_ownership.md
