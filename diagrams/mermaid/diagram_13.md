```mermaid
---
config:
    layout: elk
---
graph TD
    classDef linkNode fill:#808080

    state_of_association["state_of_association"]
    association["association"]
    ownership(["35,5 ownership"])
    employment(["32,1 employment"])
    representation_by_sign(["45,3 representation_by_sign"])

    class_of_state_of_association(["16,9 class_of_state_of_association"])
    class_of_association(["16,8 class_of_association"])
    kind_of_association(["16,7 kind_of_association"])
    participant(["15,1 participant"])

    link13_1(["13,1 (6,15)"]):::linkNode
    link13_2(["13,2 (6)"]):::linkNode

    state_of_association ==>|supertype_of| association
    association ==>|supertype_of| ownership
    association ==>|supertype_of| employment
    association ==>|supertype_of| representation_by_sign

    state_of_association -.->|"(RT) member_of S[1:?]"| class_of_state_of_association
    state_of_association -.->|"(RT) temporal_part_of S[1:?]"| association
    association -.->|"(RT) member_of S[1:?]"| class_of_association
    association -->|"(RT) member_of_kind S[1:?]"| kind_of_association
    association -->|"(participant.participant_in) (INV) consists_of_participant S[1:?]"| participant

    link13_1 --> association
    link13_2 --> state_of_association
```
