**Status**: OPEN  
**Comment Period Closes**: September XXXX, 2015  
**Affects Backwards Compatibility**: Yes   
**Relevant Issues**: None

#### Background Information
Currently, MAEC allows Actions, Behaviors, and Capabilities to be used in two distinct ways in a MAEC document: they can be defined in place, or used to reference another entity (of the same type) via its id field. While this offers a great deal of flexibility for producers of MAEC content, it also leads to inconsistencies by having both inlined and referenced entities. Therefore, to simply how entities are captured and represented in MAEC, we propose making these entities top-level - that is, they would only be allowed to be defined in a single location and must be referenced for all other uses.   

Note that as indicated in the Related Proposals section below, we previously proposed that Collections, Relationships, Objects, and Tools also be top-level entities in MAEC 5.0. 

#### Related Proposals
This proposal is related to the following proposed changes to the schema:
* https://github.com/MAECProject/schemas/wiki/Proposal:-Deprecate-MAEC-Bundle-(as-a-concept-and-output-format)
* https://github.com/MAECProject/schemas/wiki/Proposal:-Make-Collections-Top-Level-Entities
* https://github.com/MAECProject/schemas/wiki/Proposal:-Make-Relationships-Top-Level-Entities
* https://github.com/MAECProject/schemas/wiki/Proposal:-Make-CybOX-Objects-Top-Level-Entities
* https://github.com/MAECProject/schemas/wiki/Proposal:-Make-Tools-Top-Level-Entities

#### Proposal

The core of this proposal revolves around using top-level entity lists in the MAEC Package to define Actions, Behaviors, and Capabilities and then replacing all other uses of Actions, Behaviors, and Capabilities with references to those entities. This will enable more efficient re-use of MAEC entities (e.g., if two or more Malware Subjects have the same Capability, the Capability can be defined once and referenced by both Malware Subjects). Making these entities top-level will also: 

* Allow the arbitrary characterization and sharing of Actions, Behaviors, and Capabilities without having to associate them with a Malware Subject.
* Eliminate any confusion as to when these entities should be defined inline or references.
* Make make it easier to extract and manipulate these entities because they will all be in one location.

We recognize that making Actions, Behaviors, and Capabilities top-level entities may make creating content more difficult for consumers because these entities will initially have to be referenced and then de-referenced; however, these potential issues can be handled effectively in an API.

***

This change will require three new fields in the `PackageType` of the MAEC Package schema for capturing all Actions, Behaviors, and Capabilities in a MAEC document:

|Field|Type|Multiplicity|Description|
|----|----|----|----|
|Actions|`maecCore:ActionListType`|0-1|The Actions field captures a set of one or more Actions relevant to the Package content.|
|Behaviors|`maecCore:BehaviorListType`|0-1|The Behaviors field captures a set of one or more Behaviors relevant to the Package content.|
|Capabilities|`maecCore:CapabilityListType`|0-1|The Capabilities field captures a set of one or more Capabilities relevant to the Package content.|

***

As outlined in <a href="https://github.com/MAECProject/schemas/wiki/Proposal:-Deprecate-MAEC-Bundle-(as-a-concept-and-output-format)">MAEC Bundle Deprecation proposal</a>, the MAEC Bundle will be renamed to "MAEC Core" and will include the following name changes:
* `maecBundle:ActionListType` will be renamed `maecCore:ActionListType`
* `maecBundle:BehaviorListType` will be renamed `maecCore:BehaviorListType`
* `maecBundle:CapabilityListType` will be renamed `maecCore:CapabilityListType`

#### Example 

This example assumes that all related proposals will be implemented.

```xml
<MAEC_Package>
  <Collections>
    <Collection id="collection-1" association_type="network entities" maec_entity_type="actions">
      <Name>Test collection of network actions</Name>
      <Entity_Reference entity_idref="action-1"/>
      <Entity_Reference entity_idref="action-2"/>
      <Entity_Reference entity_idref="action-3"/>
    </Collection>
  </Collections>
  
  <Malware_Subjects>
    <Malware_Subject id="malware-subject-1">
     ...
    </Malware_Subject>
  </Malware_Subjects>
 
  <Relationships>
    <Relationship id="relationship-1" source_id="collection-1" target_id="malware-subject-1">
      <Type>belongs to</Type>
    </Relationship>
  </Relationships>
</MAEC_Package>
```

#### Impact
This change will not be backward compatible and is one of several revisions planned in new major version. 

#### Requested Feedback

1. Should Actions, Behaviors, and Capabilities be top-level entities?
1. Are there alternative solutions to making these entities easier to use?

