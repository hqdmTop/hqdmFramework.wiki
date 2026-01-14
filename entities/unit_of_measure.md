# Unit of Measure

> A plus one [`function_`][function_] for a [`scale`][scale].

## EXPRESS Specification

![Diagram 12](diagrams/mermaid/diagram_12.md)

### Schema

```
ENTITY unit_of_measure
  SUBTYPE OF(function_);
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY unit_of_measure;
  ENTITY thing;
    member__of : OPTIONAL SET [1:?] OF class;
  ENTITY abstract_object;
  ENTITY relationship;
    member_of  : OPTIONAL SET [1:?] OF class_of_relationship;
  ENTITY function_;
  ENTITY unit_of_measure;
END_ENTITY;
```

  </p>
</details>

[function_]: function_
[scale]: scale
