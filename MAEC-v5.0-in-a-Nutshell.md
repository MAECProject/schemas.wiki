Given the current slate of (extensive) proposals around changes in MAEC v5.0, it may be difficult to grasp what the full proposed set of changes entails, especially in comparison to previous versions of MAEC. As such, this document is intended to provide an overview of these changes, based on their rationale for being included. 

## Rationale: Simplification & Reduction of Complexity
The vast majority of major, non backwards compatible changes in MAEC v5.0 revolve around simplifying the data model for both content producers and consumers. 

### MAEC Bundle & Container Deprecation
The MAEC Bundle is a separate MAEC output format for malware data that was largely an artifact of early versions of MAEC. With the addition of the MAEC Package and Malware Subject constructs, it has been rendered unnecessary. Accordingly, the MAEC Container was added to support potential use cases around MAEC Package management, but has not been widely used. Thus, deprecating both the MAEC Bundle and MAEC Container allows us to simplify the data model (including removing unnecessary layers of abstraction) and focus on supporting only a single output format, the MAEC Package.

