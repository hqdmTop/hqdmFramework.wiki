```mermaid
---
config:
    layout: elk
---
graph TD
    classDef linkNode fill:#808080

    state_of_biological_system["state_of_biological_system"]
    state_of_person(["23,1 state_of_person"])

    biological_system["biological_system"]
    person(["23,5 person"])

    class_of_state_of_biological_system["class_of_state_of_biological_system"]
    class_of_state_of_person(["23,3 class_of_state_of_person"])

    class_of_biological_system["class_of_biological_system"]
    kind_of_biological_system(["10,6 kind_of_biological_system"])
    class_of_person(["23,2 class_of_person"])

    role(["16,5 role"])
    kind_of_biological_system_(["10,6 kind_of_biological_system"])

    link22_1(["22,1 (17,21,24)"]):::linkNode
    link22_2(["22,2 (17,21)"]):::linkNode
    link22_3(["22,3 (17,21)"]):::linkNode
    link22_4(["22,4 (17,21)"]):::linkNode

    state_of_biological_system ==>|supertype_of| state_of_person
    state_of_biological_system ==>|supertype_of| biological_system

    biological_system ==>|supertype_of| person

    class_of_state_of_biological_system ==>|supertype_of| class_of_state_of_person
    class_of_state_of_biological_system ==>|supertype_of| class_of_biological_system

    class_of_biological_system ==>|supertype_of| kind_of_biological_system
    class_of_biological_system ==>|supertype_of| class_of_person

    state_of_biological_system -.->|"(RT) member_of S[1:?]"| class_of_state_of_biological_system
    state_of_biological_system -.->|"(RT) temporal_part_of S[1:?]"| biological_system
    biological_system -.->|"(RT) member_of S[1:?]"| class_of_biological_system
    biological_system -.->|"(RT) member_of_kind S[1:?]"| kind_of_biological_system_
    biological_system -->|"natural_role"| role

    link22_1 --> biological_system
    link22_2 --> state_of_biological_system
    link22_3 --> class_of_state_of_biological_system
    link22_4 --> class_of_biological_system
```
