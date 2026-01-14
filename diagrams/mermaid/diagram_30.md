```mermaid
---
config:
    layout: elk
---
graph TD
    classDef linkNode fill:#808080

    state_of_party["(AE) state_of_party"]
    transferor(["36,5 transferor"])
    transferee(["36,4 transferee"])
    employer(["32,2 employer"])
    owner(["35,2 owner"])
    state_of_person(["23,1 state_of_person"])
    state_of_organisation(["31,2 state_of_organisation"])

    party["(AE) party"]
    person(["23,5 person"])
    organization(["31,1 organization"])

    class_of_state_of_party["class_of_state_of_party"]
    class_of_state_of_person(["23,3 class_of_state_of_person"])
    class_of_state_of_organization(["31,4 class_of_state_of_organization"])

    class_of_party["class_of_party"]
    class_of_person(["23,2 class_of_person"])
    class_of_organization(["31,3 class_of_organization"])

    kind_of_party["kind_of_party"]
    kind_of_person(["23,4 kind_of_person"])
    kind_of_organization(["31,5 kind_of_organization"])

    link30_1(["30,1 (17)"]):::linkNode
    link30_2(["30,2 (17,44)"]):::linkNode
    link30_3(["30,3 (17)"]):::linkNode
    link30_4(["30,4 (17)"]):::linkNode
    link30_5(["30,5 (10)"]):::linkNode

    state_of_party ==>|supertype_of| transferor
    state_of_party ==>|supertype_of| transferee
    state_of_party ==>|supertype_of| employer
    state_of_party ==>|supertype_of| owner
    state_of_party ==>|supertype_of| state_of_person
    state_of_party ==>|supertype_of| state_of_organisation
    state_of_party ==>|supertype_of| party

    party ==>|supertype_of| person
    party ==>|supertype_of| organization

    class_of_state_of_party ==>|supertype_of| class_of_state_of_person
    class_of_state_of_party ==>|supertype_of| class_of_state_of_organization
    class_of_state_of_party ==>|supertype_of| class_of_party

    class_of_party ==>|supertype_of| class_of_person
    class_of_party ==>|supertype_of| class_of_organization
    class_of_party ==>|supertype_of| kind_of_party

    kind_of_party ==>|supertype_of| kind_of_person
    kind_of_party ==>|supertype_of| kind_of_organization

    state_of_party -.->|"(RT) member_of S[1:?]"| class_of_state_of_party
    state_of_party -.->|"(RT) temporal_part_of S[1:?]"| party
    party -.->|"(RT) member_of S[1:?]"| class_of_party
    party -.->|"(RT) member_of_kind S[1:?]"| kind_of_party

    link30_1 --> state_of_party
    link30_2 --> party
    link30_3 --> class_of_state_of_party
    link30_4 --> class_of_party
    link30_5 --> kind_of_party
```
