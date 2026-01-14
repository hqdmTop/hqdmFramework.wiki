```mermaid
---
config:
    layout: elk
---
graph TD
    classDef linkNode fill:#808080

    state["state"]
    state_of_physical_object(["7,2 state_of_physical_object"])
    state_of_association(["13,2 state_of_association"])
    state_of_activity(["14,2 state_of_activity"])
    state_of_intentionally_constructed_object(["25,1 state_of_intentionally_constructed_object"])
    period_of_time(["11,1 period_of_time"])

    individual["individual"]
    physical_object(["7,1 physical_object"])
    association(["13,1 association"])
    activity(["14,1 activity"])
    intentionally_constructed_object(["25,2 intentionally_constructed_object"])
    possible_world(["11,2 possible_world"])

    class_of_state["class_of_state"]
    physical_property(["12,3 physical_property"])
    physical_property_range(["46,3 physical_property_range"])
    class_of_state_of_physical_object(["class_of_state_of_physical_object"])
    class_of_state_of_association(["class_of_state_of_association"])
    class_of_state_of_activity(["class_of_state_of_activity"])
    class_of_state_of_intentionally_constructed_object(["class_of_state_of_intentionally_constructed_object"])
    class_of_period_of_time(["class_of_period_of_time"])

    class_of_individual["class_of_individual"]
    kind_of_individual(["9,3 kind_of_individual"])
    class_of_physical_object(["7,3 class_of_physical_object"])
    class_of_association(["16,8 class_of_association"])
    class_of_activity(["16,1 class_of_activity"])
    class_of_intentionally_constructed_object(["25,3 class_of_intentionally_constructed_object"])
    class_of_possible_world(["11,3 class_of_possible_world"])

    kind_of_individual_(["9,3 kind_of_individual"])

    link6_1(["6,1 (4)"]):::linkNode
    link6_2(["6,2 (4,46)"]):::linkNode
    link6_3(["6,3 (44)"]):::linkNode

    state ==>|supertype_of| state_of_physical_object
    state ==>|supertype_of| state_of_association
    state ==>|supertype_of| state_of_activity
    state ==>|supertype_of| state_of_intentionally_constructed_object
    state ==>|supertype_of| period_of_time
    state ==>|supertype_of| individual

    individual ==>|supertype_of| physical_object
    individual ==>|supertype_of| association
    individual ==>|supertype_of| activity
    individual ==>|supertype_of| intentionally_constructed_object
    individual ==>|supertype_of| possible_world

    class_of_state ==>|supertype_of| physical_property
    class_of_state ==>|supertype_of| physical_property_range
    class_of_state ==>|supertype_of| class_of_state_of_physical_object
    class_of_state ==>|supertype_of| class_of_state_of_association
    class_of_state ==>|supertype_of| class_of_state_of_activity
    class_of_state ==>|supertype_of| class_of_state_of_intentionally_constructed_object
    class_of_state ==>|supertype_of| class_of_period_of_time
    class_of_state ==>|supertype_of| class_of_individual

    class_of_individual ==>|supertype_of| kind_of_individual
    class_of_individual ==>|supertype_of| class_of_physical_object
    class_of_individual ==>|supertype_of| class_of_association
    class_of_individual ==>|supertype_of| class_of_activity
    class_of_individual ==>|supertype_of| class_of_intentionally_constructed_object
    class_of_individual ==>|supertype_of| class_of_possible_world

    state -.->|"temporal_part_of S[1:?]"| individual
    state -.->|"(RT) member_of S[1:?]"| class_of_state
    individual -.->|"(RT) member_of S[1:?]"| class_of_individual
    individual -.->|"member_of_kind S[1:?]"| kind_of_individual_

    link6_1 --> state
    link6_2 --> class_of_state
    link6_3 --> class_of_individual
```
