# Asset

> A [`state_of_physical_object`][1] that is also a [`participant`][2] that is the `participant_in` an [`ownership`][3] that is owned.

## Attributes

- `participant_in`: A `participant_in` relationship type where an `asset` is a `participant_in` exactly one [`ownership`][3].

## Subtypes

- [`money_asset`][4]

## EXPRESS Specification

![Diagram 35](diagrams/diagram_35.png)

### Schema

```
ENTITY asset
  SUBTYPE OF(participant);
    SELF\participant.participant_in : SET [1:1] OF ownership;
END_ENTITY;
```

[1]: state_of_physical_object
[2]: participant
[3]: ownership
[4]: money_asset
