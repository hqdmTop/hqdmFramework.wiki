# Possible World

> An [`individual`][1] that is a complete spatio-temporal history of some possible world.

## Attributes

- `member_of`: A `member_of` relationship type where a `possible_world` may be a `member_of` one or more [`class_of_possible_world`][2].

## Subtypes

- [`plan`][3]

## EXPRESS Specification

![Diagram 11](diagrams/diagram_11.png)

### Schema

```
ENTITY possible_world
  SUBTYPE OF(individual, period_of_time);
    SELF\individual.member_of : OPTIONAL SET [1:?] OF class_of_possible_world;
END_ENTITY;
```

[1]: individual
[2]: class_of_possible_world
[3]: plan
