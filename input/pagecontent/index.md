# Add RESTful ATNA (Query and Feed)

**IHE IT Infrastructure Technical Framework Supplement**  
**HL7® FHIR® Release 4** (Using Resources at FMM Level 3 and Normative)  
**Rev. 3.6 – Trial Implementation**  
**Date:** November 25, 2025  
**Author:** IHE ITI Technical Committee  
**Email:** [iti@ihe.net](mailto:iti@ihe.net)

> Please verify you have the most recent version of this document. See the IHE Technical Frameworks site for Trial Implementation and Final Text versions and Public Comment versions.  
> Copyright © 2025: IHE International, Inc.

---

## Foreword

This is a supplement to the IHE IT Infrastructure Technical Framework V20. Each supplement undergoes a process of public comment and trial implementation before being incorporated into the volumes of the Technical Frameworks.

This supplement is published on November 25, 2025 for trial implementation and may be available for testing at subsequent IHE Connectathons. The supplement may be amended based on the results of testing. Following successful testing it will be incorporated into the IT Infrastructure Technical Framework. Comments are invited and may be submitted at [http://www.ihe.net/ITI_Public_Comments](http://www.ihe.net/ITI_Public_Comments).

This supplement describes changes to the existing technical framework documents.

* General information about IHE can be found at [IHE.net](https://www.ihe.net).
* Information about the IHE IT Infrastructure domain can be found at [IHE Domains](https://www.ihe.net/ihe_domains/).
* Information about the organization of IHE Technical Frameworks and Supplements and the process used to create them can be found at [Profiles and IHE Process](https://www.ihe.net/resources/profiles/).
* The current version of the IHE IT Infrastructure Technical Framework can be found at [https://profiles.ihe.net/ITI/index.html](https://profiles.ihe.net/ITI/index.html).

---

## Introduction to this Supplement

Whenever possible, IHE profiles are based on established and stable underlying standards. However, if an IHE domain determines that an emerging standard has high likelihood of industry adoption, and the standard offers significant benefits for the use cases it is attempting to address, the domain may develop IHE profiles based on such a standard. During Trial Implementation, the IHE domain will update and republish the IHE profile as the underlying standard evolves.

Product implementations and site deployments may need to be updated in order for them to remain interoperable and conformant with an updated IHE profile.

This Technical Framework Supplement incorporates content from Release 4 of the HL7® FHIR® standard. HL7 describes FHIR Change Management and Versioning at [https://www.hl7.org/fhir/versions.html](https://www.hl7.org/fhir/versions.html).

HL7 provides a rating of the maturity of FHIR content based on the FHIR Maturity Model (FMM): level 0 (draft) through N (Normative). See [http://hl7.org/fhir/versions.html#maturity](http://hl7.org/fhir/versions.html#maturity).

The FMM levels for FHIR content used in this supplement are:

| FHIR Resource Name | FMM Level |
| :--- | :--- |
| Bundle | N |
| AuditEvent | 3 |
| OperationOutcome | N |

This supplement extends the functionalities of the ATNA Profile by introducing RESTful operations that can be used to submit and retrieve audit records. This allows lightweight applications to easily manage the creation and access of audit information. This supplement is based on the FHIR protocol and uses FHIR `AuditEvent` Resources in order to exchange audit records content. This supplement also defines a query transaction that enables access to raw syslog messages.

---

## IHE Technical Frameworks General Introduction

The IHE Technical Framework General Introduction is shared by all of the IHE domain technical frameworks. Each technical framework volume contains links to this document where appropriate.

### 9 Copyright Licenses

IHE technical documents refer to, and make use of, a number of standards developed and published by several standards development organizations. Please refer to the IHE Technical Frameworks General Introduction, Chapter 9 - Copyright Licenses for copyright license information for frequently referenced base standards. Information pertaining to the use of IHE International copyrighted materials is also available there.

### 10 Trademark

IHE® and the IHE logo are trademarks of the Healthcare Information Management Systems Society in the United States and trademarks of IHE Europe in the European Community. Please refer to the IHE Technical Frameworks General Introduction, Chapter 10 - Trademark for information on their use.