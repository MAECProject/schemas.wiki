**Status**: Open  
**Comment Period Closes**:  February 3, 2014  
**Affects Backwards Compatibility**: No  
**Relevant Issue**: https://github.com/MAECProject/schemas/issues/39

#### Background Information
Like all software, malware can contains bugs that cause exceptions to be raised when the malware is executed. These exceptions can be caught during malware sandboxing and can provide insight into, for instance, the dependencies that the malware may rely on, or information that may be useful for the purposes of debugging and reverse engineering. Thus, it would be useful to add a structured way of capturing these fatal exceptions in MAEC.

#### Proposal

We propose the addition of a new type for the capture of exceptions, the `MalwareExceptionType`, which will be added to the MAEC Package Schema. The DynamicAnalysisMetadataType will then be updated with a new `Exception` field to use this new type:

|Field|Type|Multiplicity|Description|
|----|----|----|----|
|Exception|`MalwareExceptionType`|0-N|The Exception field captures a single exception that was generated during the execution of the malware instance. More than one exception can be captured through the use of multiple instances of this field.|

We propose that the new `MalwareExceptionType` will have the following fields:

|Field|Type|Multiplicity|Description|
|----|----|----|----|
|is_fatal|`xs:boolean`|0-1|The is_fatal field specifies whether the exception is fatal; that is, whether it caused the malware instance to terminate.|
|Exception_Code|`xs:string`|0-1|The Exception_Code field captures the particular code that identifies the type of exception that occurred.|
|Exception_Type|`xs:string`|0-1|The Exception_Type field captures the type of exception that occurred, as referenced by the exception code captured in the Exception_Code field.|
|Faulting_Address|`xs:hexBinary`|0-1|The Faulting_Address field captures the executing memory address that caused the exception.|
|Description|`xs:string`|0-1|The Description field captures the textual description of the exception that may have been returned.|

#### Impact
There is no expected compatibility impact. 

#### Requested Feedback

1. Does it make sense to add such a capability to MAEC?
1. Do the defined types, their child properties, and their datatypes makes sense? Should they be changed in any way?
