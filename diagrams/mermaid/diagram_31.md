```mermaid
---
config:
    layout: elk
---
graph TD
    classDef linkNode fill:#808080

    state_of_organization["state_of_organization"]
    organization["organization"]
    state_of_language_community["state_of_language_community"]
    language_community["language_community"]
    recognizing_language_community(["45,4 recognizing_language_community"])

    class_of_state_of_organization["class_of_state_of_organization"]
    class_of_organization["class_of_organization"]
    kind_of_organization["kind_of_organization"]

    kind_of_organization_component(["33,3 kind_of_organization_component"])

    link31_1(["31,1 (29,30,33)"]):::linkNode
    link31_2(["31,2 (29,30)"]):::linkNode
    link31_3(["31,3 (29,30)"]):::linkNode
    link31_4(["31,4 (29,30)"]):::linkNode
    link31_5(["31,5 (9,30)"]):::linkNode

    state_of_organization ==>|supertype_of| organization
    state_of_organization ==>|supertype_of| state_of_language_community

    organization ==>|supertype_of| language_community

    state_of_language_community ==>|supertype_of| language_community
    state_of_language_community ==>|supertype_of| recognizing_language_community

    class_of_state_of_organization ==>|supertype_of| class_of_organization
    class_of_organization ==>|supertype_of| kind_of_organization

    state_of_organization -.->|"(RT) member_of S[1:?]"| class_of_state_of_organization
    state_of_organization -.->|"(RT) temporal_part_of S[1:?]"| organization
    organization -.->|"(RT) member_of S[1:?]"| class_of_organization
    organization -.->|"(RT) member_of_kind S[1:?]"| kind_of_organization
    state_of_language_community -.->|"(RT) temporal_part_of S[1:?]"| language_community
    kind_of_organization -.->|"component_by_class S[1:1]"| kind_of_organization_component

    link31_1 --> organization
    link31_2 --> state_of_organization
    link31_3 --> class_of_organization
    link31_4 --> class_of_state_of_organization
    link31_5 --> kind_of_organization
```
