# Thing

> Anything that exists, real or imagined.

## Attributes

- `member__of`: A relationship type where a `thing` may be a member of one or more [`class`][1].
  - Note: This relationship is the same as the entity type [classification][4].

## Subtypes

- [`abstract_object`][2]
- [`spatio_temporal_extent`][3]

## EXPRESS Specification

![Diagram 1](diagrams/diagram_01.png)

### Schema

```
ENTITY thing
  SUPERTYPE OF (ONEOF(spatio_temporal_extent, abstract_object));
    member__of : OPTIONAL SET [1:?] OF class;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY thing;
  ENTITY thing;
    member__of : OPTIONAL SET [1:?] OF class;
END_ENTITY;
```

  </p>
</details>

[1]: class
[2]: abstract_object
[3]: spatio_temporal_extent
[4]: classification
