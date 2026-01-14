```mermaid
---
config:
    layout: elk
---
graph TD
    classDef linkNode fill:#808080

    state_of_system_component["state_of_system_component"]
    state_of_functional_system_component(["28,3 state_of_functional_system_component"])
    state_of_biological_system_component(["24,6 state_of_biological_system_component"])
    state_of_organization_component(["33,6 state_of_organization_component"])
    installed_object(["19,2 installed_object"])

    system_component["system_component"]
    functional_system_component(["28,2 functional_system_component"])
    biological_system_component(["24,1 biological_system_component"])
    organization_component(["33,5 organization_component"])

    class_of_state_of_system_component["class_of_state_of_system_component"]
    class_of_state_of_functional_system_component(["28,7 class_of_state_of_functional_system_component"])
    class_of_state_of_biological_system_component(["24,3 class_of_state_of_biological_system_component"])
    class_of_state_of_organization_component(["33,2 class_of_state_of_organization_component"])
    class_of_installed_object(["19,1 class_of_installed_object"])

    class_of_system_component["class_of_system_component"]
    kind_of_system_component(["10,3 kind_of_system_component"])
    class_of_functional_system_component(["28,8 class_of_functional_system_component"])
    class_of_biological_system_component(["24,4 class_of_biological_system_component"])
    class_of_organization_component(["33,4 class_of_organization_component"])

    system(["17,1 system"])

    link18_1(["18,1 (7)"]):::linkNode
    link18_2(["18,2 (7)"]):::linkNode
    link18_3(["18,3 (7)"]):::linkNode
    link18_4(["18,4 (7)"]):::linkNode

    state_of_system_component ==>|supertype_of| state_of_functional_system_component
    state_of_system_component ==>|supertype_of| state_of_biological_system_component
    state_of_system_component ==>|supertype_of| state_of_organization_component
    state_of_system_component ==>|supertype_of| installed_object
    state_of_system_component ==>|supertype_of| system_component

    system_component ==>|supertype_of| functional_system_component
    system_component ==>|supertype_of| biological_system_component
    system_component ==>|supertype_of| organization_component

    class_of_state_of_system_component ==>|supertype_of| class_of_state_of_functional_system_component
    class_of_state_of_system_component ==>|supertype_of| class_of_state_of_biological_system_component
    class_of_state_of_system_component ==>|supertype_of| class_of_state_of_organization_component
    class_of_state_of_system_component ==>|supertype_of| class_of_installed_object
    class_of_state_of_system_component ==>|supertype_of| class_of_state_of_system_component

    class_of_system_component ==>|supertype_of| kind_of_system_component
    class_of_system_component ==>|supertype_of| class_of_functional_system_component
    class_of_system_component ==>|supertype_of| class_of_biological_system_component
    class_of_system_component ==>|supertype_of| class_of_organization_component

    state_of_system_component -.->|"(RT) member_of S[1:?]"| class_of_state_of_system_component
    state_of_system_component -.->|"(RT) temporal_part_of S[1:?]"| system_component
    system_component -.->|"(RT) member_of S[1:?]"| class_of_system_component
    system_component -->|"component_of S[1:1]"| system

    link18_1 --> state_of_system_component
    link18_2 --> system_component
    link18_3 --> class_of_system_component
    link18_4 --> class_of_state_of_system_component
```
