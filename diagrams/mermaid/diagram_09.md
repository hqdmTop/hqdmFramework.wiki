```mermaid
---
config:
    layout: elk
---
graph TD
    classDef linkNode fill:#808080

    kind_of_individual["kind_of_individual"]
    kind_of_activity(["16,4 kind_of_activity"])
    kind_of_association(["16,7 kind_of_association"])
    kind_of_physical_object["kind_of_physical_object"]
    kind_of_ordinary_physical_object["kind_of_ordinary_physical_object"]
    kind_of_functional_object["kind_of_functional_object"]
    kind_of_functional_system_component(["10,5 kind_of_functional_system_component"])
    kind_of_ordinary_functional_object["kind_of_ordinary_functional_object"]
    kind_of_functional_system(["10,2 kind_of_functional_system"])
    kind_of_biological_object["kind_of_biological_object"]
    kind_of_biological_system_component(["10,4 kind_of_biological_system_component"])
    kind_of_ordinary_biological_object["kind_of_ordinary_biological_object"]
    kind_of_biological_system(["10,6 kind_of_biological_system"])
    kind_of_system_component(["10,3 kind_of_system_component"])
    kind_of_system(["10,1 kind_of_system"])
    role(["16,5 role"])

    kind_of_intentionally_constructed_object["kind_of_intentionally_constructed_object"]
    kind_of_socially_constructed_object["kind_of_socially_constructed_object"]
    kind_of_organization(["31,5 kind_of_organization"])
    kind_of_organization_component(["33,3 kind_of_organization_component"])

    link9_1(["9,1 (8)"]):::linkNode
    link9_2(["9,2 (7)"]):::linkNode
    link9_3(["9,3 (6)"]):::linkNode
    link9_4(["9,4 (25)"]):::linkNode
    link9_5(["9,5 (29)"]):::linkNode
    link9_6(["9,6 (27)"]):::linkNode
    link9_7(["9,7 (26)"]):::linkNode
    link9_8(["9,8 (20)"]):::linkNode
    link9_9(["9,9 (21)"]):::linkNode

    kind_of_individual ==>|supertype_of| kind_of_activity
    kind_of_individual ==>|supertype_of| kind_of_association
    kind_of_individual ==>|supertype_of| kind_of_physical_object
    kind_of_individual ==>|supertype_of| kind_of_intentionally_constructed_object

    kind_of_physical_object ==>|supertype_of| kind_of_ordinary_physical_object
    kind_of_physical_object ==>|supertype_of| kind_of_functional_object
    kind_of_physical_object ==>|supertype_of| kind_of_biological_object
    kind_of_physical_object ==>|supertype_of| kind_of_system_component

    kind_of_functional_object ==>|supertype_of| kind_of_ordinary_functional_object
    kind_of_functional_object ==>|supertype_of| kind_of_functional_system_component
    kind_of_biological_object ==>|supertype_of| kind_of_ordinary_biological_object
    kind_of_biological_object ==>|supertype_of| kind_of_biological_system_component

    kind_of_ordinary_physical_object ==>|supertype_of| kind_of_ordinary_functional_object
    kind_of_ordinary_functional_object ==>|supertype_of| kind_of_functional_system
    kind_of_ordinary_physical_object ==>|supertype_of| kind_of_ordinary_biological_object
    kind_of_ordinary_biological_object ==>|supertype_of| kind_of_biological_system
    kind_of_ordinary_physical_object ==>|supertype_of| kind_of_system

    kind_of_intentionally_constructed_object ==>|supertype_of| kind_of_socially_constructed_object
    kind_of_intentionally_constructed_object ==>|supertype_of| kind_of_functional_object
    kind_of_socially_constructed_object ==>|supertype_of| kind_of_organization
    kind_of_socially_constructed_object ==>|supertype_of| kind_of_organization_component

    kind_of_functional_object -->|"intended_role_by_class S[1:?]"| role

    link9_1 --> kind_of_ordinary_physical_object
    link9_2 --> kind_of_physical_object
    link9_3 --> kind_of_individual
    link9_4 --> kind_of_intentionally_constructed_object
    link9_5 --> kind_of_socially_constructed_object
    link9_6 --> kind_of_ordinary_functional_object
    link9_7 --> kind_of_functional_object
    link9_8 --> kind_of_biological_object
    link9_9 --> kind_of_ordinary_biological_object
```
