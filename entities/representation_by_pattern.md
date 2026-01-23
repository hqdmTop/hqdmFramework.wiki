---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#representation_by_pattern
name: representation_by_pattern
description: A [[class_of_representation]] where the [[sign]] in all the members are members of the [[pattern]] specified.
supertypes:
  - "[[class_of_representation]]"
subtypes:
  - "[[definition]]"
  - "[[description]]"
  - "[[identification]]"
represented: "[[thing]]"
consists_of_by_class: "[[pattern]]"
consists_of_in_members: "[[recognizing_language_community]]"
category: state
aliases:
  - Representation by Pattern
tags:
  - Class
---

# Representation by Pattern

> A [`class_of_representation`][class_of_representation] where the [`sign`][sign] in all the members are members of the [`pattern`][pattern] specified.

## Attributes

- `represented`: A relationship type where the [`thing`][thing] is represented by each `member_of` the `representation_by_pattern`.
- `consists_of_by_class`: A `consists_of_by_class` relationship type where a `member_of` the `representation_by_pattern` has a [`sign`][sign] that is a `member_of` the [`pattern`][pattern].
- `consists_of_in_members`: A relationship type where a [`recognizing_language_community`][recognizing_language_community] is a `participant_in` each `member_of` one or more `representation_by_pattern`.

## Subtypes

- [`definition`][definition]
- [`description`][description]
- [`identification`][identification]

## EXPRESS Specification

![Diagram 45](diagrams/diagram_45.png)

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

[class_of_representation]: class_of_representation
[sign]: sign
[pattern]: pattern
[recognizing_language_community]: recognizing_language_community
[definition]: definition
[description]: description
[identification]: identification
