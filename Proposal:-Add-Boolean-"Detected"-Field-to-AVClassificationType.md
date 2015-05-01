**Status**: Open  
**Comment Period Closes**: 
**Affects Backwards Compatibility**: No   
**Relevant Issue**: https://github.com/MAECProject/schemas/issues/109

#### Background Information
Currently, there is not way to specify whether or not a particular AV tool actually detected a malware sample.

#### Proposal

We propose the addition of a Boolean `detected` field to the AVClassificationType:

|Field|Type|Multiplicity|Description|
|----|----|----|----|
|detected|`Boolean`|0-1|The Detected field specifies whether or not the AV tool specified in AVClassificationType has detected the malware instance that is characterized by the Malware Subject.|

While the presence of the `Classification_Name` field implies that the AV tool has detected the malware instance, the `detected` field will make the fact explicit. In addition, the field aligns well with the VirusTotal API output, which includes a detected flag.
#### Example

```xml
<Malware_Subject>
    <Malware_Instance_Name confidence="medium">CryptoLocker.B</Malware_Instance_Name>
    <Malware_Instance_Family confidence="high">CryptoLocker</Malware_Instance_Name>
</Malware_Subject>
```

#### Impact
The flag is optional, so there is no expected compatibility impact. 

#### Requested Feedback

1. Does it make sense to add an explicit `detected` field?
