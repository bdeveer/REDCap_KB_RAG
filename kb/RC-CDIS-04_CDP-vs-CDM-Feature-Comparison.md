

**CDP vs CDM: Feature Comparison**

| **Article ID** | [RC-CDIS-04 — CDP vs CDM: Feature Comparison](RC-CDIS-04_CDP-vs-CDM-Feature-Comparison.md) |
|---|---|
| **Domain** | Clinical Data Interoperability Services |
| **Applies To** | Administrators deciding between CDP and CDM for their institution |
| **Requires** | Any supported version with CDIS enabled |
| **Verified Against** | REDCap v17.6.5 (Standard) / v17.3.31 and v16.0.61 (LTS) — CDP and CDM comparison behaviour checked against source code; pages not re-captured |
| **Prerequisite** | [RC-CDIS-01 — Clinical Data Interoperability Services: Overview & Control Center Setup](RC-CDIS-01_Clinical-Data-Interoperability-Services-Overview-and-Setup.md)|
| **Version** | 1.2 |
| **Last Updated** | 2026-12 |
| **Author** | [See KB-SOURCE-ATTESTATION.md](KB-SOURCE-ATTESTATION.md) |
| **Related Topics** | [RC-CDIS-02 — Clinical Data Pull (CDP): Setup and Usage](RC-CDIS-02_Clinical-Data-Pull-Setup-and-Usage.md); [RC-CDIS-03 — Clinical Data Mart (CDM): Setup and Usage](RC-CDIS-03_Clinical-Data-Mart-Setup-and-Usage.md); [RC-CDIS-01 — Clinical Data Interoperability Services: Overview & Control Center Setup](RC-CDIS-01_Clinical-Data-Interoperability-Services-Overview-and-Setup.md)|
| **Synonyms** | should i use cdp or cdm for my project; compare clinical data pull and clinical data mart; which cdis module is right for my study; cdp vs cdm differences; bulk import versus patient-by-patient ehr import; choose between data pull and data mart; feature comparison clinical data modules; when to use clinical data pull or data mart |

---

## 1. Overview

Clinical Data Pull (CDP) and Clinical Data Mart (CDM) are two distinct modules built on the same CDIS infrastructure. They serve different use cases: CDP is best for real-time, prospective, patient-by-patient data collection with quality review; CDM is best for bulk imports of many patients at once without adjudication. Understanding the differences helps you choose the right tool for each project.

---

> **Note — a third option exists from 17.3.0.** This article compares the two *institution-side* integrations, both of which reach only patients seen within your own health system. **REDCap SHARE** is participant-mediated and can retrieve data from supported healthcare organizations anywhere, including providers your institution has no relationship with. It requires a REDCap+ subscription and separate institutional onboarding. If neither CDP nor CDM fits because your participants are treated elsewhere, see [RC-CDIS-05 — REDCap SHARE: Overview & Onboarding](RC-CDIS-05_REDCap-SHARE-Overview-and-Onboarding.md).

## 2. When to Use Each

| Use Case | CDP | CDM |
|---|---|---|
| Real-time, prospective data collection | ✅ Best fit | ❌ |
| Prospective clinical studies/trials | ✅ | ✅ |
| Longitudinal and/or multi-arm studies | ✅ Best fit | ❌ |
| Registries | ❌ | ✅ Best fit |
| Retrospective studies | ❌ | ✅ Best fit |
| Searching specific lab values or diagnoses across a patient cohort | ❌ | ✅ Best fit |
| Bulk import for many patients at once | ❌ | ✅ Best fit |

---

## 3. Side-by-Side Comparison

### Data Mapping to EHR Fields

| Dimension | Clinical Data Pull (CDP) | Clinical Data Mart (CDM) |
|---|---|---|
| **Mapping required?** | Yes — a user with the CDP "Setup / Mapping" right must map EHR fields to REDCap fields before any data can be pulled | No mapping — the instruments are pre-defined; the user's configuration selects the MRNs, a date range and the EHR fields to pull |
| **Project structure** | User-defined; project must already have instruments and fields created before mapping (checkbox, file upload, descriptive, SQL and form status fields cannot be mapped) | Fixed classic-project template: a Project Settings form, Demography, and 22 repeating clinical-data instruments (vital signs, labs, medications, allergies, encounters, immunizations and more); MRN is the secondary unique field |
| **Mapping complexity** | Flexible — supports one-to-many, many-to-one, and many-to-many mappings | Not applicable |
| **Temporal data handling** | Temporal fields (labs, vitals) require an associated date or datetime-validated field; data is queried within a day offset window (one project-wide setting for all temporal mappings: default 7 days, maximum 365, before/after/±) | The configuration's date range applies to date-filtered categories (by default vitals, labs, encounters, immunizations, core characteristics); start/end dates entered per record on the Project Settings form override it |
| **List data (allergies, medications, problem list)** | Merged per category into a Notes/Paragraph field | Each value is stored as a separate repeating instance |
| **Mapping adjustable after setup?** | Yes — at any time; changing mappings resets fetch status, so data is fetched again | Only as a new configuration revision, if an admin has turned on "Users can request changes to their Data Mart configuration"; each revision needs admin approval |

---

### Activation Process

| Dimension | Clinical Data Pull (CDP) | Clinical Data Mart (CDM) |
|---|---|---|
| **Who enables it?** | Only an administrator can enable CDP per project on the Project Setup page | Administrator grants the account privilege "Can create project and pull medical records using Clinical Data Mart?" (Browse Users); the user then creates the project from Create New Project. That option appears only when both Data Mart and CDP are enabled at the system level |
| **User account privilege required?** | No — CDP is a project-level setting | Yes — Data Mart is a user account privilege, not a project-level right; it is checked on every fetch |
| **Approval process** | Institutions may require IRB check and EHR access verification before enabling | Every configuration a non-admin submits, including the first, must be approved by an admin in the To-Do List before any data is fetched; records are created at approval. Admin-created configurations are approved automatically |
| **EHR Launch required first?** | No — launching REDCap from the EHR is the usual way to authorize, but Standalone Launch also works if your institution's EHR app registration supports it | No — creating the project needs no EHR authorization; at fetch time, users without one get a "Log in to [your EHR]" prompt or can launch from the EHR |

---

### User Privileges

| Dimension | Clinical Data Pull (CDP) | Clinical Data Mart (CDM) |
|---|---|---|
| **Who can map fields?** | Users with the CDP "Setup / Mapping" right in the project (by default only administrators can grant CDP rights) | Not applicable |
| **Who can pull data?** | Users with the CDP "Adjudicate Data" right who have EHR access and an EHR authorization | Users with the Data Mart account privilege who have EHR access and an EHR authorization |
| **Who can request configuration changes?** | Users with the "Setup / Mapping" right can update the mapping at any time | Users with the Data Mart account privilege, once an admin turns on "Users can request changes to their Data Mart configuration" (project Design rights are not what controls this); each revision needs admin approval |
| **User Access Web Service available?** | Yes — optionally configurable by administrators to add an extra layer of access control | No — access is controlled only through the user account privilege |

---

### Data Pull Behavior

| Dimension | Clinical Data Pull (CDP) | Clinical Data Mart (CDM) |
|---|---|---|
| **Scale** | One patient at a time | Many patients at once (bulk) |
| **Adjudication required?** | By default (Manual adjudication method), yes — pulled data is held in a cache and reviewed/approved by a user. The mapping page also offers Instant and Automatic methods, which save values using a preselect strategy set on every temporal field (allowed by default; your administrator can turn this off) | No adjudication step; data is imported directly |
| **When is data fetched?** | When a user adds a patient or enters an MRN; temporal fields are fetched only after the associated date field has a value | When a user clicks "Fetch clinical data"; optionally also daily ("Auto-fetch all clinical data once a day", admin setting, with an optional expiration date). Each fetch covers every record holding an MRN, using the latest approved configuration |
| **Automatic monitoring?** | Yes — in the background, each record is re-checked (default every 24 hours) while it has had activity within the inactivity window (default 7 days); the project must be in Development or Production | Optional — the daily auto-fetch above |
| **Can data be pulled multiple times?** | Yes, by default (CDP continues monitoring automatically) | No by default — one fetch per user, MRN and configuration; an admin can turn on "Users can fetch EHR data multiple times (after the initial fetch)". A newly approved revision also resets the limit. Re-fetches do not duplicate identical instances |

---

## 4. Key Structural Differences at a Glance

- **CDP is flexible, user-configured, and patient-by-patient.** It requires more setup (mapping) but gives project teams precise control over what is pulled and when.
- **CDM is structured, pre-defined, and bulk-oriented.** It requires less project setup but offers less granular control. The project structure cannot be customized.
- **CDP adjudicates values before saving** (manual review by default; Instant and Automatic methods can save pre-selected values); CDM imports data directly without an adjudication step.
- **Every CDM configuration a non-admin submits needs admin approval** before data is fetched, including the first one.
- **CDM access is a user account privilege** (set in the Control Center), not a project right; CDP access is project-level.

---

## 5. Common Questions

**Q: If I enable both CDP and CDM at the system level, do I have to use both in every project?**
No. Each project decides which module(s) to use based on its needs. A single institution can have some projects using CDP, some using CDM, and some using both. At the system level, though, the modules are not fully independent: the option to create a Data Mart project appears only when CDP is also enabled for the system, even if that project never uses CDP.

**Q: Can I convert a CDP project to a CDM project or vice versa?**
No. CDP and CDM projects have fundamentally different structures. A CDP project has user-defined instruments and flexible mappings; a CDM project has pre-defined instruments. You cannot convert one to the other. You would need to create a new project with the appropriate module.

**Q: For prospective studies, is CDP always better than CDM?**
CDP is typically better for prospective, real-time studies because it allows flexible field mapping and adjudication. However, CDM can also be used for prospective studies if the pre-defined project structure fits your needs. Evaluate both options based on your specific data needs.

**Q: Why does CDP require adjudication but CDM doesn't?**
Adjudication in CDP provides a quality control step — with the default Manual method, every data value is reviewed before being saved. (The Instant and Automatic methods trade that review for speed by saving pre-selected values.) CDM imports data directly because it typically pulls historical data in bulk, and the assumption is that this data has already been validated in the EHR. For real-time prospective work, adjudication is valuable; for historical bulk pulls, it is usually less critical.

**Q: If "Users can fetch EHR data multiple times" is on for a CDM project, can I pull different patients each time?**
Not by itself. Each fetch covers every record in the project that holds an MRN, using the latest approved configuration. To add patients, an admin must also turn on "Users can request changes to their Data Mart configuration", and you submit a revision that an admin approves; the new records are created at approval. Removing an MRN from the configuration does not stop pulls for that record; deleting the record does.

**Q: Does CDP or CDM pull all available EHR data, or only what I map/request?**
CDP pulls only the fields you explicitly map. CDM pulls the EHR fields you selected in the Data Mart configuration, into the pre-defined instruments, for the configured date range (or per-record dates set on the Project Settings form). To change the field selection later, submit a configuration revision for admin approval.

---

## 6. Common Mistakes & Gotchas

**Choosing CDP for a retrospective registry study.** CDP is designed for real-time, prospective, patient-by-patient pulls. If you have a large retrospective cohort and just need to import all available EHR data at once, CDM is the better choice. Using CDP for retrospective work is cumbersome because it requires manual patient-by-patient data entry and adjudication.

**Assuming CDM's pre-defined project structure is customizable.** CDM's fixed instrument structure (Project Settings, Demography and the repeating clinical-data instruments) cannot be changed without risking data pull failures. Selecting fewer EHR fields in the configuration is fine; altering the instruments is not. If your study needs a different project structure, use CDP instead, where you can map any fields you want.

**Expecting CDM data right after creating the project.** A non-admin's configuration, including the first, waits in the To-Do List until an administrator approves it; no records exist and nothing can be fetched until then. A pending revision also blocks fetching. Tell users to expect this delay.

**Forgetting that CDM data is not adjudicated, then discovering data quality issues.** CDM imports data directly without a human review step. If your EHR data contains duplicate entries, unit errors, or other quality issues, they will be imported as-is into REDCap. Plan for a post-import review or data cleaning step if data quality is a concern.

**Enabling both CDP and CDM privileges without clear documentation.** If your institution supports both modules, ensure that users understand which projects should use which module. Document your criteria (e.g., "CDP for prospective studies under 50 patients; CDM for registries over 100 patients"). Without clear guidelines, users may choose the wrong tool.

**Not planning for repeated data in CDM.** In CDM, each individual value from the EHR becomes a separate repeating instance. A patient with 100 lab results will generate 100 repeating instances of the Labs instrument. Plan your data analysis and export strategy accordingly, and be aware of the size of the dataset you are pulling.

---

## 7. Related Articles

- [RC-CDIS-01 — Clinical Data Interoperability Services: Overview & Control Center Setup](RC-CDIS-01_Clinical-Data-Interoperability-Services-Overview-and-Setup.md)
- [RC-CDIS-02 — Clinical Data Pull (CDP): Setup and Usage](RC-CDIS-02_Clinical-Data-Pull-Setup-and-Usage.md)
- [RC-CDIS-03 — Clinical Data Mart (CDM): Setup and Usage](RC-CDIS-03_Clinical-Data-Mart-Setup-and-Usage.md)
