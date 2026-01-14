```mermaid
---
config:
    layout: elk
---
graph TD
    classDef linkNode fill:#808080

    relationship["(AE) relationship"]
    defined_relationship["defined_relationship"]
    classification(["2,2 classification"])
    specialization(["2,3 specialization"])
    aggregation(["4,3 aggregation"])
    function_(["12,2 function_"])

    class_of_relationship["class_of_relationship"]
    kind_of_relationship_with_signature["kind_of_relationship_with_signature"]
    kind_of_relationship_with_restriction["kind_of_relationship_with_restriction"]

    classificationB(["2,2 classification"])
    classificationC(["2,2 classification"])
    class_(["2,1 class"])

    link3_1(["3,1 (1)"]):::linkNode
    link3_2(["3,2 (2)"]):::linkNode

    relationship ==>|supertype_of| defined_relationship
    relationship ==>|supertype_of| classification
    relationship ==>|supertype_of| specialization
    relationship ==>|supertype_of| aggregation
    relationship ==>|supertype_of| function_

    class_of_relationship ==>|supertype_of| kind_of_relationship_with_signature
    kind_of_relationship_with_signature ==>|supertype_of| kind_of_relationship_with_restriction

    defined_relationship -->|"involves B[2:?]"| classificationB
    defined_relationship -->|"member_of_kind S[1:1]"| kind_of_relationship_with_signature
    kind_of_relationship_with_signature -->|"roles B[2:?]"| class_
    kind_of_relationship_with_restriction -->|"required_role_player S[1:?]"| classificationC

    relationship -.->|"member_of S[1:?]"| class_of_relationship

    link3_1 --> relationship
    link3_2 --> class_of_relationship
```
