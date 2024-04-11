# Representation by Pattern

> A [`class_of_representation`][1] where the [`sign`][2] in all the members are members of the [`pattern`][3] specified.

## Attributes

- `represented`: A relationship type where the [`thing`][4] is represented by each `member_of` the `representation_by_pattern`.
- `consists_of_by_class`: A `consists_of_by_class` relationship type where a `member_of` the `representation_by_pattern` has a [`sign`][2] that is a `member_of` the [`pattern`][3].
- `consists_of_in_members`: A relationship type where a [`recognizing_language_community`][4] is a `participant_in` each - `member_of` one or more `representation_by_pattern`.

## Subtypes

- [`definition`][5]
- [`description`][6]
- [`identification`][7]

## EXPRESS Specification

![Diagram 45](../diagrams/diagram_45.png)

### Schema

```
ENTITY representation_by_pattern
  SUBTYPE OF(class_of_representation);
    represented            : SET [1:?] OF thing;
    consists_of_by_class   : SET [1:1] OF pattern;
    consists_of_in_members : SET [1:?] OF recognizing_language_community;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY representation_by_pattern;
  ENTITY class_of_representation;
  ENTITY representation_by_pattern;
    represented            : SET [1:?] OF thing;
    consists_of_by_class   : SET [1:1] OF pattern;
    consists_of_in_members : SET [1:?] OF recognizing_language_community;
END_ENTITY;
```

  </p>
</details>

[1]: class_of_representation
[2]: sign
[3]: pattern
[4]: recognizing_language_community
[5]: definition
[6]: description
[7]: identification
