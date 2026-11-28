

**Clinical Data Mart (CDM): Setup and Usage**

| **Article ID** | [RC-CDIS-03 — Clinical Data Mart (CDM): Setup and Usage](RC-CDIS-03_Clinical-Data-Mart-Setup-and-Usage.md) |
|---|---|
| **Domain** | Clinical Data Interoperability Services |
| **Applies To** | Institutions using bulk clinical data import for registries and retrospective studies |
| **Requires** | Any supported version |
| **Verified Against** | REDCap v17.6.5 (Standard) / v17.3.31 and v16.0.61 (LTS) — Clinical Data Mart behaviour checked against source code; pages not re-captured |
| **Prerequisite** | [RC-CDIS-01 — Clinical Data Interoperability Services: Overview & Control Center Setup](RC-CDIS-01_Clinical-Data-Interoperability-Services-Overview-and-Setup.md)|
| **Version** | 1.2 |
| **Last Updated** | 2026-11 |
| **Author** | [See KB-SOURCE-ATTESTATION.md](KB-SOURCE-ATTESTATION.md) |
| **Related Topics** | [RC-CDIS-01 — Clinical Data Interoperability Services: Overview & Control Center Setup](RC-CDIS-01_Clinical-Data-Interoperability-Services-Overview-and-Setup.md); [RC-CDIS-02 — Clinical Data Pull (CDP): Setup and Usage](RC-CDIS-02_Clinical-Data-Pull-Setup-and-Usage.md); [RC-CDIS-04 — CDP vs CDM: Feature Comparison](RC-CDIS-04_CDP-vs-CDM-Feature-Comparison.md)|
| **Synonyms** | how do i bulk import ehr data for many patients; set up clinical data mart cdm; import clinical data without adjudication; pull a cohort of patients from the ehr at once; data mart for registries and retrospective studies; batch clinical data retrieval in redcap; cdm bulk data import; difference between data mart and clinical data pull |

---

> **Prerequisite:** CDIS must be configured at the system level before CDM can be used. See [RC-CDIS-01 — Clinical Data Interoperability Services: Overview & Control Center Setup](RC-CDIS-01_Clinical-Data-Interoperability-Services-Overview-and-Setup.md).

---

## 1. Overview

Clinical Data Mart (CDM) is a REDCap module that imports clinical data in bulk from an EHR for multiple patients at once. Unlike CDP, which pulls one patient at a time with adjudication, CDM uses a pre-defined project structure and imports data directly without a per-value review step (the pull configuration itself is approved by an administrator). CDM is ideal for registries, retrospective studies, and bulk data retrieval across large patient cohorts.

---

## 2. What Is the Clinical Data Mart (CDM)?

The **Clinical Data Mart** (also called **Data Mart** or **CDM**) is a REDCap module that imports clinical data **in bulk** from an EHR for many patients at once. Unlike CDP, which pulls one patient at a time with an adjudication step, Data Mart is designed for larger-scale, batch data retrieval.

Data Mart is best suited for:
- Registries
- Prospective or retrospective clinical studies and trials
- Searching for specific lab values or diagnosis codes for a cohort of patients over a defined time period

---

## 3. Administrator Prerequisites

### 1. CDIS Must Be Enabled

The CDIS infrastructure must be configured and enabled in the Control Center before Data Mart can function. Both **Clinical Data Mart** and **Clinical Data Pull** must be enabled at the system level: the Data Mart option on the Create New Project page does not appear if CDP is switched off system-wide, even when Data Mart itself is on. See [RC-CDIS-01 — Clinical Data Interoperability Services: Overview & Control Center Setup](RC-CDIS-01_Clinical-Data-Interoperability-Services-Overview-and-Setup.md).

### 2. Grant User-Level Data Mart Privileges

Unlike CDP (which is enabled per project), Data Mart access is a **user account privilege**, not a project-level right. An administrator must grant this privilege to individual user accounts via the **Browse Users** page in the Control Center, using the account setting **"Can create project and pull medical records using Clinical Data Mart?"** (shown only when Data Mart is enabled for the system).

Once granted, the user will see an option to create a **Clinical Data Mart project** on the Create New Project page. The privilege is also checked every time data is fetched, so a project user without it cannot pull data even if they have full project rights.

> **Note:** There is no optional User Access Web Service for Data Mart (unlike CDP). Access is controlled solely through the user account privilege granted in the Control Center.

---

## 4. Creating a Data Mart Project

A user with Data Mart privileges can create a new Data Mart project from the **Create New Project** page.

During project creation, the user defines the initial **data pull configuration**, including:
- Specific MRNs (patient identifiers) to include
- Date range for the data pull
- Data fields from the EHR to import

> **Important:** When a non-administrator creates the project, this first configuration must be **approved by an administrator** (as a "Clinical Data Mart revision" in the To-Do List) before any data can be fetched. The records for the listed MRNs are created when the configuration is approved. Configurations created by an administrator are approved automatically.

Creating the project does not require an EHR login, although REDCap's help text says it does; the EHR authorization is only needed when data is fetched (see EHR Access Requirement below). Users who cannot create projects themselves may be able to submit a Data Mart project request to an administrator instead.

---

## 5. Pre-Defined Project Structure

Unlike CDP, **no field mapping is required** for a Data Mart project. The entire project structure — instruments and fields — is pre-defined when the project is created as a classic (non-longitudinal) project from a 24-instrument template:

- **Project Settings** — non-repeating; holds the MRN (set as the project's secondary unique field) and the per-record date fields
- **Demography** — non-repeating patient demographics
- **22 repeating clinical instruments**: observations (vital signs, labs, social history, core characteristics); problem list, diagnosis and five condition categories; medications, allergies, immunizations, adverse events, procedures and devices; encounters, appointments, scheduled surgeries and coverage; and clinical notes

Each individual data value on the repeating instruments is stored as a separate repeating instance of the form. This means a patient with 10 lab results will have 10 repeating instances of the Labs instrument. Only the instruments for the data categories selected in the configuration receive data.

> Additional instruments or events may be added to a Data Mart project, but modifying or deleting any of the pre-defined fields or instruments may break the data pull.

---

## 6. Pulling Data

Once the project is created, data is pulled via the **Clinical Data Mart page**, accessible from the left-hand project menu.

### Fetch Clinical Data

Users click the **"Fetch clinical data"** button to trigger a data pull, which runs in the background. A fetch covers **every record in the project that has an MRN value**, using the latest approved configuration. By default:
- A user can only pull data **one time** per approved configuration. Approval of a new configuration revision resets this limit.
- The data pull configuration **cannot be modified** after initial setup.

Fetching is not possible while a configuration revision is pending approval. Fetching works in production, but not once the project is in Analysis/Cleanup or marked Completed (scheduled daily fetches skip those projects too).

These defaults can be changed by a REDCap administrator in the project's **Project Setup** page (see Project-Level Settings below).

### Requesting Configuration Changes

If the project-level setting permits it, project users who hold the Data Mart account privilege can request changes to the data pull configuration (e.g., adding new MRNs, adding new fields, or modifying the date range). REDCap's own help text says Project Setup/Design rights are needed, but in practice the account privilege plus the project setting is what counts. Each request becomes a new **Clinical Data Mart revision** that must be approved by an administrator via the **To-Do List** in the Control Center.

---

## 7. Project-Level Settings (Administrator-Controlled)

On the **Project Setup page** for a Data Mart project, the panel **"Clinical Data Mart settings for this project (Administrators only)"** lets a REDCap administrator adjust:

| Setting | Default | Description |
|---|---|---|
| **Users can fetch EHR data multiple times (after the initial fetch)** | Off (one pull only) | When enabled, users can fetch data as many times as they wish |
| **Users can request changes to their Data Mart configuration** | Off | When enabled, users can request changes to the MRN list, date range, or field selection; each change is a new revision approved in the To-Do List |
| **Auto-fetch all clinical data once a day (based on Data Mart configuration)** | Off | When enabled, REDCap fetches new EHR data once per day for every record with an MRN, using the latest approved configuration. An optional end date can be set: on that date auto-fetch turns itself off and the project contact is emailed |

---

## 8. EHR Access Requirement

Users must have access to the EHR, and REDCap needs a valid EHR (OAuth2) authorization for the user when data is fetched. The usual way to get one is to launch REDCap from inside the EHR interface. A user without a current authorization who clicks **"Fetch clinical data"** may instead be shown a **"Log in to [EHR name]"** prompt that obtains it from the REDCap side, if your institution's EHR app registration supports this (ask your administrator).

---

## 9. Recommended Administrative Process

Before approving a Data Mart project or enabling configuration changes, administrators may want to verify:
- IRB approval status
- The requesting users' EHR access authorization

This review step is optional but recommended, particularly at institutions with policies around research data access.

---

## 10. Clinical Notes in Data Mart

CDM accepts clinical notes in **any format** (not just HTML), making it more flexible than CDP for institutions that receive notes in varied formats. Clinical notes are imported via the FHIR `DocumentReference` resource into the Clinical Notes instrument: HTML notes are stored as rich text, and other formats are saved as a ZIP file in a file upload field.

---

## 11. Common Questions

**Q: Can I customize the pre-defined project structure (instruments and fields) in CDM?**
You can add new instruments and fields to a Data Mart project, but you cannot modify or delete the 24 pre-defined instruments (Project Settings, Demography and the 22 repeating clinical instruments) without risking broken data pulls. If you need a highly customized structure, use CDP instead.

**Q: What is the difference between allowing multiple data pulls and allowing configuration changes?**
"Users can fetch EHR data multiple times (after the initial fetch)" lets users fetch data as many times as they want. "Users can request changes to their Data Mart configuration" lets users request modifications to the MRN list, date range, or field selection; each request is a new revision approved in the To-Do List. Both settings are off by default and are set by an administrator in Project Setup.

**Q: Can I pull data retroactively for patients who were added to the project long ago?**
Yes. The data pull is based on the MRNs and date range in the approved configuration (from project creation or a change request). You can include any MRNs and any date range, regardless of when the project was created. Individual records can also carry their own date range in the Project Settings instrument (see the date range gotcha below).

**Q: Do I need to approve configuration change requests for Data Mart projects?**
Yes, every configuration a non-administrator submits needs administrator approval in the To-Do List, including the very first one made at project creation; no data can be fetched until it is approved. Later change requests are only possible if "Users can request changes to their Data Mart configuration" is enabled. Configurations created by an administrator are approved automatically.

**Q: What does "Auto-fetch all clinical data once a day" do in CDM?**
If this setting is enabled, REDCap automatically fetches new EHR data once per day without anyone clicking "Fetch clinical data." This is useful for ongoing registries where you want fresh data regularly. It uses the latest approved configuration and fetches for every record that has an MRN.

**Q: Can I delete a patient record from a Data Mart project after data has been pulled?**
Yes, you can delete records from a Data Mart project like any other REDCap project. Note that removing a patient's MRN from the pull configuration does **not** stop future pulls for that patient: fetches cover every record that holds an MRN value. To stop pulling data for a patient and remove their data, delete the record.

---

## 12. Common Mistakes & Gotchas

**Modifying or deleting pre-defined instruments or fields.** The 24 template instruments (Project Settings, Demography and the repeating clinical instruments) are created with a specific structure to match FHIR data. If you delete or significantly alter these instruments, future data pulls may fail or insert data into the wrong fields. Leave the pre-defined structure intact.

**Setting too narrow a date range at project creation.** The date range is used to query the EHR for all relevant clinical data. If you set a range that is too narrow (e.g., only 1 month when you need 2 years), you will miss historical data. You cannot change the configuration's date range after project creation unless an administrator enables "Users can request changes to their Data Mart configuration" and approves the change. Two things to know: the configuration range only applies to date-filtered categories (by default vital signs, labs, encounters, immunizations and core characteristics), and the **Start date / End date** and **Fetch start date / Fetch end date** fields on a record's Project Settings instrument override it for that record.

**Expecting to fetch right after creating the project.** Nothing can be fetched until an administrator approves the first configuration in the To-Do List, and fetching is blocked again while any later revision is pending. Tell users to expect this wait.

**Approving configuration change requests without reviewing IRB or access status.** The To-Do List shows change requests, but it does not automatically check IRB approval or EHR access authorization. It is your responsibility to verify these details before approving. A recommended practice is to review the requesting user's credentials and project IRB status before accepting changes.

**Assuming repeating instances will be deduplicated.** Each individual EHR value (each lab result, each vital sign, each medication) becomes a separate repeating instance in CDM. If the same lab test is performed twice on the same date, you will get two repeating instances (re-fetching the identical value does not add another). This can create a large number of instances for patients with many test results. Plan your data analysis accordingly.

---

## 13. Related Articles

- [RC-CDIS-01 — Clinical Data Interoperability Services: Overview & Control Center Setup](RC-CDIS-01_Clinical-Data-Interoperability-Services-Overview-and-Setup.md)
- [RC-CDIS-02 — Clinical Data Pull (CDP): Setup and Usage](RC-CDIS-02_Clinical-Data-Pull-Setup-and-Usage.md)
- [RC-CDIS-04 — CDP vs CDM: Feature Comparison](RC-CDIS-04_CDP-vs-CDM-Feature-Comparison.md)
- [RC-CC-07 — Control Center: Users & Access Management](RC-CC-07_Control-Center-User-Management.md) (for granting Data Mart privileges)
- [RC-CC-09 — Control Center: To-Do List](RC-CC-09_To-Do-List.md) (for approving configuration change requests)
- [RC-LONG-02 — Repeated Instruments & Events Setup](RC-LONG-02_Repeated-Instruments-and-Events-Setup.md)
