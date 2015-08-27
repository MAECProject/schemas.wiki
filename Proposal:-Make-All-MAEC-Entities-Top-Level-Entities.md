**Status**: OPEN
**Comment Period Closes**: 2015  
**Affects Backwards Compatibility**: Yes   
**Relevant Issues**: None

#### Background Information
Currently, MAEC allows Actions, Behaviors, and Capabilities to be used in two distinct ways in a MAEC document: they can be defined in place, or used to reference another entity (of the same type) via its ID. While this offers a great deal of flexibility for producers of MAEC content, it also leads to inconsistencies by having both inlined and referenced entities. We have already proposed that Collections, Relationships, Objects, and Tools be top-level entities in MAEC 5.0. Therefore, to simply how entities are captured and represented in MAEC, we propose making <it>all</it> entities top-level - that is, they would only be allowed to be defined in a single location and must be referenced for all other uses.   

#### Related Proposals
This proposal is related to the following proposed changes to the schema:
* https://github.com/MAECProject/schemas/wiki/Proposal:-Make-Collections-Top-Level-Entities
* https://github.com/MAECProject/schemas/wiki/Proposal:-Make-Relationships-Top-Level-Entities
* https://github.com/MAECProject/schemas/wiki/Proposal:-Make-CybOX-Objects-Top-Level-Entities
* https://github.com/MAECProject/schemas/wiki/Proposal:-Make-Tools-Top-Level-Entities

#### Proposal

The core of this proposal revolves around using top-level entity lists in the MAEC Package to define Actions, Behaviors, and Capabilities and the associated replacement of all other uses of Actions, Behaviors, and Capabilities with references to those entities. This will enable more efficient re-use of MAEC entities (e.g., if two or more Malware Subjects have the same Capability, the Capability can be defined once and referenced by both Malware Subjects). It will also allow arbitrary characterization and sharing of Capabilities, Behaviors, and Actions without having to associate them with a Malware Subject.

We recognize that making Actions, Behaviors, and Capabilities top-level entities may make creating content more difficult for consumers because of the need to reference the corresponding entities and because consumers will need to perform additional de-referencing; however, these potential issues can be handled effectively in an API.

***

The following existing schema types would be deprecated: `maecBundle:CollectionsType`, `maecBundle:BehaviorCollectionListType`, `maecBundle:BehaviorCollectionType`, `maecBundle:ActionCollectionListType`, `maecBundle:ActionCollectionType`, `maecBundle:ObjectCollectionListType`, `maecBundle:ObjectCollectionType`, `maecBundle:CandidateIndicatorCollectionListType`, `maecBundle:CandidateIndicatorCollectionType`, `maecBundle:BaseCollectionType`, `maecPackage:GroupingRelationshipType`, `maecPackage:GroupingRelationshipListType`.

***

A new `CollectionType` schema type would be defined in the MAEC Package schema with the following fields:

|Field|Type|Multiplicity|Description|
|----|----|----|----|
|@id|`xs:QName`|1|The id field specifies a unique identifier for the Collection.|
|@maec_entity_type|`maecVocabs:CollectionEntityTypeEnum`|1|The required maec_entity_type field specifies the type of MAEC entity that is captured in the Collection, via the CollectionEntityTypeEnum. Example types would be 'objects' or 'various'. The default value is 'various'.|
|@association_type|`maecVocabs:CollectionAssociationTypeEnum`|0-1|The association type field specifies the nature of the contents of the Collection, via the CollectionAssociationTypeEnum.|
|Name|`xs:string`|0-1|The Name field specifies the name of the Collection.|
|Entity_Reference|`maecCore:EntityReferenceType`|0-*|The Entity_Reference field references an existing MAEC entity that is captured in the Collection, via its ID.|
|Association_Metadata|`maecPackage:AssociationMetadataType`|0-1|The Association_Metadata field captures metadata that may be relevant to specific association types as captured in the association_type field.|

There may be cases where a Collection must be associated with a particular Malware Subject. To handle this requirement, we propose using a first-class relationship (see example).

***

A new enumeration of possible MAEC entity types that can be captured as part of a collection, the `CollectionEntityTypeEnum`, would be created with the following values:

|Value|Description|
|----|----|
|malware subjects|The 'malware subjects' value specifies that the collection contains ONLY MAEC Malware Subjects.|
|actions|The 'actions' value specifies that the collection contains ONLY MAEC Malware Actions.|
|objects|The 'objects' value specifies that the collection contains ONLY CybOX Objects.|
|behaviors|The 'behaviors' value specifies that the collection contains ONLY MAEC Behaviors.|
|capabilities|The 'capabilities' value specifies that the collection contains ONLY MAEC Capabilities.|
|tools|The 'tools' value specifies that the collection contains ONLY MAEC Tools.|
|process trees|The 'process trees' value specifies that the collection contains ONLY MAEC Process Trees.|
|various|The 'various' value specifies that the collection contains various types of entities, such as Malware Actions AND CybOX Objects, for example.|

***

A new enumeration of possible Collection association types, the `CollectionAssociationTypeEnum`, would be created with the values below. It includes enumeration values associated with the existing `GroupingRelationshipTypeVocab`, where some values have been generalized to apply to any entity, not just Malware Subjects. The `GroupingRelationshipTypeVocab` and its corresponding enumeration would be deprecated.

|Value|Description|
|----|----|
|file system entities|The 'file system entities' value specifies that the Collection contains ONLY file system related entities; for example, this could include MAEC Actions that operate on files and/or CybOX File Objects.|
|network entities|The 'network entities' value specifies that the Collection contains ONLY network related entities; for example, this could include MAEC Actions that operate on sockets and/or CybOX Address Objects.|
|process entities|The 'process entities' value specifies that the Collection contains ONLY operating system process related entities; for example, this could include MAEC Actions that operate on processes and/or CybOX Process Objects.|
|memory entities|The 'process entities' value specifies that the Collection contains ONLY memory related entities; for example, this could include MAEC Actions that operate on system memory and/or CybOX Memory Objects.|
|ipc entities|The 'ipc entities' value specifies that the Collection contains ONLY interprocess-communication related entities; for example, this could include MAEC Actions that operate on mutexes and/or CybOX Mutex Objects.|
|device entities|The 'device entities' value specifies that the Collection contains ONLY system device related entities; for example, this could include MAEC Actions that operate on disks and/or CybOX Disk Objects.|
|registry entities|The 'registry entities' value specifies that the Collection contains ONLY Windows registry related entities; for example, this could include MAEC Actions that operate on registry keys and/or CybOX Windows Registry Key Objects.|
|service entities|The 'service entities' value specifies that the Collection contains ONLY Windows service related entities; for example, this could include MAEC Actions that operate on services and/or CybOX Windows Service Objects.|
|potential indicators|The 'potential indicators' value specifies that the Collection contains entities that could serve as potential indicators for a malware instance; for example, this could include specific CybOX File Objects that are created by the malware instance on a host system.|
|same malware family|The 'same malware family' value specifies that the Collection contains Malware Subjects that are all part of the same malware family.|
|clustered together|The 'clustered together' value specifies that the Collection contains entities that were clustered together by some algorithm or other capability.|
|observed together|The 'observed together' value specifies that the Collection contains entities that were abstractly observed together.|
|part of intrusion set|The 'part of intrusion set' value specifies that the Collection contains Malware Subjects that were found as part of the same malware intrusion set.|
|same malware toolkit|The 'same malware toolkit' value specifies that the Collection contains Malware Subjects that were created using the same malware toolkit, independent of toolkit version.|

***

Finally, a new `AssociationMetatdataType` schema type (based on the existing `GroupingRelationshipType`) would be defined in the MAEC Package schema with the following fields:

|Field|Type|Multiplicity|Description|
|----|----|----|----|
|Malware_Family_Name|`xs:string`|0-1|The Malware_Family_Name field specifies the name of the malware family referred to by the 'same malware family' association type.|
|Malware_Toolkit_Name|`xs:string`|0-1|The Malware_Toolkit_Name field specifies the name of the malware toolkit referred to by the 'same malware toolkit' association type.|
|Intrusion_Set_Name|`xs:string`|0-1|The Intrusion_Set_Name field specifies the name of the intrusion set referred to by the ‘part of intrusion set’ association type.|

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

1. Should Collections be top-level entities?
1. Should Collections be able to capture any set of related entities?
1. Is the `CollectionType` schema type reasonably defined?
1. Is the 'maec_entity_type' field useful and necessary?
1. Is the 'association_type' field aptly named and useful?
1. Do the values in the `CollectionAssociationTypeEnum` make sense? Are there any values that are missing and should be added?
1. What other fields should be added to `AssociationMetaDataType`?
1. Should Relationships be used to associate Collections with Malware Subjects?
1. Are there alternative solutions to making Collections more meaningful and easier to use?

