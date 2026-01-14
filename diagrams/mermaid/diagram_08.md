```mermaid
---
config:
   layout: elk
---
graph TD
    classDef linkNode fill:#808080

    state_of_ordinary_physical_object["state_of_ordinary_physical_object"]
    state_of_ordinary_functional_object(["27,1 state_of_ordinary_functional_object"])
    state_of_ordinary_biological_object(["21,1 state_of_ordinary_biological_object"])
    state_of_system(["17,2 state_of_system"])
    installed_object(["19,2 installed_object"])

    ordinary_physical_object["ordinary_physical_object"]
    ordinary_functional_object(["27,4 ordinary_functional_object"])
    ordinary_biological_object(["21,2 ordinary_biological_object"])
    system(["17,1 system"])

    class_of_state_of_ordinary_physical_object["class_of_state_of_ordinary_physical_object"]
    class_of_state_of_ordinary_functional_object(["27,3 class_of_state_of_ordinary_functional_object"])
    class_of_state_of_ordinary_biological_object(["21,4 class_of_state_of_ordinary_biological_object"])
    class_of_state_of_system(["17,4 class_of_state_of_system"])
    class_of_installed_object(["19,1 class_of_installed_object"])

    class_of_ordinary_physical_object["class_of_ordinary_physical_object"]
    kind_of_ordinary_physical_object(["9,1 kind_of_ordinary_physical_object"])
    class_of_ordinary_functional_object(["27,2 class_of_ordinary_functional_object"])
    class_of_ordinary_biological_object(["21,3 class_of_ordinary_biological_object"])
    class_of_system(["17,3 class_of_system"])

    kind_of_ordinary_physical_object_(["9,1 kind_of_ordinary_physical_object"])

    link8_1(["8,1 (7)"]):::linkNode
    link8_2(["8,2 (7)"]):::linkNode
    link8_3(["8,3 (7)"]):::linkNode
    link8_4(["8,4 (7)"]):::linkNode

    state_of_ordinary_physical_object ==>|supertype_of| state_of_ordinary_functional_object
    state_of_ordinary_physical_object ==>|supertype_of| state_of_ordinary_biological_object
    state_of_ordinary_physical_object ==>|supertype_of| state_of_system
    state_of_ordinary_physical_object ==>|supertype_of| installed_object
    state_of_ordinary_physical_object ==>|supertype_of| ordinary_physical_object

    ordinary_physical_object ==>|supertype_of| ordinary_functional_object
    ordinary_physical_object ==>|supertype_of| ordinary_biological_object
    ordinary_physical_object ==>|supertype_of| system

    class_of_state_of_ordinary_physical_object ==>|supertype_of| class_of_state_of_ordinary_functional_object
    class_of_state_of_ordinary_physical_object ==>|supertype_of| class_of_state_of_ordinary_biological_object
    class_of_state_of_ordinary_physical_object ==>|supertype_of| class_of_state_of_system
    class_of_state_of_ordinary_physical_object ==>|supertype_of| class_of_installed_object
    class_of_state_of_ordinary_physical_object ==>|supertype_of| class_of_ordinary_physical_object

    class_of_ordinary_physical_object ==>|supertype_of| kind_of_ordinary_physical_object
    class_of_ordinary_physical_object ==>|supertype_of| class_of_ordinary_functional_object
    class_of_ordinary_physical_object ==>|supertype_of| class_of_ordinary_biological_object
    class_of_ordinary_physical_object ==>|supertype_of| class_of_system

    state_of_ordinary_physical_object -->|"(RT) temporal_part_of S[1:?]"| ordinary_physical_object
    state_of_ordinary_physical_object -.->|"(RT) member_of S[1:?]"| class_of_state_of_ordinary_physical_object
    ordinary_physical_object -.->|"(RT) member__of S[1:?]"| class_of_ordinary_physical_object
    ordinary_physical_object -.->|"(RT) member__of_kind S[1:?]"| kind_of_ordinary_physical_object_

    link8_1 --> state_of_ordinary_physical_object
    link8_2 --> ordinary_physical_object
    link8_3 --> class_of_state_of_ordinary_physical_object
    link8_4 --> class_of_ordinary_physical_object
```
