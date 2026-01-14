```mermaid
---
config:
    layout: elk
---
graph TD
    classDef linkNode fill:#808080

    installed_object["installed_object"]
    installed_functional_system_component(["28,9 installed_functional_system_component"])
    in_place_biological_component(["24,5 in_place_biological_component"])
    person_in_position(["33,7 person_in_position"])

    class_of_installed_object["class_of_installed_object"]
    class_of_installed_functional_system_component(["28,6 class_of_installed_functional_system_component"])
    class_of_in_place_biological_component(["24,2 class_of_in_place_biological_component"])
    class_of_person_in_position(["33,1 class_of_person_in_position"])

    link19_1(["19,1 (8,18)"]):::linkNode
    link19_2(["19,2 (8,18)"]):::linkNode

    installed_object ==>|supertype_of| installed_functional_system_component
    installed_object ==>|supertype_of| in_place_biological_component
    installed_object ==>|supertype_of| person_in_position

    class_of_installed_object ==>|supertype_of| class_of_installed_functional_system_component
    class_of_installed_object ==>|supertype_of| class_of_in_place_biological_component
    class_of_installed_object ==>|supertype_of| class_of_person_in_position

    installed_object -.->|"(RT)member_of S[1:?]"| class_of_installed_object

    link19_1 --> class_of_installed_object
    link19_2 --> installed_object
```
