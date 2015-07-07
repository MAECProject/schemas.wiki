**Status**: Open  
**Comment Period Closes**:      
**Affects Backwards Compatibility**: Yes   
**Relevant Issues**: https://github.com/MAECProject/schemas/issues/74

#### Background Information
Currently, relationships in MAEC (such as those between Malware Subjects) are defined on their respective objects, making them single-ended and cumbersome to define and use. To make relationships easier to use, define, and more flexible, we suggest deprecating their current, object-defined implementation, and instead make them top-level entities.

#### Proposal

We propose to deprecate object-defined relationships in favor of top-level relationships. Such top-level relationships would have several benefits over the existing object-defined (e.g., on the Malware Subject) relationships:
* Each relationship would now be bi-directional
    * i.e., capturing both source and target 
* Relationships would be more flexible
     * Relationships between any two identifiable entities can be expressed
     * Relationships that weren't possible with object-defined relationships can now be expressed
* Relationships would be easier to use and define
    * All relationships would now reside in the same place

Accordingly, this would involve deprecating the following types and fields:  

The following schema types would be deprecated: `maecBundle:CollectionsType`, `maecBundle:BehaviorCollectionListType`, `maecBundle:BehaviorCollectionType`, `maecBundle:ActionCollectionListType`, `maecBundle:ActionCollectionType`, `maecBundle:ObjectCollectionListType`, `maecBundle:ObjectCollectionType`, `maecBundle:CandidateIndicatorCollectionListType`, `maecBundle:CandidateIndicatorCollectionType`, `maecBundle:BaseCollectionType`.

A new `CollectionType` schema type would be defined in the MAEC Package schema with the following fields:

|Field|Type|Multiplicity|Description|
|----|----|----|----|
|id|`QName`|1|The id field specifies a unique identifier for the Collection.|
|entity_type|`maecVocabs:CollectionEntityTypeEnum`|0-1|The entity_type field specifies the type of MAEC entity that is captured in the Collection. Example types would be 'Object' or 'Various'.|
|Name|`string`|0-1|The Name field specifies the name of the Collection.|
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
1. Should Collections be able to capture any set of related entities?
1. Is the `CollectionType` schema type reasonably defined?
1. Is the entity_type field useful and necessary?
1. Should Relationships be used to associate Collections with Malware Subjects?
1. Are there alternative solutions to making Collections more meaningful and easier to use?
