# Volume 1 – Profiles

## 9 Audit Trail and Node Authentication (ATNA)

The Audit Trail and Node Authentication (ATNA) Profile specifies the foundational elements needed by all forms of secure systems: node authentication, user authentication, event logging (audit), and telecommunications encryption. It is also used to indicate that other internal security properties such as access control, configuration control, and privilege restrictions are provided. Many other IHE profiles require or recommend grouping with ATNA actors as part of their security considerations.

The ATNA Profile defines capabilities to both send to and retrieve messages from an Audit Record Repository (ARR):

* The **Record Audit Event [ITI-20]** transaction enables a Secure Node, Secure Application or an Audit Record Forwarder to send a single or a group of Audit Records to an Audit Record Repository. This transaction supports encodings: syslog protocol over TLS, syslog protocol over UDP, or an HTTP POST of FHIR `AuditEvent` Resources.
* The **Retrieve ATNA Audit Event [ITI-81]** transaction enables an Audit Consumer to retrieve ATNA audit records stored within an Audit Record Repository. This transaction is based on a FHIR RESTful search operation on `AuditEvent` Resources.
* The **Retrieve Syslog Event [ITI-82]** transaction enables an Audit Consumer to search syslog messages stored in an Audit Record Repository. This transaction is defined as a RESTful operation. The search parameters are based on syslog metadata.

Note that audit events sent to the Audit Record Repository using Syslog protocol may not conform to ATNA Audit Events, so the Retrieve Syslog Event [ITI-82] transaction enables retrieval of audit records based on syslog metadata values.

*(Assicurati che il nome del file dell'immagine qui sotto corrisponda a quello salvato in `input/images/`)*

{% include img.html img="Figure_9.1-1.png" caption="Figure 9.1-1: Audit Trail and Node Authentication Diagram" %}

### Table 9.1-1: ATNA Profile - Actors and Transactions

| Actors | Transactions | Optionality | Reference |
| :--- | :--- | :--- | :--- |
| Audit Record Repository | Record Audit Event [ITI-20] | R | ITI TF-2: 3.20 |
| Audit Record Repository | Retrieve ATNA Audit Event [ITI-81] | O | ITI TF-2: 3.81 |
| Audit Record Repository | Retrieve Syslog Event [ITI-82] | O | ITI TF-2: 3.82 |
| Audit Consumer | Retrieve ATNA Audit Event [ITI-81] | O | ITI TF-2: 3.81 |
| Audit Consumer | Retrieve Syslog Event [ITI-82] | O | ITI TF-2: 3.82 |
| Audit Record Forwarder | Record Audit Event [ITI-20] | R | ITI TF-2: 3.20 |
| Secure Node | Authenticate Node [ITI-19] | R | ITI TF-2: 3.19 |
| Secure Node | Record Audit Event [ITI-20] | R | ITI TF-2: 3.20 |
| Secure Application | Authenticate Node [ITI-19] | R | ITI TF-2: 3.19 |
| Secure Application | Record Audit Event [ITI-20] | R | ITI TF-2: 3.20 |

### 9.1.1.3 Audit Record Repository

The Audit Record Repository receives event audit reports and stores them. It may be part of a federated network of repositories. It is expected to have analysis and reporting capabilities, but those capabilities are not specified as part of this profile. This profile does not specify the capacity of an Audit Record Repository, because the variety of deployment needs makes it impractical to set requirements for the event report volume or capacity needed.

The Audit Repository shall support:

1. At least one of the audit transport mechanisms specified in ITI TF-2: 3.20 (see Table 9.2-1).
2. Receipt of at least one of the IHE-specified audit message formats. Note that the message format is extensible to include both future IHE specifications (e.g., audit requirements for new IHE transactions) and private extensions.
3. Local security and privacy service protections and user access controls.

The Audit Record Repository may ignore or process messages in non-IHE message formats. This may be for backwards compatibility or other reasons.

The Audit Record Repository may support search capabilities as defined in ITI TF-2: 3.81 and 3.82.

### 9.1.1.5 Audit Consumer

The Audit Consumer queries an Audit Record Repository for syslog and ATNA audit records using Syslog metadata and ATNA audit record content. Subsequent processing of the query result is not defined in this profile.

---

## 9.2 ATNA Actor Options

Options that may be selected for this Integration Profile are listed in Table 9.2-1 along with the actors to which they apply. Dependencies between options when applicable are specified in notes.

Note: The "ATX" prefix in option names below marks alternatives for audit transport protocol, and the "STX" prefix marks alternatives for secure transport protocol, as defined in the Record Audit Event [ITI-20] transaction.

### Table 9.2-1: ATNA - Actors and Options

| Actor | Option Name | Vol. & Section |
| :--- | :--- | :--- |
| Audit Record Repository (Note 4) | Retrieve Audit Message | ITI TF-1: 9.2.3 |
| Audit Record Repository (Note 4) | Retrieve Syslog Message | ITI TF-1: 9.2.4 |
| Audit Record Repository (Note 4) | ATX: FHIR Feed | ITI TF-1: 9.2.7.1 |
| Audit Record Repository (Note 4) | ATX: TLS Syslog | ITI TF-1: 9.2.7.2 |
| Audit Record Repository (Note 4) | ATX: UDP Syslog | ITI TF-1: 9.2.7.3 |
| Audit Consumer | Retrieve Audit Message (Note 5) | ITI TF-1: 9.2.3 |
| Audit Consumer | Retrieve Syslog Message (Note 5) | ITI TF-1: 9.2.4 |
| Audit Record Forwarder (Note 4) | ATX: FHIR Feed | ITI TF-1: 9.2.7.1 |
| Audit Record Forwarder (Note 4) | ATX: TLS Syslog | ITI TF-1: 9.2.7.2 |
| Audit Record Forwarder (Note 4) | ATX: UDP Syslog | ITI TF-1: 9.2.7.3 |
| Secure Node (Note 1, Note 4) | Radiology Audit Trail | RAD TF-1: 2.2.1, RAD TF-3: 5.1 |
| Secure Node (Note 1, Note 4) | ATX: FHIR Feed | ITI TF-1: 9.2.7.1 |
| Secure Node (Note 1, Note 4) | ATX: TLS Syslog | ITI TF-1: 9.2.7.2 |
| Secure Node (Note 1, Note 4) | ATX: UDP Syslog | ITI TF-1: 9.2.7.3 |
| Secure Application (Note 1, Note 4) | Radiology Audit Trail | RAD TF-1: 2.2.1, RAD TF-3: 5.1 |
| Secure Application (Note 1, Note 4) | ATX: FHIR Feed | ITI TF-1: 9.2.7.1 |
| Secure Application (Note 1, Note 4) | ATX: TLS Syslog | ITI TF-1: 9.2.7.2 |
| Secure Application (Note 1, Note 4) | ATX: UDP Syslog | ITI TF-1: 9.2.7.3 |

* **Note 4:** This actor shall support at least one of the "ATX" Options. If a product's IHE Integration Statement does not declare one of these options, the reader should assume that the product supports the TLS or UDP Syslog Option.
* **Note 5:** The Audit Consumer shall support at least one of the two options defined.

### 9.2.3 Retrieve Audit Message Option

The Retrieve Audit Message Option enables search requests for audit records based upon message contents.

An Audit Consumer or Audit Record Repository that supports this option shall implement the Retrieve ATNA Audit Event [ITI-81] transaction.

The [ITI-81] transaction is a RESTful search from an Audit Consumer to an Audit Record Repository (ARR) using FHIR resources. The search response will reflect the contents of the data storage at the time of the search. IHE does not specify the criteria for message selection, archival, retention interval, etc. These are set by local policy and are often different for different Audit Record Repositories.

### 9.2.4 Retrieve Syslog Message Option

The Retrieve Syslog Message Option enables search requests for syslog messages based upon syslog metadata.

An Audit Consumer or Audit Record Repository that supports this option shall implement the Retrieve Syslog Event [ITI-82] transaction.

The [ITI-82] transaction is a RESTful search operation that searches syslog messages of any format or schema. The search request uses the syslog metadata only.

### 9.2.7 Audit Transport (ATX) Options

At least one of these options shall be supported. Many can be declared, for which the product must then be configurable to enable each of the supported Audit Transport Options.

#### 9.2.7.1 ATX: FHIR Feed Option

The ATX: FHIR Feed Option enables sending ATNA audit records using RESTful capabilities and FHIR resources.

An Audit Record Repository that supports this option shall implement the two RESTful interactions defined in the Record Audit Event [ITI-20] transaction. See ITI TF-2: 3.20.4.2 (Send Audit Resource) and 3.20.4.4 (Send Audit Bundle).

A Secure Node, Secure Application or Audit Record Forwarder that supports this option shall at least support one of the two RESTful interactions defined in the Record Audit Event [ITI-20] transaction. See ITI TF-2: 3.20.4.2 (Send Audit Resource) and 3.20.4.4 (Send Audit Bundle).

#### 9.2.7.2 ATX: TLS Syslog Option

---

## 9.3 ATNA Required Actor Groupings

### Table 9.3-1: ATNA - Required Actor Groupings

| ATNA Actor | Actor to be grouped with | Reference | Content Bindings Reference |
| :--- | :--- | :--- | :--- |
| Audit Record Repository | Consistent Time / Time Client | ITI TF-1: 7 | N/A |
| Audit Record Repository | ATNA / Secure Node or Secure Application | ITI TF-1: 9 | N/A |
| Audit Consumer | ATNA / Secure Node or Secure Application | ITI TF-1: 9 | N/A |

---

## 9.4.2 Use Cases

Sections 9.4.2.1, 9.4.2.2, and 9.4.2.3 describe three typical process flows for situations in which authorized users, unauthorized users, and unauthorized nodes attempt to gain access to protected health information (PHI).

Sections 9.4.2.4 and 9.4.2.5 describe use cases related to the retrieve capabilities of the Audit Record Repository.

### 9.4.2.4 Clinician Personal History of Study views process flow

A clinician wants to gather the history of studies she has accessed during her clinical activity using different devices (EHR system, WebApp, Mobile device). This information allows the clinician to:

* Discover unexpected accesses made to her devices;
* Re-evaluate clinical decisions taken;
* Consolidate on a unique device a complete picture of complex clinical cases.

#### 9.4.2.4.1 Clinician Personal History of Study views use-case

Dr. Luisa White usually performs her clinical activity using multiple devices. Mr. Brown is a patient who is home-monitored. Dr. White collects results of home visits using a tablet, and she monthly performs a detailed visit with Mr. Brown in her office. During home visits, Dr. White analyzes tele-monitoring data collected by some devices (scales, blood pressure devices, etc.) and adjusts drug therapies in accordance with those data. When Dr. White accesses Mr. Brown's data via these devices, each access is tracked as an ATNA audit event. Both document views and document creation are logged, tracking the user that performed the transaction (e.g., using an XUA identity assertion).

At the monthly visit, Dr. White wants to consolidate within her EHR system the whole history of data analyzed and collected using multiple devices. This process allows Dr. White to keep track of her clinical activities and re-evaluate clinical decisions made in the past.

To facilitate that, the EHR system can query for audit events related to transactions performed by Dr. White during a specific period.

{% include img.html img="UseCase1.png" caption="Figure 9.4.2.4.1-1: Clinician Personal History of Study views process flow" %}

### 9.4.2.5 Patient access to his audit records process flow

A patient wants to discover the list of people that accessed a specific study. Using those data, the patient discovers if privacy policies were correctly applied.

#### 9.4.2.5.1 Patient access to his audit records use case

During a hospitalization, Mr. Brown was asked to sign a consent to share documents produced during that clinical event with a research facility, so that researchers could analyze the efficiency of the applied treatment. Mr. Brown does not provide this consent because he is worried that his data could be used for marketing purposes. A nurse collects the patient's consent document, but forgets to record his decision in the HIS system.

Access to all the data collected during Mr. Brown's hospitalization by clinicians involved in his care are tracked as "Export" or "Disclosure" events for a "Treatment" purpose. An access to the data by the research facility would be tracked as "Export" or "Disclosure" events for a "Research" purpose. Mr. Brown's healthcare facility provides on-line access to health information. Mr. Brown can use a web app to access this data (shared using XDS or XCA infrastructure). The web app can also display audit information related to those documents/studies. Audit records are collected by many ATNA Audit Record Repositories, but local policies or system configurations allow the web app to identify the right Audit Record Repository system that stores relevant records. Using the document and study identifiers, the web app can query the appropriate ATNA Audit Record Repository.

The web app reports to Mr. Brown that his documents/studies had been disclosed or exported for both treatment and research purposes.

{% include img.html img="UseCase2.png" caption="Figure 9.4.2.5-1: Patient access to his audit records Process Flow" %}

### 9.4.3 Technical Approach to Query use cases

A wide variety of specific reports and analyses may be needed. It is assumed there will be a reporting and analysis system with extensive database and programmability features. The interoperability need is to search suitable subsets of the records held by the Audit Record Repository, and to combine and analyze those records to determine a final result.

Rather than support a highly complex query capability, ATNA defines simple search transactions that can be combined to fit real-world needs.

The Retrieve ATNA Audit Event [ITI-81] transaction supports searches based on:

* **Patient identifier:** this search parameter allows discovering all of the events that occurred related to a specific patient.
* **User identifier:** this search parameter allows discovering all of the actions performed by a specific user.
* **Object identifier:** this search parameter allows discovering each event that occurred related to a specific object (e.g., study, reports, image, etc.).
* **Time frame:** this search parameter allows discovering all of the events that occurred during a specific time frame.
* **Event type:** this search parameter allows discovering all of the occurrences of a specific event (e.g., Data Export, Data Import, Query, Authentication, etc.).
* **Application identifier:** this search parameter allows discovering all of the events recorded by a specific application or system.
* **Event Outcome Indicator:** this search parameter allows discovering all of the events characterized by a specific outcome (e.g., Success, Failure, etc.) of the related event.

For additional analysis beyond that which is fulfilled by the above parameters, the Audit Consumer can perform a search for records from the time frame expected, and then perform a more detailed analysis on those records, locally.

Further details about message semantics are defined in Section ITI TF-2: 3.81.

---

## 9.5 ATNA Security Considerations

Some basic concepts are described in Section 9.4.

ATNA defines transactions for the Audit Record Repository that enable sharing of sensitive information related to patients and systems.

In many implementations and projects, Audit Record Repositories have been considered a "black-box" able to store relevant information for security and monitoring purposes. Those systems have not historically been designed to provide external access to stored records. Security Officers and System Architects should consider this, and analyze the risks of disclosing data stored in the Audit Record Repository. The Retrieve ATNA Audit Event [ITI-81] and Retrieve Syslog Event [ITI-82] transactions define how to search two categories of audit records:

* messages related to IHE transactions or compliant with DICOM Audit Message Schema (DICOM PS3.15 Section A.5): [http://medical.nema.org/medical/dicom/current/output/chtml/part15/sect_A.5.html](http://medical.nema.org/medical/dicom/current/output/chtml/part15/sect_A.5.html).
* other syslog messages compliant with RFC5424.

Security analysis should consider the content of the other syslog messages. The content of those messages is not profiled by IHE or DICOM, and may include PHI or other sensitive information.

Accordingly, access control mechanisms on the ATNA actors and queries are strongly recommended. The Internet User Authorization (IUA) Profile should be considered for the authorization controls. The ATNA Audit Record Repository can be grouped with an IUA Resource Server to enforce policies and authorization decisions. The Audit Consumer can be grouped with an IUA Authorization Client to provide authorization information to the ATNA Audit Record Repository. Access controls should appropriately restrict access to audit records.

The Retrieve ATNA Audit Event [ITI-81] and Retrieve Syslog Event [ITI-82] transactions may involve the disclosure of sensitive information. Logging these retrieval transactions as a query event is appropriate (see ITI TF-2: 3.81.5.1 and 3.82.5.1). However, the ATNA Profile does not mandate the grouping of the Audit Record Repository with a Secure Node because that grouping introduces requirements that are not applicable in this case. In particular, it is reasonable that an audit record generated by the Audit Record Repository is directly stored within the Audit Record Repository database rather than being sent to another system using Syslog over TLS protocol. Also, mandating a grouping of the Audit Record Repository with a Secure Node could lead to audit record feedback loops. The Record Audit Event [ITI-20] transaction includes some audit requirements for the ATNA Audit Record Repository, such as reporting accesses to the Audit Record Repository; see ITI TF-2: 3.20.8 "Disclosures audit message".

Additional Security Considerations are described in ITI TF-2: Appendix Z.8.