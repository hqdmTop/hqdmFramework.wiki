# Description

> A [`representation_by_pattern`][representation_by_pattern] that describes some [`thing`][thing].

## EXPRESS Specification

![Diagram 45](diagrams/mermaid/diagram_45.md)

### Schema

```
ENTITY description
  SUBTYPE OF(representation_by_pattern);
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY description;
  ENTITY class_of_representation;
  ENTITY representation_by_pattern;
    represented            : SET [1:?] OF thing;
    consists_of_by_class   : SET [1:1] OF pattern;
    consists_of_in_members : SET [1:?] OF recognizing_language_community;
  ENTITY description;
END_ENTITY;
```

  </p>
</details>

[representation_by_pattern]: representation_by_pattern
[thing]: thing
