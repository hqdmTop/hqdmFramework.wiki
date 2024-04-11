# Relationship

> An [`abstract_object`][1] that is what one thing has to do with one or more others.

## Attributes

- `member_of` : A `member_of` relationship type where a `relationship` is a `member_of` a [`class_of_relationship`][2].

## Subtypes

- [`aggregation`][3]
- [`classification`][4]
- [`defined_relationship`][5]
- [`function_`][6]
- [`specialization`][7]

## EXPRESS Specification

![Diagram 3](../diagrams/diagram_03.png)

### Schema

```
ENTITY relationship
  ABSTRACT
  SUPERTYPE OF (ONEOF(classification, aggregation, specialization, defined_relationship, function_))
  SUBTYPE OF (abstract_object);
    member_of: OPTIONAL SET [1:?] OF class_of_relationship;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY relationship;
  ENTITY thing;
    member__of : OPTIONAL SET [1:?] OF class;
  ENTITY abstract_object;
  ENTITY relationship;
    member_of  : OPTIONAL SET [1:?] OF class_of_relationship;
END_ENTITY;
```

  </p>
</details>

[1]: abstract_object
[2]: class_of_relationship
[3]: aggregation
[4]: classification
[5]: defined_relationship
[6]: function_
[7]: specialization
