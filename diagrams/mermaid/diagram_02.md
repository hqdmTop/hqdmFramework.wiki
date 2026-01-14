```mermaid
---
config:
    layout: elk
---
graph TD
    classDef linkNode fill:#808080

    class_["class"]
    enumerated_class["enumerated_class"]
    class_of_abstract_object["class_of_abstract_object"]
    class_of_class["class_of_class"]
    class_of_class_of_spatio_temporal_extent(["4,4 class_of_class_of_spatio_temporal_extent"])
    class_of_spatio_temporal_extent(["4,2 class_of_spatio_temporal_extent"])
    class_of_relationship(["3,2 class_of_relationship"])
    classification["classification"]
    specialization["specialization"]
    thing(["1,1 thing"])

    link2_1(["2,1 (1,3,16,45)"]):::linkNode
    link2_2(["2,2 (3)"]):::linkNode
    link2_3(["2,3 (3)"]):::linkNode

    class_ ==>|supertype_of| enumerated_class
    class_ ==>|supertype_of| class_of_abstract_object
    class_ ==>|supertype_of| class_of_spatio_temporal_extent

    class_of_abstract_object ==>|supertype_of| class_of_relationship
    class_of_abstract_object ==>|supertype_of| class_of_class

    class_of_class ==>|supertype_of| class_of_class_of_spatio_temporal_extent

    classification -->|classifier| class_
    classification -->|member| thing

    specialization -->|superclass| class_
    specialization -->|subclass| class_

    class_ -.->|"has_superclass S[1:?]"| class_
    class_ -.->|"member_of S[1:?]"| class_of_class

    link2_1 --> class_
    link2_2 --> classification
    link2_3 --> specialization
```
