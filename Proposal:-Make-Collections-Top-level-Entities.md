**Status**: Open  
**Comment Period Closes**:    
**Affects Backwards Compatibility**: Yes   
**Relevant Issues**: https://github.com/MAECProject/schemas/issues/96

#### Background Information
Bundle Collections are perhaps unnecessarily complicated. In particular, they use extensive element nesting, which makes them cumbersome to use (e.g., Collections -> Behavior_Collections -> Behavior_Collection). Also, Bundle Collections and top level container elements (e.g., Actions, Behaviors, Objects) serve similar functions - both store or reference MAEC entities.   

#### Related Proposals
This proposal is related to the following proposed changes to the schema:

https://github.com/MAECProject/schemas/wiki/Proposal:-Deprecate-MAEC-Bundle-(as-output-format)

https://github.com/MAECProject/schemas/wiki/Proposal:-Make-Relationships-Top-Level-Entities

#### Proposal

We propose to deprecate entity-specific collections in favor of defining Collections as top-level entities in a MAEC Package. An "entity_type" field would optionally define the type of entity captured in the Collection. Top level Collections provide flexibility by permitting the capture of collections of any MAEC entity, including Malware Subjects.   

The following schema types will be deprecated: `maecBundle:CollectionsType`, `maecBundle:BehaviorCollectionListType`, `maecBundle:BehaviorCollectionType`, `maecBundle:ActionCollectionListType`, `maecBundle:ActionCollectionType`, `maecBundle:ObjectCollectionListType`, `maecBundle:ObjectCollectionType`, `maecBundle:CandidateIndicatorCollectionListType`, `maecBundle:CandidateIndicatorCollectionType`, `maecBundle:BaseCollectionType`.

A new `CollectionType` schema type would be defined in the MAEC Package schema with the following fields:

|Field|Type|Multiplicity|Description|
|----|----|----|----|
|id|`QName`|1|The id field specifies a unique identifier for the Collection.|
|entity_type|`maecVocabs:
CollectionEntityTypeEnum`|0-1|The entity_type field specifies the type of MAEC entity that is captured in the Collection.|
|Name|`string`|0-1|The entity_type field specifies the type of MAEC entity that is captured in the Collection.|
|Entity_Reference|`QName`|0-*|The Entity_Reference field specifies the identifier of a MAEC entity that is captured in the Collection.|

There may be cases where a Collection must be associated with a particular Malware Subject. To handle this requirement, we propose using a first-class relationship (see example).

#### Example 

```xml
<MAEC_Package>
  <Collections>
    <Collection id="collection-1" entity_type="Action">
      <Name>Network Actions</Name>
      <Entity_Reference entity_id="action-1"/>
      <Entity_Reference entity_id="action-1"/>
      <Entity_Reference entity_id="action-1"/>
    </Collection>
  </Collections>

  <Malware_Subject id="malware-subject-1">
  ...
  </Malware_Subject>
 
  <Relationship source_id="malware-subject-1" target_id="collection-1">
    <Type>belongs to</Type>
  </Relationship>
</MAEC_Package>
```

#### Impact
This change will not be backward compatible and is one of several revisions planned in new major version. 

#### Requested Feedback

1. Should Collections be top-level entities?
1. Are the fields of `CollectionType` reasonably defined?
1. Should Relationships be used to associate Collections with Malware Subjects?
1. Are there alternative solutions?
1. Is the entity_type field useful and necessary?
