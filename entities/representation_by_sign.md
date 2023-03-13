# Representation by Sign

> An [`association`][1] of a [`sign`][2] and a [`recognizing_language_community`][3] that recognizes the [`sign`][2] as representing some [`thing`][4].

## Attributes

- `represents`: A relationship type where a `representation_by_sign` `represents` one or more [`thing`][4].
- `member_of`: A `member_of` relationship type where the `representation_by_sign` may be a `member_of` one or more [`class_of_representation`][5].
- `member_of_`: A `member_of` relationship type where the `representation_by_sign` must be a `member_of` exactly one [`representation_by_pattern`][6].
- `consists_of_`: A `consists_of` relationship type where a `representation_by_sign` consists of one or more [`recognizing_language_community`][3].
- `consists_of`: A `consists_of` relationship type where one or more [`sign`][2] is used in the `representation_by_sign`.

## EXPRESS Specification

![Diagram 45](../diagrams/diagram_45.png)

### Schema

```
ENTITY representation_by_sign
  SUBTYPE OF(association);
    represents                 : SET [1:?] OF thing;
    SELF\association.member_of : OPTIONAL SET [1:?] OF class_of_representation;
    member_of_                 : SET [1:1] OF representation_by_pattern;
  INVERSE
    consists_of_               : SET [1:?] OF recognizing_language_community FOR participant_in;
    consists_of                : SET [1:?] OF sign FOR participant_in;
END_ENTITY;
```

[1]: association.md
[2]: sign.md
[3]: recognizing_language_community.md
[4]: thing.md
[5]: class_of_representation.md
[6]: representation_by_pattern.md
