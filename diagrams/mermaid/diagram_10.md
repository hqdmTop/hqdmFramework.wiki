```mermaid
---
config:
    layout: elk
---
graph TD
    classDef linkNode fill:#808080

    kind_of_system["kind_of_system"]
    kind_of_biological_system["kind_of_biological_system"]
    kind_of_functional_system["kind_of_functional_system"]
    kind_of_party(["30,5 kind_of_party"])
    role(["16,5 role"])

    kind_of_system_component["kind_of_system_component"]
    kind_of_biological_system_component["kind_of_biological_system_component"]
    kind_of_functional_system_component["kind_of_functional_system_component"]
    kind_of_organization_component(["33,3 kind_of_organization_component"])

    link10_1(["10,1 (9,17)"]):::linkNode
    link10_2(["10,2 (9,28)"]):::linkNode
    link10_3(["10,3 (9,18)"]):::linkNode
    link10_4(["10,4 (9,24)"]):::linkNode
    link10_5(["10,5 (9,28)"]):::linkNode
    link10_6(["10,6 (9,22)"]):::linkNode

    kind_of_system ==>|supertype_of| kind_of_biological_system
    kind_of_system ==>|supertype_of| kind_of_functional_system
    kind_of_system ==>|supertype_of| kind_of_party

    kind_of_system_component ==>|supertype_of| kind_of_biological_system_component
    kind_of_system_component ==>|supertype_of| kind_of_functional_system_component
    kind_of_system_component ==>|supertype_of| kind_of_organization_component

    kind_of_system -->|"has_component_by_class S[1:?]"| kind_of_system_component
    kind_of_biological_system -->|"(RT) has_component_by_class S[1:?]"| kind_of_biological_system_component
    kind_of_functional_system -->|"(RT) has_component_by_class S[1:?]"| kind_of_functional_system_component
    kind_of_biological_system -->|"natural_role_by_class"| role

    link10_1 --> kind_of_system
    link10_2 --> kind_of_functional_system
    link10_3 --> kind_of_system_component
    link10_4 --> kind_of_biological_system_component
    link10_5 --> kind_of_functional_system_component
    link10_6 --> kind_of_biological_system
```
