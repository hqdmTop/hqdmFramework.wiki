# HQDM Framework

Version 1.0

This part provides the full data model that I have been working through in this book as an EXPRESS schema including both the EXPRESS-G diagrams and the lexical EXPRESS that is computer interpretable, descriptions of the diagrams, and definitions of the entity types and relationship types on each diagram. It is intended as a reference document and an extension to the data model fragments that I introduced in Part 3. This schema was developed using Jotne EPM Technology's EDMVisualExpress data modelling tool. This part covers one way in which a data model may be published by VisualEXPRESS. It may also be published as a website. I intend to publish this schema as a web resource. You should be able to find it by searching the web for the schema name. The data model presented here is broadly compatible with ISO 15926-2, but there are four key differences.

1. The first is that the metamodel for relationship takes a different approach. The approach in ISO 15926-2 is a little cumbersome, in particular in the way that n-ary relationships are represented. This has little significance since the implementation environment will determine the way that 199 the metamodel will be implemented; what is presented here is a statement of requirements.
2. The second area of difference is in the way that representation is modelled. In ISO 15926-2, the involvement of those who interpret the sign or pattern was optional. This is clearly a weakness, and I have remedied this.
3. The third area is in the classes that are represented as entity types. ISO 15926's `possible_individual` is equivalent to [[spatio_temporal_extent]] in the model presented here, and `whole_life_individual` is equivalent to [[individual]] here. If `X` is a subtype of `possible_individual`, then `X` is equivalent to `state_of_X` in this model, and `class_of_X` is equivalent to `class_of_state_of_X`. ISO 15926-2 does not make explicit the subtypes of `whole_life_individual` as I have done here. Although this made the ISO 15926-2 data model smaller, I think it also made it a lot less easy to see how it should be used.
4. The fourth area of difference is in the use of association in this data model. An association is a state that `consists_of` its participants. In ISO 15926-2, these are modelled as relationships between the states, rather than as an association that `consists_of` the states. A mapping of the key entity types in the schema presented here to ISO 15926-2 is presented in Appendix A.

## Entities

- [[abstract_object]]
- [[acceptance_of_offer]]
- [[acceptance_of_offer_for_goods]]
- [[activity]]
- [[aggregation]]
- [[agree_contract]]
- [[agreement_execution]]
- [[agreement_process]]
- [[amount_of_money]]
- [[asset]]
- [[association]]
- [[beginning_of_ownership]]
- [[biological_object]]
- [[biological_system]]
- [[biological_system_component]]
- [[class]]
- [[class_of_abstract_object]]
- [[class_of_activity]]
- [[class_of_agree_contract]]
- [[class_of_agreement_execution]]
- [[class_of_agreement_process]]
- [[class_of_amount_of_money]]
- [[class_of_association]]
- [[class_of_biological_object]]
- [[class_of_biological_system]]
- [[class_of_biological_system_component]]
- [[class_of_class]]
- [[class_of_class_of_spatio_temporal_extent]]
- [[class_of_contract_execution]]
- [[class_of_contract_process]]
- [[class_of_event]]
- [[class_of_functional_object]]
- [[class_of_functional_system]]
- [[class_of_functional_system_component]]
- [[class_of_in_place_biological_component]]
- [[class_of_individual]]
- [[class_of_installed_functional_system_component]]
- [[class_of_installed_object]]
- [[class_of_intentionally_constructed_object]]
- [[class_of_offer]]
- [[class_of_ordinary_biological_object]]
- [[class_of_ordinary_functional_object]]
- [[class_of_ordinary_physical_object]]
- [[class_of_organization]]
- [[class_of_organization_component]]
- [[class_of_participant]]
- [[class_of_party]]
- [[class_of_period_of_time]]
- [[class_of_person]]
- [[class_of_person_in_position]]
- [[class_of_physical_object]]
- [[class_of_physical_property]]
- [[class_of_physical_quantity]]
- [[class_of_point_in_time]]
- [[class_of_position]]
- [[class_of_possible_world]]
- [[class_of_reaching_agreement]]
- [[class_of_relationship]]
- [[class_of_representation]]
- [[class_of_sales_product_instance]]
- [[class_of_sign]]
- [[class_of_socially_constructed_activity]]
- [[class_of_socially_constructed_object]]
- [[class_of_spatio_temporal_extent]]
- [[class_of_state]]
- [[class_of_state_of_activity]]
- [[class_of_state_of_amount_of_money]]
- [[class_of_state_of_association]]
- [[class_of_state_of_biological_object]]
- [[class_of_state_of_biological_system]]
- [[class_of_state_of_biological_system_component]]
- [[class_of_state_of_functional_object]]
- [[class_of_state_of_functional_system]]
- [[class_of_state_of_functional_system_component]]
- [[class_of_state_of_intentionally_constructed_object]]
- [[class_of_state_of_ordinary_biological_object]]
- [[class_of_state_of_ordinary_functional_object]]
- [[class_of_state_of_ordinary_physical_object]]
- [[class_of_state_of_organization]]
- [[class_of_state_of_organization_component]]
- [[class_of_state_of_party]]
- [[class_of_state_of_person]]
- [[class_of_state_of_physical_object]]
- [[class_of_state_of_position]]
- [[class_of_state_of_sales_product_instance]]
- [[class_of_state_of_sign]]
- [[class_of_state_of_socially_constructed_activity]]
- [[class_of_state_of_socially_constructed_object]]
- [[class_of_state_of_system]]
- [[class_of_state_of_system_component]]
- [[class_of_system]]
- [[class_of_system_component]]
- [[classification]]
- [[composition]]
- [[contract_execution]]
- [[contract_process]]
- [[currency]]
- [[defined_relationship]]
- [[definition]]
- [[description]]
- [[employee]]
- [[employer]]
- [[employment]]
- [[ending_of_ownership]]
- [[enumerated_class]]
- [[event]]
- [[exchange_of_goods_and_money]]
- [[function_]]
- [[functional_object]]
- [[functional_system]]
- [[functional_system_component]]
- [[identification]]
- [[identification_of_physical_quantity]]
- [[in_place_biological_component]]
- [[individual]]
- [[installed_functional_system_component]]
- [[installed_object]]
- [[intentionally_constructed_object]]
- [[kind_of_activity]]
- [[kind_of_association]]
- [[kind_of_biological_object]]
- [[kind_of_biological_system]]
- [[kind_of_biological_system_component]]
- [[kind_of_functional_object]]
- [[kind_of_functional_system]]
- [[kind_of_functional_system_component]]
- [[kind_of_individual]]
- [[kind_of_intentionally_constructed_object]]
- [[kind_of_ordinary_biological_object]]
- [[kind_of_ordinary_functional_object]]
- [[kind_of_ordinary_physical_object]]
- [[kind_of_organization]]
- [[kind_of_organization_component]]
- [[kind_of_party]]
- [[kind_of_person]]
- [[kind_of_physical_object]]
- [[kind_of_physical_property]]
- [[kind_of_physical_quantity]]
- [[kind_of_position]]
- [[kind_of_relationship_with_restriction]]
- [[kind_of_relationship_with_signature]]
- [[kind_of_socially_constructed_object]]
- [[kind_of_system]]
- [[kind_of_system_component]]
- [[language_community]]
- [[money_asset]]
- [[offer]]
- [[offer_and_acceptance_for_goods]]
- [[offer_for_goods]]
- [[offering]]
- [[ordinary_biological_object]]
- [[ordinary_functional_object]]
- [[ordinary_physical_object]]
- [[organization]]
- [[organization_component]]
- [[owner]]
- [[ownership]]
- [[participant]]
- [[party]]
- [[pattern]]
- [[period_of_time]]
- [[person]]
- [[person_in_position]]
- [[physical_object]]
- [[physical_property]]
- [[physical_property_range]]
- [[physical_quantity]]
- [[physical_quantity_range]]
- [[plan]]
- [[point_in_time]]
- [[position]]
- [[possible_world]]
- [[price]]
- [[product_brand]]
- [[product_offering]]
- [[reaching_agreement]]
- [[recognizing_language_community]]
- [[relationship]]
- [[representation_by_pattern]]
- [[representation_by_sign]]
- [[requirement]]
- [[requirement_specification]]
- [[role]]
- [[sale_of_goods]]
- [[sales_product]]
- [[sales_product_instance]]
- [[sales_product_version]]
- [[scale]]
- [[sign]]
- [[socially_constructed_activity]]
- [[socially_constructed_object]]
- [[spatio_temporal_extent]]
- [[specialization]]
- [[state]]
- [[state_of_activity]]
- [[state_of_amount_of_money]]
- [[state_of_association]]
- [[state_of_biological_object]]
- [[state_of_biological_system]]
- [[state_of_biological_system_component]]
- [[state_of_functional_object]]
- [[state_of_functional_system]]
- [[state_of_functional_system_component]]
- [[state_of_intentionally_constructed_object]]
- [[state_of_language_community]]
- [[state_of_ordinary_biological_object]]
- [[state_of_ordinary_functional_object]]
- [[state_of_ordinary_physical_object]]
- [[state_of_organization]]
- [[state_of_organization_component]]
- [[state_of_party]]
- [[state_of_person]]
- [[state_of_physical_object]]
- [[state_of_position]]
- [[state_of_sales_product_instance]]
- [[state_of_sign]]
- [[state_of_socially_constructed_activity]]
- [[state_of_socially_constructed_object]]
- [[state_of_system]]
- [[state_of_system_component]]
- [[system]]
- [[system_component]]
- [[temporal_composition]]
- [[thing]]
- [[transfer_of_ownership]]
- [[transfer_of_ownership_of_money]]
- [[transferee]]
- [[transferor]]
- [[unit_of_measure]]

### Select Types

- [[participant_in_activity_or_association]]

[//begin]: # "Autogenerated link references for markdown compatibility"
[abstract_object]: entities/abstract_object "Abstract Object"
[acceptance_of_offer]: entities/acceptance_of_offer "Acceptance of Offer"
[acceptance_of_offer_for_goods]: entities/acceptance_of_offer_for_goods "Acceptance of Offer for Goods"
[activity]: entities/activity "Activity"
[aggregation]: entities/aggregation "Aggregation"
[agree_contract]: entities/agree_contract "Agree Contract"
[agreement_execution]: entities/agreement_execution "Agreement Execution"
[agreement_process]: entities/agreement_process "Agreement Process"
[amount_of_money]: entities/amount_of_money "Amount of Money"
[asset]: entities/asset "Asset"
[association]: entities/association "Association"
[beginning_of_ownership]: entities/beginning_of_ownership "Beginning of Ownership"
[biological_object]: entities/biological_object "Biological Object"
[biological_system]: entities/biological_system "Biological System"
[biological_system_component]: entities/biological_system_component "Biological System Component"
[class]: entities/class "Class"
[class_of_abstract_object]: entities/class_of_abstract_object "Class of Abstract Object"
[class_of_activity]: entities/class_of_activity "Class of Activity"
[class_of_agree_contract]: entities/class_of_agree_contract "Class of Agree Contract"
[class_of_agreement_execution]: entities/class_of_agreement_execution "Class of Agreement Execution"
[class_of_agreement_process]: entities/class_of_agreement_process "Class of Agreement Process"
[class_of_amount_of_money]: entities/class_of_amount_of_money "Class of Amount of Money"
[class_of_association]: entities/class_of_association "Class of Association"
[class_of_biological_object]: entities/class_of_biological_object "Class of Biological Object"
[class_of_biological_system]: entities/class_of_biological_system "Class of Biological System"
[class_of_biological_system_component]: entities/class_of_biological_system_component "Class of Biological System Component"
[class_of_class]: entities/class_of_class "Class of Class"
[class_of_class_of_spatio_temporal_extent]: entities/class_of_class_of_spatio_temporal_extent "Class of Class of Spatio-Temporal Extent"
[class_of_contract_execution]: entities/class_of_contract_execution "Class of Contract Execution"
[class_of_contract_process]: entities/class_of_contract_process "Class of Contract Process"
[class_of_event]: entities/class_of_event "Class of Event"
[class_of_functional_object]: entities/class_of_functional_object "Class of Functional Object"
[class_of_functional_system]: entities/class_of_functional_system "Class of Functional System"
[class_of_functional_system_component]: entities/class_of_functional_system_component "Class of Functional System Component"
[class_of_in_place_biological_component]: entities/class_of_in_place_biological_component "Class of In-Place Biological Component"
[class_of_individual]: entities/class_of_individual "Class of Individual"
[class_of_installed_functional_system_component]: entities/class_of_installed_functional_system_component "Class of Installed Functional System Component"
[class_of_installed_object]: entities/class_of_installed_object "Class of Installed Object"
[class_of_intentionally_constructed_object]: entities/class_of_intentionally_constructed_object "Class of Intentionally Constructed Object"
[class_of_offer]: entities/class_of_offer "Class of Offer"
[class_of_ordinary_biological_object]: entities/class_of_ordinary_biological_object "Class of Ordinary Biological Object"
[class_of_ordinary_functional_object]: entities/class_of_ordinary_functional_object "Class of Ordinary Functional Object"
[class_of_ordinary_physical_object]: entities/class_of_ordinary_physical_object "Class of Ordinary Physical Object"
[class_of_organization]: entities/class_of_organization "Class of Organization"
[class_of_organization_component]: entities/class_of_organization_component "Class of Organization Component"
[class_of_participant]: entities/class_of_participant "Class of Participant"
[class_of_party]: entities/class_of_party "Class of Party"
[class_of_period_of_time]: entities/class_of_period_of_time "Class of Period of Time"
[class_of_person]: entities/class_of_person "Class of Person"
[class_of_person_in_position]: entities/class_of_person_in_position "Class of Person in Position"
[class_of_physical_object]: entities/class_of_physical_object "Class of Physical Object"
[class_of_physical_property]: entities/class_of_physical_property "Class of Physical Property"
[class_of_physical_quantity]: entities/class_of_physical_quantity "Class of Physical Quantity"
[class_of_point_in_time]: entities/class_of_point_in_time "Class of Point in Time"
[class_of_position]: entities/class_of_position "Class of Position"
[class_of_possible_world]: entities/class_of_possible_world "Class of Possible World"
[class_of_reaching_agreement]: entities/class_of_reaching_agreement "Class of Reaching Agreement"
[class_of_relationship]: entities/class_of_relationship "Class of Relationship"
[class_of_representation]: entities/class_of_representation "Class of Representation"
[class_of_sales_product_instance]: entities/class_of_sales_product_instance "Class of Sales Product Instance"
[class_of_sign]: entities/class_of_sign "Class of Sign"
[class_of_socially_constructed_activity]: entities/class_of_socially_constructed_activity "Class of Socially Constructed Activity"
[class_of_socially_constructed_object]: entities/class_of_socially_constructed_object "Class of Socially Constructed Object"
[class_of_spatio_temporal_extent]: entities/class_of_spatio_temporal_extent "Class of Spatio-Temporal Extent"
[class_of_state]: entities/class_of_state "Class of State"
[class_of_state_of_activity]: entities/class_of_state_of_activity "Class of State of Activity"
[class_of_state_of_amount_of_money]: entities/class_of_state_of_amount_of_money "Class of State of Amount of Money"
[class_of_state_of_association]: entities/class_of_state_of_association "Class of State of Association"
[class_of_state_of_biological_object]: entities/class_of_state_of_biological_object "Class of State of Biological Object"
[class_of_state_of_biological_system]: entities/class_of_state_of_biological_system "Class of State of Biological System"
[class_of_state_of_biological_system_component]: entities/class_of_state_of_biological_system_component "Class of State of Biological System Component"
[class_of_state_of_functional_object]: entities/class_of_state_of_functional_object "Class of State of Functional Object"
[class_of_state_of_functional_system]: entities/class_of_state_of_functional_system "Class of State of Functional System"
[class_of_state_of_functional_system_component]: entities/class_of_state_of_functional_system_component "Class of State of Functional System Component"
[class_of_state_of_intentionally_constructed_object]: entities/class_of_state_of_intentionally_constructed_object "Class of State of Intentionally Constructed Object"
[class_of_state_of_ordinary_biological_object]: entities/class_of_state_of_ordinary_biological_object "Class of State of Ordinary Biological Object"
[class_of_state_of_ordinary_functional_object]: entities/class_of_state_of_ordinary_functional_object "Class of State of Ordinary Functional Object"
[class_of_state_of_ordinary_physical_object]: entities/class_of_state_of_ordinary_physical_object "Class of State of Ordinary Physical Object"
[class_of_state_of_organization]: entities/class_of_state_of_organization "Class of State of Organization"
[class_of_state_of_organization_component]: entities/class_of_state_of_organization_component "Class of State of Organization Component"
[class_of_state_of_party]: entities/class_of_state_of_party "Class of State of Party"
[class_of_state_of_person]: entities/class_of_state_of_person "Class of State of Person"
[class_of_state_of_physical_object]: entities/class_of_state_of_physical_object "Class of State of Physical Object"
[class_of_state_of_position]: entities/class_of_state_of_position "Class of State of Position"
[class_of_state_of_sales_product_instance]: entities/class_of_state_of_sales_product_instance "Class of State of Sales Product Instance"
[class_of_state_of_sign]: entities/class_of_state_of_sign "Class of State of Sign"
[class_of_state_of_socially_constructed_activity]: entities/class_of_state_of_socially_constructed_activity "Class of State of Socially Constructed Activity"
[class_of_state_of_socially_constructed_object]: entities/class_of_state_of_socially_constructed_object "Class of State of Socially Constructed Object"
[class_of_state_of_system]: entities/class_of_state_of_system "Class of State of System"
[class_of_state_of_system_component]: entities/class_of_state_of_system_component "Class of State of System Component"
[class_of_system]: entities/class_of_system "Class of System"
[class_of_system_component]: entities/class_of_system_component "Class of System Component"
[classification]: entities/classification "Classification"
[composition]: entities/composition "Composition"
[contract_execution]: entities/contract_execution "Contract Execution"
[contract_process]: entities/contract_process "Contract Process"
[currency]: entities/currency "Currency"
[defined_relationship]: entities/defined_relationship "Defined Relationship"
[definition]: entities/definition "Definition"
[description]: entities/description "Description"
[employee]: entities/employee "Employee"
[employer]: entities/employer "Employer"
[employment]: entities/employment "Employment"
[ending_of_ownership]: entities/ending_of_ownership "Ending of Ownership"
[enumerated_class]: entities/enumerated_class "Enumerated Class"
[event]: entities/event "Event"
[exchange_of_goods_and_money]: entities/exchange_of_goods_and_money "Exchange of Goods and Money"
[function_]: entities/function_ "Function"
[functional_object]: entities/functional_object "Functional Object"
[functional_system]: entities/functional_system "Functional System"
[functional_system_component]: entities/functional_system_component "Functional System Component"
[identification]: entities/identification "Identification"
[identification_of_physical_quantity]: entities/identification_of_physical_quantity "Identification of Physical Quantity"
[in_place_biological_component]: entities/in_place_biological_component "In-Place Biological Component"
[individual]: entities/individual "Individual"
[installed_functional_system_component]: entities/installed_functional_system_component "Installed Functional System Component"
[installed_object]: entities/installed_object "Installed Object"
[intentionally_constructed_object]: entities/intentionally_constructed_object "Intentionally Constructed Object"
[kind_of_activity]: entities/kind_of_activity "Kind of Activity"
[kind_of_association]: entities/kind_of_association "Kind of Association"
[kind_of_biological_object]: entities/kind_of_biological_object "Kind of Biological Object"
[kind_of_biological_system]: entities/kind_of_biological_system "Kind of Biological System"
[kind_of_biological_system_component]: entities/kind_of_biological_system_component "Kind of Biological System Component"
[kind_of_functional_object]: entities/kind_of_functional_object "Kind of Functional Object"
[kind_of_functional_system]: entities/kind_of_functional_system "Kind of Functional System"
[kind_of_functional_system_component]: entities/kind_of_functional_system_component "Kind of Functional System Component"
[kind_of_individual]: entities/kind_of_individual "Kind of Individual"
[kind_of_intentionally_constructed_object]: entities/kind_of_intentionally_constructed_object "Kind of Intentionally Constructed Object"
[kind_of_ordinary_biological_object]: entities/kind_of_ordinary_biological_object "Kind of Ordinary Biological Object"
[kind_of_ordinary_functional_object]: entities/kind_of_ordinary_functional_object "Kind of Ordinary Functional Object"
[kind_of_ordinary_physical_object]: entities/kind_of_ordinary_physical_object "Kind of Ordinary Physical Object"
[kind_of_organization]: entities/kind_of_organization "Kind of Organization"
[kind_of_organization_component]: entities/kind_of_organization_component "Kind of Organization Component"
[kind_of_party]: entities/kind_of_party "Kind of Party"
[kind_of_person]: entities/kind_of_person "Kind of Person"
[kind_of_physical_object]: entities/kind_of_physical_object "Kind of Physical Object"
[kind_of_physical_property]: entities/kind_of_physical_property "Kind of Physical Property"
[kind_of_physical_quantity]: entities/kind_of_physical_quantity "Kind of Physical Quantity"
[kind_of_position]: entities/kind_of_position "Kind of Position"
[kind_of_relationship_with_restriction]: entities/kind_of_relationship_with_restriction "Kind of Relationship with Restriction"
[kind_of_relationship_with_signature]: entities/kind_of_relationship_with_signature "Kind of Relationship with Signature"
[kind_of_socially_constructed_object]: entities/kind_of_socially_constructed_object "Kind of Socially Constructed Object"
[kind_of_system]: entities/kind_of_system "Kind of System"
[kind_of_system_component]: entities/kind_of_system_component "Kind of System Component"
[language_community]: entities/language_community "Language Community"
[money_asset]: entities/money_asset "Money Asset"
[offer]: entities/offer "Offer"
[offer_and_acceptance_for_goods]: entities/offer_and_acceptance_for_goods "Offer and Acceptance for Goods"
[offer_for_goods]: entities/offer_for_goods "Offer for Goods"
[offering]: entities/offering "Offering"
[ordinary_biological_object]: entities/ordinary_biological_object "Ordinary Biological Object"
[ordinary_functional_object]: entities/ordinary_functional_object "Ordinary Functional Object"
[ordinary_physical_object]: entities/ordinary_physical_object "Ordinary Physical Object"
[organization]: entities/organization "Organization"
[organization_component]: entities/organization_component "Organization Component"
[owner]: entities/owner "Owner"
[ownership]: entities/ownership "Ownership"
[participant]: entities/participant "Participant"
[party]: entities/party "Party"
[pattern]: entities/pattern "Pattern"
[period_of_time]: entities/period_of_time "Period of Time"
[person]: entities/person "Person"
[person_in_position]: entities/person_in_position "Person in Position"
[physical_object]: entities/physical_object "Physical Object"
[physical_property]: entities/physical_property "Physical Property"
[physical_property_range]: entities/physical_property_range "Physical Property Range"
[physical_quantity]: entities/physical_quantity "Physical Quantity"
[physical_quantity_range]: entities/physical_quantity_range "Physical Quantity Range"
[plan]: entities/plan "Plan"
[point_in_time]: entities/point_in_time "Point in Time"
[position]: entities/position "Position"
[possible_world]: entities/possible_world "Possible World"
[price]: entities/price "Price"
[product_brand]: entities/product_brand "Product Brand"
[product_offering]: entities/product_offering "Product Offering"
[reaching_agreement]: entities/reaching_agreement "Reaching Agreement"
[recognizing_language_community]: entities/recognizing_language_community "Recognizing Language Community"
[relationship]: entities/relationship "Relationship"
[representation_by_pattern]: entities/representation_by_pattern "Representation by Pattern"
[representation_by_sign]: entities/representation_by_sign "Representation by Sign"
[requirement]: entities/requirement "Requirement"
[requirement_specification]: entities/requirement_specification "Requirement Specification"
[role]: entities/role "Role"
[sale_of_goods]: entities/sale_of_goods "Sale of Goods"
[sales_product]: entities/sales_product "Sales Product"
[sales_product_instance]: entities/sales_product_instance "Sales Product Instance"
[sales_product_version]: entities/sales_product_version "Sales Product Version"
[scale]: entities/scale "Scale"
[sign]: entities/sign "Sign"
[socially_constructed_activity]: entities/socially_constructed_activity "Socially Constructed Activity"
[socially_constructed_object]: entities/socially_constructed_object "Socially Constructed Object"
[spatio_temporal_extent]: entities/spatio_temporal_extent "Spatio-Temporal Extent"
[specialization]: entities/specialization "Specialization"
[state]: entities/state "State"
[state_of_activity]: entities/state_of_activity "State of Activity"
[state_of_amount_of_money]: entities/state_of_amount_of_money "State of Amount of Money"
[state_of_association]: entities/state_of_association "State of Association"
[state_of_biological_object]: entities/state_of_biological_object "State of Biological Object"
[state_of_biological_system]: entities/state_of_biological_system "State of Biological System"
[state_of_biological_system_component]: entities/state_of_biological_system_component "State of Biological System Component"
[state_of_functional_object]: entities/state_of_functional_object "State of Functional Object"
[state_of_functional_system]: entities/state_of_functional_system "State of Functional System"
[state_of_functional_system_component]: entities/state_of_functional_system_component "State of Functional System Component"
[state_of_intentionally_constructed_object]: entities/state_of_intentionally_constructed_object "State of Intentionally Constructed Object"
[state_of_language_community]: entities/state_of_language_community "State of Language Community"
[state_of_ordinary_biological_object]: entities/state_of_ordinary_biological_object "State of Ordinary Biological Object"
[state_of_ordinary_functional_object]: entities/state_of_ordinary_functional_object "State of Ordinary Functional Object"
[state_of_ordinary_physical_object]: entities/state_of_ordinary_physical_object "State of Ordinary Physical Object"
[state_of_organization]: entities/state_of_organization "State of Organization"
[state_of_organization_component]: entities/state_of_organization_component "State of Organization Component"
[state_of_party]: entities/state_of_party "State of Party"
[state_of_person]: entities/state_of_person "State of Person"
[state_of_physical_object]: entities/state_of_physical_object "State of Physical Object"
[state_of_position]: entities/state_of_position "State of Position"
[state_of_sales_product_instance]: entities/state_of_sales_product_instance "State of Sales Product Instance"
[state_of_sign]: entities/state_of_sign "State of Sign"
[state_of_socially_constructed_activity]: entities/state_of_socially_constructed_activity "State of Socially Constructed Activity"
[state_of_socially_constructed_object]: entities/state_of_socially_constructed_object "State of Socially Constructed Object"
[state_of_system]: entities/state_of_system "State of System"
[state_of_system_component]: entities/state_of_system_component "State of System Component"
[system]: entities/system "System"
[system_component]: entities/system_component "System Component"
[temporal_composition]: entities/temporal_composition "Temporal Composition"
[thing]: entities/thing "Thing"
[transfer_of_ownership]: entities/transfer_of_ownership "Transfer of Ownership"
[transfer_of_ownership_of_money]: entities/transfer_of_ownership_of_money "Transfer of Ownership of Money"
[transferee]: entities/transferee "Transferee"
[transferor]: entities/transferor "Transferor"
[unit_of_measure]: entities/unit_of_measure "Unit of Measure"
[participant_in_activity_or_association]: select/participant_in_activity_or_association "Participant in Activity or Association"
[//end]: # "Autogenerated link references"
