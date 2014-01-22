**Status**: Open  
**Comment Period Closes**:  January xx, 2014  
**Affects Backwards Compatibility**: No  
**Relevant Issue**: https://github.com/MAECProject/schemas/issues/23

#### Background Information
The latest several releases of MAEC have included discrete vocabularies relevant to the description of malware operations with MAEC, including those used for describing the Actions that malware performs when executed. These vocabularies, while expansive, have some entries that have been identified by ourselves or by the MAEC community as being useful to add, in order to have a more complete set of vocabularies for use in accurately capturing malware Actions.

#### Proposal
We propose to expand the following existing enumerations with the new entries described below. Note that each updated enumeration and vocabulary will also have its version modified to `1.1`; the previous version of the vocabulary and enumeration will be retained in the schema to ensure backwards compatibility between all version of MAEC 4.x.

### NetworkActionNameEnum
|Value|Description|
|----|----|
|send network packet|Specifies the defined action of send a packet on a network.|
|receive network packet|Specifies the defined action of receiving a packet on a network.|

### DeviceDriverActionNameEnum
|Value|Description|
|----|----|
|emulate driver|Specifies the defined action of emulating an existing device driver.|

### FileActionNameEnum
|Value|Description|
|----|----|
|execute file|Specifies the defined action of executing an existing file.|
|hide file|Specifies the defined action of hiding an existing file.|

### DirectoryActionNameEnum
|Value|Description|
|----|----|
|hide directory|Specifies the defined action of hiding an existing directory.|

### ServiceActionNameEnum
|Value|Description|
|----|----|
|stop service|Specifies the defined action of stopping a running service.|

#### Impact
There is no expected compatibility impact.

#### Requested Feedback

1. Do the additions to these vocabularies and their descriptions make sense? 
2. Are there any other Action names that we should consider adding to these or any other MAEC Action name vocabularies?
