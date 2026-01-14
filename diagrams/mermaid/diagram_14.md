```mermaid
---
config:
    layout: elk
---
graph TD
    classDef linkNode fill:#808080

    state_of_activity["state_of_activity"]
    activity["activity"]

    state_of_socially_constructed_activity(["29,3 state_of_socially_constructed_activity"])
    socially_constructed_activity(["37,1 socially_constructed_activity"])

    class_of_state_of_activity(["16,2 class_of_state_of_activity"])
    participant(["15,1 participant"])
    event(["5,2 event"])
    thingA(["1,1 thing"])
    thingB(["1,1 thing"])
    class_of_activity(["16,1 class_of_activity"])
    kind_of_activity(["16,4 kind_of_activity"])

    link14_1(["14,1 (6,15)"]):::linkNode
    link14_2(["14,2 (6)"]):::linkNode

    state_of_activity ==>|supertype_of| activity
    state_of_activity ==>|supertype_of| state_of_socially_constructed_activity
    activity ==>|supertype_of| socially_constructed_activity

    state_of_activity -.->|"(RT) member_of S[1:?]"| class_of_state_of_activity
    state_of_activity -.->|"(RT) temporal_part_of S[1:?]"| activity

    activity -.->|"part_of S[1:?] (INV) consists_of S[0:?]"| activity
    activity -.->|"(RT) member_of S[1:?]"| class_of_activity
    activity -->|"(RT) member_of_kind S[1:?]"| kind_of_activity
    activity -->|"(participant.participant_in) (INV) consists_of_participant S[1:?]"| participant
    activity -->|"causes S[1:?]"| event
    activity -.->|"references S[1:?]"| thingA
    activity -.->|"determines S[1:?]"| thingB

    link14_1 --> activity
    link14_2 --> state_of_activity
```
