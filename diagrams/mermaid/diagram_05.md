```mermaid
---
config:
    layout: elk
---
graph TD
    classDef linkNode fill:#808080

    event["event"]
    point_in_time["point_in_time"]

    beginning_of_ownership(["35,3 beginning_of_ownership"])
    ending_of_ownership(["35,4 ending_of_ownership"])

    class_of_event["class_of_event"]
    class_of_point_in_time["class_of_point_in_time"]

    link5_1(["5,1 (4,16)"]):::linkNode
    link5_2(["5,2 (4,14)"]):::linkNode

    event ==>|supertype_of| point_in_time
    event ==>|supertype_of| beginning_of_ownership
    event ==>|supertype_of| ending_of_ownership
    class_of_event ==>|supertype_of| class_of_point_in_time
    event -.->|"(RT) member_of S[1:?]"| class_of_event
    point_in_time -.->|"(RT) member_of S[1:?]"| class_of_point_in_time

    link5_1 ---> class_of_event
    link5_2 ---> event
```
