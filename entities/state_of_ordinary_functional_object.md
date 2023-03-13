# State of Ordinary Functional Object

> Any [`state_of_functional_object`][1] that is also a [`state_of_ordinary_physical_object`][2].

## Attributes

- `temporal_part_of`: A `temporal_part_of` relationship type where a `state_of_ordinary_functional_object` may be a temporal part of one or more [`ordinary_functional_object`][3].
- `member_of`: A `member_of` relationship type where a `state_of_ordinary_functional_object` may be a `member_of` one or more [`class_of_state_of_ordinary_functional_object`][4].

## EXPRESS Specification

![Diagram 27](../diagrams/diagram_27.png)

### Schema

```
ENTITY state_of_ordinary_functional_object
  SUBTYPE OF(state_of_functional_object, state_of_ordinary_physical_object);
    SELF\state_of_functional_object.temporal_part_of : OPTIONAL SET [1:?] OF ordinary_functional_object;
    SELF\state_of_functional_object.member_of        : OPTIONAL SET [1:?] OF class_of_state_of_ordinary_functional_object;
END_ENTITY;
```

[1]: state_of_functional_object.md
[2]: state_of_ordinary_physical_object.md
[3]: ordinary_functional_object.md
[4]: class_of_state_of_ordinary_functional_object.md
