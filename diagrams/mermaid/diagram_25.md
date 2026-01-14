```mermaid
---
config:
    layout: elk
---
graph TD
    classDef linkNode fill:#808080

    state_of_intentionally_constructed_object["state_of_intentionally_constructed_object"]
    state_of_functional_object(["26,1 state_of_functional_object"])
    state_of_socially_constructed_object(["29,1 state_of_socially_constructed_object"])

    intentionally_constructed_object["intentionally_constructed_object"]
    funcional_object(["26,2 funcional_object"])
    socially_constructed_object(["29,2 socially_constructed_object"])

    class_of_state_of_intentionally_constructed_object["class_of_state_of_intentionally_constructed_object"]
    class_of_state_of_functional_object(["26,3 class_of_state_of_functional_object"])
    class_of_state_of_socially_constructed_object(["29,4 class_of_state_of_socially_constructed_object"])

    class_of_intentionally_constructed_object["class_of_intentionally_constructed_object"]
    kind_of_intentionally_constructed_object(["9,4 kind_of_intentionally_constructed_object"])
    class_of_funcional_object(["26,4 class_of_funcional_object"])
    class_of_socially_constructed_object(["29,5 class_of_socially_constructed_object"])

    kind_of_intentionally_constructed_object_(["9,4 kind_of_intentionally_constructed_object"])

    link25_1(["25,1 (6)"]):::linkNode
    link25_2(["25,2 (6)"]):::linkNode
    link25_3(["25,3 (6)"]):::linkNode
    link25_4(["25,4 (6)"]):::linkNode

    state_of_intentionally_constructed_object ==>|supertype_of| state_of_functional_object
    state_of_intentionally_constructed_object ==>|supertype_of| state_of_socially_constructed_object
    state_of_intentionally_constructed_object ==>|supertype_of| intentionally_constructed_object

    intentionally_constructed_object ==>|supertype_of| funcional_object
    intentionally_constructed_object ==>|supertype_of| socially_constructed_object

    class_of_state_of_intentionally_constructed_object ==>|supertype_of| class_of_state_of_functional_object
    class_of_state_of_intentionally_constructed_object ==>|supertype_of| class_of_state_of_socially_constructed_object
    class_of_state_of_intentionally_constructed_object ==>|supertype_of| class_of_intentionally_constructed_object

    class_of_intentionally_constructed_object ==>|supertype_of| kind_of_intentionally_constructed_object
    class_of_intentionally_constructed_object ==>|supertype_of| class_of_funcional_object
    class_of_intentionally_constructed_object ==>|supertype_of| class_of_socially_constructed_object

    state_of_intentionally_constructed_object -.->|"(RT) member_of S[1:?]"| class_of_state_of_intentionally_constructed_object
    state_of_intentionally_constructed_object -.->|"(RT) temporal_part_of S[1:?]"| intentionally_constructed_object
    intentionally_constructed_object -.->|"(RT) member_of S[1:?]"| class_of_intentionally_constructed_object
    intentionally_constructed_object -.->|"(RT) member_of_kind S[1:?]"| kind_of_intentionally_constructed_object_

    link25_1 --> state_of_intentionally_constructed_object
    link25_2 --> intentionally_constructed_object
    link25_3 --> class_of_intentionally_constructed_object
    link25_4 --> class_of_state_of_intentionally_constructed_object
```
