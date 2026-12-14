# Oslo kommune Object Identifiers (OID)

This repository describes systems or other objects identified by a Object Identifier within Oslo kommune (OID).

Oslo kommune has registered the OID 2.16.578.1.12.4.6.1 and this repository describes objects under this OID.

Objects are organised in the following hierarchy:

```
Oslo kommune
    Concept
        Object
            Instance of object (if applicable)
```

**Example:**

```
2.16.578.1.12.4.6.1             # Oslo kommune
2.16.578.1.12.4.6.1.1           # IT-system
2.16.578.1.12.4.6.1.1.1         # XDS registry Oslo kommune
2.16.578.1.12.4.6.1.1.1.1       # XDS registry Oslo kommune PROD
2.16.578.1.12.4.6.1.1.1.2       # XDS registry Oslo kommune TEST
```

## Registered OID's

### 2.16.578.1.12.4.6.1.1 system

Objects under this OID are systems operational within Oslo kommune. This is not a complete overview, but constist of systems that need an object identifier. 

#### 2.16.578.1.12.4.6.1.1.1 XDS registry Oslo kommune

System for sharing patient data via national program [Pasientens journaldokumenter (PJD)](https://www.nhn.no/tjenester/pasientens-journaldokumenter). Data is synchronised from various source systems and shared via API access.

##### 2.16.578.1.12.4.6.1.1.1.1 XDS registry Oslo kommune PROD

##### 2.16.578.1.12.4.6.1.1.1.2 XDS registry Oslo kommune TEST

#### 2.16.578.1.12.4.6.1.1.2 CGM Vision

Electronic Health Record (EHR) system used by Oslo kommunale legevakt

#### 2.16.578.1.12.4.6.1.1.2.1 CGM Vision Production

#### 2.16.578.1.12.4.6.1.1.2.2 CGM Vision Test

#### 2.16.578.1.12.4.6.1.1.2.3 CGM Vision UTV

#### 2.16.578.1.12.4.6.1.1.2.4 CGM Vision Origo

Test environment used by Oslo Origo

#### 2.16.578.1.12.4.6.1.1.3 DIG Test

DIG test clients. Never used with real patient data.

##### 2.16.578.1.12.4.6.1.1.3.1 DIG Test - XDS document sharing

Test client for document sharing (`repositoryUniqueId` for documents sent from the test page).
