# Relationship

> An [`abstract_object`][abstract_object] that is what one thing has to do with one or more others.

## Attributes

- `member_of`: A `member_of` relationship type where a `relationship` is a `member_of` a [`class_of_relationship`][class_of_relationship].

## Subtypes

- [`aggregation`][aggregation]
- [`classification`][classification]
- [`defined_relationship`][defined_relationship]
- [`function_`][function_]
- [`specialization`][specialization]

## EXPRESS Specification

![Diagram 3](diagrams/mermaid/diagram_03.md)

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

[abstract_object]: abstract_object
[class_of_relationship]: class_of_relationship
[aggregation]: aggregation
[classification]: classification
[defined_relationship]: defined_relationship
[function_]: function_
[specialization]: specialization
