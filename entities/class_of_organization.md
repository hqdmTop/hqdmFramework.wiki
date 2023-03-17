# Class of Organization

> A [`class_of_state_of_organization`][1], that is also a [`class_of_socially_constructed_object`][2], and a [`class_of_party`][3] that is [`organization`][4] or any of its subsets.

## Subtypes

- [`kind_of_organization`][5]

## EXPRESS Specification

![Diagram 31](diagrams/diagram_31.png)

### Schema

```
ENTITY class_of_organization
  SUBTYPE OF(class_of_state_of_organization, class_of_socially_constructed_object, class_of_party);
END_ENTITY;
```

[1]: class_of_state_of_organization
[2]: class_of_socially_constructed_object
[3]: class_of_party
[4]: organization
[5]: kind_of_organization
