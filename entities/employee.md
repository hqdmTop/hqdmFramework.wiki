# Employee

> A [`state_of_person`][1] that is a `participant_in` an [`employment`][2].

## Attributes

- `participant_in`: A `participant_in` relationship type where an `employee` is a `participant_in` exactly one [`employment`][2].

## EXPRESS Specification

![Diagram 32](../diagrams/diagram_32.png)

### Schema

```
ENTITY employee
  SUBTYPE OF(state_of_person, participant);
    SELF\participant.participant_in : SET [1:1] OF employment;
END_ENTITY;
```

[1]: state_of_person.md
[2]: employment.md
