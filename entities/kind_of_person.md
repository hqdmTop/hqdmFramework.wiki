# Kind of Person

> A [`class_of_person`][1] that is also a [`kind_of_party`][2] whose members are all of the same kind.

## EXPRESS Specification

![Diagram 23](../diagrams/diagram_23.png)

### Schema

```
ENTITY kind_of_person
  SUBTYPE OF(kind_of_party, class_of_person);
END_ENTITY;
```

[1]: class_of_person.md
[2]: kind_of_party.md
