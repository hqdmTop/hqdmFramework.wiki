# Physical Quantity

> A [`physical_property`][1] that is a measurable quantity of a [`kind_of_physical_quantity`][2].

Example: The degree of hotness known as 20 Celsius is a `physical_quantity`.

## Attributes

- `member_of` : A `member_of` relationship type where a `physical_quantity` may be a `member_of` one or more [`class_of_physical_quantity`][3].
- `member_of_kind` : A `member_of` relationship type where a `physical_quantity` is a `member_of` exactly one [`kind_of_physical_quantity`][2].

## EXPRESS Specification

![Diagram 12](../diagrams/diagram_12.png)

### Schema

```
ENTITY physical_quantity
  SUBTYPE OF(physical_property);
    SELF\physical_property.member_of      : OPTIONAL SET [1:?] OF class_of_physical_quantity;
    SELF\physical_property.member_of_kind : kind_of_physical_quantity;
END_ENTITY;
```

[1]: physical_property.md
[2]: kind_of_physical_quantity.md
[3]: class_of_physical_quantity.md
