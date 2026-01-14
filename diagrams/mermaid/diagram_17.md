```mermaid
---
config:
    layout: elk
---
graph TD
    classDef linkNode fill:#808080

    state_of_system["state_of_system"]
    state_of_functional_system(["28,1 state_of_functional_system"])
    state_of_biological_system(["22,2 state_of_biological_system"])
    state_of_party(["30,1 state_of_party"])
    system["system"]
    functional_system(["28,10 functional_system"])
    biological_system(["22,1 biological_system"])
    party(["30,2 party"])
    class_of_state_of_system["class_of_state_of_system"]
    class_of_state_of_functional_system(["28,4 class_of_state_of_functional_system"])
    class_of_state_of_biological_system(["22,3 class_of_state_of_biological_system"])
    class_of_state_of_party(["30,3 class_of_state_of_party"])
    class_of_system["class_of_system"]
    kind_of_system(["10,1 kind_of_system"])
    class_of_functional_system(["28,5 class_of_functional_system"])
    class_of_biological_system(["22,4 class_of_biological_system"])
    class_of_party(["30,4 class_of_party"])

    kind_of_system_(["10,1 kind_of_system"])

    link17_1(["17,1 (8,18)"]):::linkNode
    link17_2(["17,2 (8)"]):::linkNode
    link17_3(["17,3 (8)"]):::linkNode
    link17_4(["17,4 (8)"]):::linkNode

    state_of_system ==>|supertype_of| state_of_functional_system
    state_of_system ==>|supertype_of| state_of_biological_system
    state_of_system ==>|supertype_of| state_of_party
    state_of_system ==>|supertype_of| system

    system ==>|supertype_of| functional_system
    system ==>|supertype_of| biological_system
    system ==>|supertype_of| party

    class_of_state_of_system ==>|supertype_of| class_of_state_of_functional_system
    class_of_state_of_system ==>|supertype_of| class_of_state_of_biological_system
    class_of_state_of_system ==>|supertype_of| class_of_state_of_party
    class_of_state_of_system ==>|supertype_of| class_of_system

    class_of_system ==>|supertype_of| kind_of_system
    class_of_system ==>|supertype_of| class_of_functional_system
    class_of_system ==>|supertype_of| class_of_biological_system
    class_of_system ==>|supertype_of| class_of_party

    state_of_system -.->|"(RT) member_of S[1:?]"| class_of_state_of_system
    state_of_system -.->|"(RT) temporal_part_of S[1:?]"| system
    system -.->|"(RT) member_of S[1:?]"| class_of_system
    system -.->|"(RT) member_of_kind S[1:?]"| kind_of_system_

    link17_1 --> system
    link17_2 --> state_of_system
    link17_3 --> class_of_system
    link17_4 --> class_of_state_of_system
```
