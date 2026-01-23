---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#sale_of_goods
name: sale_of_goods
description: An [[agreement_process]] that consists of an [[offer_and_acceptance_for_goods]] and an [[exchange_of_goods_and_money]].
supertypes:
  - "[[contract_process]]"
consists_of_: "[[exchange_of_goods_and_money]]"
consists_of: "[[offer_and_acceptance_for_goods]]"
category: state
aliases:
  - Sale of Goods
tags:
  - State
  - WholeLifeObject
---

# Sale of Goods

> An [`agreement_process`][agreement_process] that consists of an [`offer_and_acceptance_for_goods`][offer_and_acceptance_for_goods] and an [`exchange_of_goods_and_money`][exchange_of_goods_and_money].

## Attributes

- `consists_of_`: A `consists_of` relationship type where a `sale_of_goods` `consists_of` exactly one [`exchange_of_goods_and_money`][exchange_of_goods_and_money].
- `consists_of`: A `consists_of` relationship type where a `sale_of_goods` `consists_of` exactly one [`offer_and_acceptance_for_goods`][offer_and_acceptance_for_goods].

## EXPRESS Specification

![Diagram 42](diagrams/diagram_42.png)

### Schema

```
ENTITY sale_of_goods
  SUBTYPE OF(contract_process);
  INVERSE
    SELF\contract_process.consists_of_ : SET [1:1] OF exchange_of_goods_and_money FOR part_of;
    SELF\contract_process.consists_of  : SET [1:1] OF offer_and_acceptance_for_goods FOR part_of;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY sale_of_goods;
  ENTITY thing;
    member__of              : OPTIONAL SET [1:?] OF class;
  ENTITY spatio_temporal_extent;
    part__of                : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    beginning               : OPTIONAL event;
    ending                  : OPTIONAL event;
    part_of_possible_world  : SET [1:?] OF possible_world;
    temporal__part_of       : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    aggregated_into         : OPTIONAL SET [1:?] OF spatio_temporal_extent;
  INVERSE
    consists__of            : SET OF spatio_temporal_extent FOR part__of;
  ENTITY state;
  ENTITY individual;
  ENTITY thing;
    member__of              : OPTIONAL SET [1:?] OF class;
  ENTITY spatio_temporal_extent;
    part__of                : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    beginning               : OPTIONAL event;
    ending                  : OPTIONAL event;
    part_of_possible_world : SET [1:?] OF possible_world;
    temporal__part_of       : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    aggregated_into         : OPTIONAL SET [1:?] OF spatio_temporal_extent;
  INVERSE
    consists__of            : SET OF spatio_temporal_extent FOR part__of;
  ENTITY state;
  ENTITY state_of_activity;
    temporal_part_of        : OPTIONAL SET [1:?] OF activity;
    member_of               : OPTIONAL SET [1:?] OF class_of_state_of_activity;
  ENTITY activity;
    references              : OPTIONAL SET [1:?] OF thing;
    determines              : OPTIONAL SET [1:?] OF thing;
    causes                  : SET [1:?] OF event;
    member_of_kind          : SET [1:?] OF kind_of_activity;
  INVERSE
    consists_of_participant : SET [1:?] OF participant FOR participant_in;
  ENTITY thing;
    member__of              : OPTIONAL SET [1:?] OF class;
  ENTITY spatio_temporal_extent;
    part__of                : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    beginning               : OPTIONAL event;
    ending                  : OPTIONAL event;
    part_of_possible_world  : SET [1:?] OF possible_world;
    temporal__part_of       : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    aggregated_into         : OPTIONAL SET [1:?] OF spatio_temporal_extent;
  INVERSE
    consists__of            : SET OF spatio_temporal_extent FOR part__of;
  ENTITY state;
  ENTITY individual;
  ENTITY thing;
    member__of              : OPTIONAL SET [1:?] OF class;
  ENTITY spatio_temporal_extent;
    part__of                : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    beginning               : OPTIONAL event;
    ending                  : OPTIONAL event;
    part_of_possible_world  : SET [1:?] OF possible_world;
    temporal__part_of       : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    aggregated_into         : OPTIONAL SET [1:?] OF spatio_temporal_extent;
  INVERSE
    consists__of            : SET OF spatio_temporal_extent FOR part__of;
  ENTITY state;
  ENTITY state_of_intentionally_constructed_object;
  ENTITY intentionally_constructed_object;
  ENTITY thing;
    member__of              : OPTIONAL SET [1:?] OF class;
  ENTITY spatio_temporal_extent;
    part__of                : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    beginning               : OPTIONAL event;
    ending                  : OPTIONAL event;
    part_of_possible_world  : SET [1:?] OF possible_world;
    temporal__part_of       : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    aggregated_into         : OPTIONAL SET [1:?] OF spatio_temporal_extent;
  INVERSE
    consists__of            : SET OF spatio_temporal_extent FOR part__of;
  ENTITY state;
  ENTITY state_of_intentionally_constructed_object;
  ENTITY state_of_socially_constructed_object;
    member_of               : OPTIONAL SET [1:?] OF class_of_state_of_socially_constructed_object;
    temporal_part_of        : OPTIONAL SET [1:?] OF socially_constructed_object;
  ENTITY socially_constructed_object;
    member_of               : OPTIONAL SET [1:?] OF class_of_socially_constructed_object;
    member_of_kind          : OPTIONAL SET [1:?] OF kind_of_socially_constructed_object;
  ENTITY socially_constructed_activity;
    part_of                 : OPTIONAL SET [1:?] OF reaching_agreement;
    part_of_                : OPTIONAL SET [1:?] OF agreement_execution;
  ENTITY agreement_process;
  ENTITY contract_process;
    member_of               : OPTIONAL SET [1:?] OF class_of_contract_process;
  ENTITY sale_of_goods;
  INVERSE
    consists_of_            : SET [1:1] OF exchange_of_goods_and_money FOR part_of;
    consists_of             : SET [1:1] OF offer_and_acceptance_for_goods FOR part_of;
END_ENTITY;
```

  </p>
</details>

[agreement_process]: agreement_process
[offer_and_acceptance_for_goods]: offer_and_acceptance_for_goods
[exchange_of_goods_and_money]: exchange_of_goods_and_money
