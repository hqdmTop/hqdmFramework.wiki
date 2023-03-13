# Owner

> A [`state_of_party`][1] that is also a [`participant`][2] that is a `participant_in` an [`ownership`][3].

## Attributes

- `participant_in`: A `participant_in` relationship type where an `owner` is a `participant_in` exactly one [`ownership`][3].

## EXPRESS Specification

![Diagram 35](../diagrams/diagram_35.png)

### Schema

```
ENTITY owner
  SUBTYPE OF(state_of_party, participant);
    SELF\participant.participant_in : SET [1:1] OF ownership;
END_ENTITY;
```

[1]: state_of_party.md
[2]: participant.md
[3]: ownership.md
