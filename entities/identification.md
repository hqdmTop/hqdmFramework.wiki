# Identification

> A [`representation_by_pattern`][1] that is a surrogate for the [`thing`][2] represented.

## Subtypes

- [`identification_of_physical_quantity`][3]

## EXPRESS Specification

![Diagram 45](../diagrams/diagram_45.png)

### Schema

```
ENTITY identification
  SUBTYPE OF(representation_by_pattern);
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY identification;
  ENTITY class_of_representation;
  ENTITY representation_by_pattern;
    represented            : SET [1:?] OF thing;
    consists_of_by_class   : SET [1:1] OF pattern;
    consists_of_in_members : SET [1:?] OF recognizing_language_community;
  ENTITY identification;
END_ENTITY;
```

  </p>
</details>

[1]: representation_by_pattern
[2]: thing
[3]: identification_of_physical_quantity
