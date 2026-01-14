```mermaid
---
config:
    layout: elk
---
graph TD
    classDef linkNode fill:#808080
    classDef select fill:#c0c0c0,color:#000,stroke:#000,stroke-dasharray: 5 5

    participant["participant"]
    employer(["32,2 employer"])
    employee(["32,3 employee"])
    asset(["35,1 asset"])
    owner(["35,2 owner"])
    transferor(["36,5 transferor"])
    transferee(["36,4 transferee"])
    recognizing_language_community(["45,4 recognizing_language_community"])
    sign(["45,5 sign"])

    class_of_participant(["16,6 class_of_participant"])
    role(["16,5 role"])

    participant_in_activity_or_association:::select@{shape: lin-rect, label: "participant_in_activity_or_association"}
    association(["13,1 association"])
    activity(["14,1 activity"])

    link15_1(["15,1 (7,13,14)"]):::linkNode

    participant ==>|supertype_of| employer
    participant ==>|supertype_of| employee
    participant ==>|supertype_of| asset
    participant ==>|supertype_of| owner
    participant ==>|supertype_of| transferor
    participant ==>|supertype_of| transferee
    participant ==>|supertype_of| recognizing_language_community
    participant ==>|supertype_of| sign

    participant -.->|"(RT) member_of S[1:?]"| class_of_participant
    participant -->|"member_of_kind S[1:?]"| role
    participant -.->|"participant_in S[1:?]"| participant_in_activity_or_association
    participant_in_activity_or_association --> association
    participant_in_activity_or_association --> activity

    link15_1 --> participant
```
