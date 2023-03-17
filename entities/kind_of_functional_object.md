# Kind of Functional System

> A [`class_of_functional_object`][1], that is also a [`kind_of_physical_object`][2], and a [`kind_of_intentionally_constructed_object`][3] where each `member_of` a [`kind_of_functional_object`][4] is of the same kind.

## Attributes

- `intended_role_by_class`: A relationship type where each `member_of` a [`kind_of_functional_object`][4] is intended to play one or more [`role`(s)][5].

## Subtypes

- [`kind_of_ordinary_functional_object`][6]

## EXPRESS Specification

![Diagram 9](diagrams/diagram_09.png)

### Schema

```
ENTITY kind_of_functional_object
  SUBTYPE OF(class_of_functional_object, kind_of_physical_object, kind_of_intentionally_constructed_object);
    intended_role_by_class : SET [1:?] OF role;
END_ENTITY;
```

[1]: class_of_functional_object
[2]: kind_of_physical_object
[3]: kind_of_intentionally_constructed_object
[4]: kind_of_functional_object
[5]: role
[6]: kind_of_ordinary_functional_object
