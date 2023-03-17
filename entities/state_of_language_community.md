# State of Language Community

> A [`state_of_organization`][1] that is a `temporal_part_of` a [`language_community`][2].

## Attributes

- `temporal_part_of` : A `temporal_part_of` relationship type where a `state_of_language_community` may be a `temporal_part_of` one or more [`language_community`][2].

## Subtypes

- [`language_community`][2]
- [`recognizing_language_community`][3]

## EXPRESS Specification

![Diagram 31](diagrams/diagram_31.png)

### Schema

```
ENTITY state_of_language_community
  SUBTYPE OF(state_of_organization);
    SELF\state_of_organization.temporal_part_of : OPTIONAL SET [1:?] OF language_community;
END_ENTITY;
```

[1]: state_of_organization
[2]: language_community
[3]: recognizing_language_community
