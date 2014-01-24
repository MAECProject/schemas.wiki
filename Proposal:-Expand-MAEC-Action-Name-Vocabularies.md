**Status**: Open  
**Comment Period Closes**:  January 29, 2014  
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
|close file|Specifies the defined action of closing an existing file that was opened for reading or writing.|

### DirectoryActionNameEnum
|Value|Description|
|----|----|
|hide directory|Specifies the defined action of hiding an existing directory.|

### DiskActionNameEnum
|Value|Description|
|----|----|
|emulate disk|Specifies the defined action of emulating an existing disk.|
|list disks|Specifies the defined action of listing all disks available on a system.|
|monitor disk|Specifies the defined action of monitoring an existing disk for changes.|

### ServiceActionNameEnum
|Value|Description|
|----|----|
|stop service|Specifies the defined action of stopping a running service.|

### UserActionNameEnum
|Value|Description|
|----|----|
|change password|Specifies the defined action of changing an existing user's password.|
|add user to group|Specifies the defined action of adding an existing user to an existing group.|
|remove user from group|Specifies the defined action of removing an existing user from an existing group.|
|invoke user privilege|Specifies the defined action of invoking a privilege given to an existing user.|

### HookingActionNameEnum
|Value|Description|
|----|----|
|hide hook|Specifies the defined action of hiding an existing hook.|

### LibraryActionNameEnum
|Value|Description|
|----|----|
|perform api call|Specifies the defined action of performing an api call.|

#### Impact
There is no expected compatibility impact.

#### Requested Feedback

1. Do the additions to these vocabularies and their descriptions make sense? 
2. Are there any other Action names that we should consider adding to these or any other MAEC Action name vocabularies?
