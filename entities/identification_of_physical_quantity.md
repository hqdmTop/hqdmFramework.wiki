---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#identification_of_physical_quantity
name: identification_of_physical_quantity
description: An [[identification]] that identifies a [[physical_quantity]]. An `identification_of_physical_quantity` consists of a REAL that is a representation of the `value_` the physical quantity maps to on the [[scale]].
supertypes:
  - "[[identification]]"
represented: "[[physical_quantity]]"
value_: REAL
uses: "[[scale]]"
category: state
aliases:
  - Identification of Physical Quantity
tags:
  - Class
---

# Identification of Physical Quantity

> An [`identification`][identification] that identifies a [`physical_quantity`][physical_quantity]. An `identification_of_physical_quantity` consists of a REAL that is a representation of the `value_` the physical quantity maps to on the [`scale`][scale].

## Attributes

- `represented`: A relationship type where a `member_of` an `identification_of_physical_quantity` represents exactly one [`physical_quantity`][physical_quantity].
  - Note: Represents by class means that each `member_of` an `identification_of_physical_quantity` represents the [`physical_quantity`][physical_quantity]. For example any writing down of 20C represents that particular degree of hotness.
- `value_`: A relationship type where an `identification_of_physical_quantity` consists of exactly one REAL as its value.
  - Note 1: The members of the data type REAL provide an identification of a real number.
  - Note 2: The relationship name has been renamed from consists of by class to value.
- `uses`: A relationship type where an `identification_of_physical_quantity` uses exactly one [`scale`][scale].

## EXPRESS Specification

![Diagram 12](diagrams/diagram_12.png)

### Schema

```
ENTITY identification_of_physical_quantity
  SUBTYPE OF(identification);
    SELF\representation_by_pattern.represented                         : SET [1:1] OF physical_quantity;
    SELF\representation_by_pattern.consists_of_by_class RENAMED value_ : SET [1:1] OF REAL;
    uses                                                               : scale;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY identification_of_physical_quantity;
  ENTITY class_of_representation;
  ENTITY representation_by_pattern;
    consists_of_in_members : SET [1:?] OF recognizing_language_community;
  ENTITY identification;
  ENTITY identification_of_physical_quantity;
    represented            : SET [1:1] OF physical_quantity;
    value_                 : SET [1:1] OF REAL;
    uses                   : scale;
END_ENTITY;
```

  </p>
</details>

[identification]: identification
[physical_quantity]: physical_quantity
[scale]: scale
