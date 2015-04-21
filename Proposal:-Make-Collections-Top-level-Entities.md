**Status**: Open  
**Comment Period Closes**:    
**Affects Backwards Compatibility**: Yes   
**Relevant Issues**: https://github.com/MAECProject/schemas/issues/96

#### Background Information
Bundle Collections and top level container elements (e.g., Actions, Objects) serve similar functions. Collections could be refactored to be much simpler.

#### Related Proposals
This proposal is related to the following proposed changes to the schema:
https://github.com/MAECProject/schemas/wiki/Proposal:-Deprecate-MAEC-Bundle-(as-output-format)
https://github.com/MAECProject/schemas/wiki/Proposal:-Make-Relationships-Top-Level-Entities

#### Proposal

We propose to deprecate entity-specific collections in favor of defining Collections as top-level entities in a MAEC Package. This provides flexibility by permitting the capture of collections of any MAEC entity, including Malware Subjects. An "entity_type" field would define the type of entity captured in the Collection.  

There may be cases where a Collection must be associated with a particular Malware Subject. To handle this requirement, we propose using a first-class relationship.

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

1. Does the proposed deprecation of the MAEC Container make sense?
1. Is the proposed capture of multiple MAEC Packages in a single Package document reasonable?
1. Are there alternative solutions?
