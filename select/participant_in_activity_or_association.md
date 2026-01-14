---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#participant_in_activity_or_association
name: participant_in_activity_or_association
description: A SELECT where a participant may be a `participant_in` an [[activity]] or an [[association]].
category: select
aliases:
  - Participant in Activity or Association
tags:
  - Select
---

# Participant in Activity or Association

> A SELECT where a [`participant`][participant] may be a `participant_in` an [`activity`][activity] or an [`association`][association].

## EXPRESS Specification

![Diagram 15](diagrams/diagram_15.png)

### Schema

```
TYPE participant_in_activity_or_association = SELECT
  ( activity,
    association);
END_TYPE;
```

[participant]: participant
[activity]: activity
[association]: association
