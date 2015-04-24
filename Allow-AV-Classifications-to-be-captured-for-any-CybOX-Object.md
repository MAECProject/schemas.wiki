**Status**: Open  
**Comment Period Closes**:    
**Affects Backwards Compatibility**: No   
**Relevant Issues**: https://github.com/MAECProject/schemas/issues/99

#### Background Information
Currently, AV Classifications can only be captured for a malware instance characterized by a Malware Subject or Bundle (via the Malware_Instance_Object_Attributes). Unfortunately this means that AV Classifications cannot be captured for other CybOX Objects, such as those that result from Actions.

#### Related Proposals
This proposal is related to the following proposed changes to the schema:
https://github.com/MAECProject/schemas/wiki/Proposal:-Deprecate-MAEC-Bundle-(as-output-format)

#### Proposal

We propose to make the `AVClassificationType` an extension of the CybOX `DomainSpecificAttributesType`, so that it can be used in the `Domain_Specific_Object_Properties` field on a CybOX Object.

The `maecBundle:AVClassificationsType` and the `maecBundle:AVClassificationType` will be deprecated.

We propose a new `maecPackage:AVClassificationsType` (same as the deprecated MAEC Bundle version) to capture a set of one or more AV Classifications:

|Field|Type|Multiplicity|Description|
|----|----|----|----|
|AV_Classification|`AVClassificationType`|1-*|The AV_Classification field captures a single AV classification of an Object.|

The new `maecPackage:AVClassificationType` (similar to the deprecated MAEC Bundle version) characterizes AV-classification related data and extends the `cybox:DomainSpecificAttributesType` base type with the following fields:

|Field|Type|Multiplicity|Description|
|----|----|----|----|
|id|`QName`|0-1|The id field specifies a unique identifier for the AV Classification.|
|scan_date|`dateTime`|0-1|The scan_date field specifies the date and time of the scan. This field can be used to capture how a scan changes over time.|
|Name|`string`|0-1|The Name field specifies the name of the AV tool.|
|Vendor|`string`|0-1|The Vendor field specifies the vendor organization for the tool.|
|Engine_Version|`string`|0-1|The Engine_Version field captures the version of the AV engine used by the AV scanner tool that assigned the classification to the malware instance.|
|Definition_Version|`string`|0-1|The Definition_Version field captures the version of the AV definitions used by the AV scanner tool that assigned the classification to the malware instance.|
|Classification_Name|`string`|0-1|The Classification_Name field captures the classification assigned to the malware instance by the AV scanner tool characterized in the CybOX Vendor and (Product) Name fields.|

The id field (defined in `cyboxCommon:ToolInformationType`) can be used to reference an AV classification from an Analysis.

Note that `maecPackage:AVClassificationType` duplicates the Name and Vendor fields from `cyboxCommon:ToolInformationType`.

#### Example

```xml
<Object>
    <Domain_Specific_Object_Properties xsi:type="maec:AVClassificationsType">
      <AV_Classification id="avclass-1" scan_date="2010-05-15T03:38:44">
          <Name>Security Essentials</Name>
          <Vendor>Microsoft</Vendor>
          <Engine_Version>4.2.3</Engine_Version>
          <Definition_Version>032415-0011</Definition_Version>
          <Classification_Name>Zeus.A.D</Classification_Name>
      </AV_Classification>
      <AV_Classification id="avclass-2" scan_date="2012-02-11T08:36:14">
          <Name>Security Essentials</Name>
          <Vendor>Microsoft</Vendor>
          <Engine_Version>5.1.0</Engine_Version>
          <Definition_Version>053514-0062</Definition_Version>
          <Classification_Name>Zeus.D.C</Classification_Name>
      </AV_Classification>
    </Domain_Specific_Object_Properties>
    <Properties xsi:type="FileObj:FileObjectType">
       <File_Name>kernal32.dll</File_Name>
    </Properties>
</Object>
```

#### Impact
This change will not be backward compatible and is one of several revisions planned in new major version.

#### Requested Feedback

1. Alternatively, AV Classifications could be defined as a top level object in a MAEC Package. Would this be preferable?
