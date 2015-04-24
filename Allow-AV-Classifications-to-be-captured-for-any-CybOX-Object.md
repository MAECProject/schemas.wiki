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

Because the Bundle format will be deprecated, `maecBundle:AVClassificationTypes` and `maecBundle:AVClassificationType` will be deprecated.

We propose a new `maecPackage:AVClassificationTypes` as follows:

|Field|Type|Multiplicity|Description|
|----|----|----|----|
|AV_Classification|`AVClassificationType`|0-*|The AV_Classification field captures a single AV classification of the malware instance object.|


We propose a new `maecPackage:AVClassificationType` which will extend the `cyboxCommon:ToolInformationType` base type with the following fields:

|Field|Type|Multiplicity|Description|
|----|----|----|----|
|confidence|`ConfidenceMeasureEnum`|0-1|The confidence field specifies the relative confidence in the accuracy of the assigned malware instance or malware family name.|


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
