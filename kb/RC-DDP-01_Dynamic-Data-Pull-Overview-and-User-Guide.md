

**Dynamic Data Pull (DDP) — Overview & User Guide**

| **Article ID** | [RC-DDP-01 — Dynamic Data Pull — Overview & User Guide](RC-DDP-01_Dynamic-Data-Pull-Overview-and-User-Guide.md) |
|---|---|
| **Domain** | Integration — Dynamic Data Pull |
| **Applies To** | All REDCap project types (requires administrator enablement) |
| **Requires** | Any supported version |
| **Verified Against** | REDCap v17.6.5 (Standard) / v17.3.31 and v16.0.61 (LTS) — DDP mapping and adjudication behaviour checked against source code; pages not re-captured |
| **Prerequisite** | [RC-DE-01 — Record Creation & the Record Home Page](RC-DE-01_Record-Creation-and-Record-Home-Page.md); [RC-NAV-REC-04 — Record Status Dashboard & Other Record Links](RC-NAV-REC-04_Record-Status-Dashboard-and-Links.md)|
| **Version** | 1.1 |
| **Last Updated** | 2026-11 |
| **Author** | [See KB-SOURCE-ATTESTATION.md](KB-SOURCE-ATTESTATION.md) |
| **Related Topics** | [RC-DDP-02 — Dynamic Data Pull — Admin Setup & Technical Specs](RC-DDP-02_Dynamic-Data-Pull-Admin-Setup-and-Technical-Specs.md); [RC-NAV-REC-04 — Record Status Dashboard & Other Record Links](RC-NAV-REC-04_Record-Status-Dashboard-and-Links.md); [RC-USER-02 — User Rights: Adding Users & Managing Roles](RC-USER-02_User-Rights-Adding-Users-and-Managing-Roles.md)|
| **Synonyms** | how do i use dynamic data pull ddp; import data from an emr or edw into redcap; adjudicate incoming data from an external system; map external source fields to redcap fields; approve external data before it saves; pull data automatically from institutional data repository; ddp field mapping and adjudication; ongoing connection to external data source |

---

## 1. Overview

The Dynamic Data Pull (DDP) is a special feature for importing data into REDCap from an **external source system** (such as an EMR, EDW, or other institutional data repository). Unlike a one-time import, the DDP maintains an ongoing connection to the external system and can fetch new data automatically at regular intervals.

A key characteristic of DDP is its **adjudication process**: data from the external system queues for review rather than being written straight into the project. By default every value must be reviewed and approved by an authorized REDCap user before it is saved. Depending on your institution's setup, the mapping page may offer Instant or Auto adjudication, which saves the preselected value without reviewing each one — ask your REDCap team before using it. Adjudication gives research teams control over what enters their dataset.

**The DDP can only be enabled by a REDCap Administrator.** Users who want to use DDP for a project must contact their REDCap support team to request it. Once enabled at the system level, an administrator can then activate it for a specific project and grant individual users the necessary privileges to perform field mapping and/or adjudication.

---

## 2. Key Concepts & Definitions

**External Source System**
The external database or clinical system from which REDCap will pull data. Examples include Epic, Cerner, a data warehouse, or any system exposing a compatible web service interface. The name displayed to users may be customized by the administrator.

**Record Identifier**
A value stored in each REDCap record (typically a field on the first instrument) that uniquely links a REDCap record to a record in the external source system — for example, a medical record number (MRN). The DDP requires this value to be present before it can fetch any data for a record.

**One-Time Data Fields**
Source system fields where data is captured only once, such as demographics (date of birth, sex, race). These are mapped to a single REDCap field and fetched once.

**Temporal Data Fields**
Source system fields where data may be recorded many times over time — such as lab results, vital signs, or other longitudinal measurements. When mapping these fields, the user must also designate an associated REDCap date/datetime field. REDCap combines that date with the project's **day offset** to define a time window when querying the external system.

**Day Offset**
A number of days used to define the time window around a REDCap date field for fetching temporal data. There is one project-wide default day offset, set in the settings on the mapping page — it is not set separately for each mapping. It can be adjusted in the adjudication popup when reviewing a record. The window is midnight-based: for a date-only field containing 2024-06-15 and an offset of 1, REDCap requests data from 2024-06-14 00:00 up to 2024-06-16 00:00.

**Preview Fields**
Up to 5 source system fields that can be designated to display contextual information about a record when the record identifier is entered. These are used to verify that the correct source system record has been matched (e.g., confirming a patient's last name and date of birth before pulling data). Preview fields are optional but recommended for data quality.

**Adjudication**
The process of reviewing incoming data from the external source system and selecting which values to import into the REDCap project. By default every value must be reviewed and approved by a user with the appropriate privilege. Depending on your institution's setup, the mapping page may offer Instant or Auto adjudication, which saves the preselected value without reviewing each one — ask your REDCap team before using it.

---

## 3. How the DDP Works

The DDP operates in two modes — real-time and scheduled:

1. **Real-time fetch:** As soon as a record identifier value is entered into a REDCap record, REDCap immediately queries the external source system for any available data for that identifier.

2. **Scheduled fetch (cron):** REDCap periodically re-checks the source system in the background at a configurable interval (set by the administrator, e.g., every 24 hours). This ensures that new data added to the source system after the initial fetch is detected automatically.

**Important constraints:**
- The DDP can only fetch data for records that **already exist** in the REDCap project. It does not create new records.
- For **temporal fields**, data will not be fetched until the associated REDCap date/datetime field has a value. Once that date is entered, REDCap begins fetching temporal data for that field and will continue checking at each scheduled interval.
- If a project or individual record has had no logged activity for a configurable period (e.g., 7 days by default), REDCap will pause automatic fetching for that project or record until activity resumes.
- **Changing the record identifier** discards the data already fetched for that record and fetches again for the new identifier.
- **Changing a mapped date field** on a data entry form automatically opens the adjudication popup so you can review data for the new time window. Fields that are mapped to the source system are marked with an icon on the form.

---

## 4. Enabling DDP for a Project

DDP is enabled in two steps — both requiring administrator action:

1. **System-level enablement:** An administrator enables the DDP globally via the Control Center. This must be done before any project can use it.

2. **Project-level enablement:** An administrator then enables DDP for a specific project via that project's Project Setup page (under "Optional Modules and Customizations").

Once enabled for a project, the administrator can grant individual users one or both of the following DDP-specific privileges on the User Rights page:

- **DDP Mapping/Setup:** The user can access the field mapping page to configure which external source fields map to which REDCap fields.
- **DDP Adjudication:** The user can view incoming data from the external system and approve or reject values for import.

After being granted access, users will see a new DDP step on the Project Setup page linking to the mapping/setup page.

> **Note:** Depending on system configuration, only administrators may be able to grant DDP user privileges. Contact your REDCap support team if you need access.

---

## 5. Field Mapping

Field mapping is performed on the **DDP mapping/setup page**, accessible via Project Setup once DDP is enabled. The mapping page allows a user to connect fields in the external source system to fields in the REDCap project. Fields must already be created in the REDCap project before they can be mapped.

**Steps to map a field:**

1. On the mapping page, select an available field from the external source system.
2. Choose the corresponding REDCap project field to receive the data.
3. If the source field is **temporal**, also select an associated REDCap **date or datetime field** (determines the center of the time window). The number of days searched before and after that date comes from the project-wide **default day offset** in the mapping page settings, not from the individual mapping.
4. Optionally, configure a **pre-selection rule** for temporal fields with multiple values. The options are **Lowest numerical value**, **Highest numerical value**, **Earliest**, **Latest** and **Nearest value (based on timestamp)**. The rule decides which value REDCap suggests during adjudication (see Section 6); it does not save anything by itself.
5. Save the mapping.

**Preview fields (optional):**
On the same mapping page, up to 5 source fields may be designated as preview fields. These are displayed when the record identifier is entered in REDCap and allow users to confirm they are pulling data for the correct source system record. Using preview fields is strongly recommended for data quality purposes — without them, it is possible to inadvertently import data for the wrong record.

---

## 6. Adjudication Process

After field mapping is complete, data from the external source system queues for adjudication. By default every value must be reviewed and approved before it is saved to the project.

> **Institution-specific:** Depending on your institution's setup, the mapping page may offer Instant or Auto adjudication, which saves the preselected value without reviewing each one. Ask your REDCap team before using it.

#### Accessing the Adjudication Screen

The adjudication screen can be accessed from these locations. The pending-items column and the red notification box are only shown to users with the **Adjudicate Data** privilege.

1. **Record Status Dashboard:** A new column appears showing a count of pending (unadjudicated) items for each record, or "No new items". Clicking the count opens the adjudication screen for that record.

2. **Data Entry Form and Record Home Page:** When viewing a record, a red notification box at the top of the page displays the count of pending items. Clicking the "View" button opens the adjudication screen.

#### Using the Adjudication Screen

The adjudication screen displays the unadjudicated data from the external system for the current record. For each REDCap field, REDCap suggests one value:

1. a source value that **matches what is already in REDCap**, if there is one; otherwise
2. the value picked by the mapping's **pre-selection rule**, if one is set; otherwise
3. the **first value** returned.

Always check the suggested value before saving — it is a convenience, not a decision.

> **Version caveat (REDCap 16 LTS vs 17):** In 16 LTS the suggested value is already selected (its radio button is pre-checked). In 17.x it is marked **"Suggested"** but not selected — tick it yourself, or use **Select suggested (this page)** to select every suggestion on the current page. If you move between versions, check whether anything is selected before you click Save.

Further points:

- Source values that **match the existing REDCap value** are hidden unless you tick **Show matching REDCap values**.
- You can **exclude** individual source values you do not want to import.
- The time window can be adjusted in the popup by changing the day offset.

The user selects the value to import for each field, then clicks **Save**. Items not adjudicated during a session remain in the queue and can be reviewed at any future time.

> **Important:** Approved values **overwrite** the existing value in the REDCap field as soon as they are saved. For checkbox fields, the whole set of checkbox options is rewritten, not just the boxes in the source value. Saves are recorded in the logging as ordinary record updates, marked as DDP.

---

## 7. Common Questions

**Q: Why isn't data being pulled for a record?**

**A:** Check that: (1) the record identifier field has a value, (2) the DDP has been enabled for the project by an administrator, and (3) for temporal fields specifically, the associated REDCap date/datetime field has a value.

**Q: Can data be imported without going through adjudication?**

**A:** By default every value must be reviewed and approved. Depending on your institution's setup, the mapping page may offer Instant or Auto adjudication, which saves the preselected value without reviewing each one — ask your REDCap team before using it.

**Q: What happens if a temporal field has multiple values returned from the source system?**

**A:** All returned values are displayed on the adjudication screen and REDCap suggests one: a value that matches what is already in REDCap, else the one picked by the mapping's pre-selection rule (e.g., **Latest**), else the first value. Always check the suggestion before saving. In 16 LTS the suggested value is pre-selected; in 17.x it is marked "Suggested" and you tick it or use **Select suggested (this page)**.

**Q: Will an approved value replace data already in the field?**

**A:** Yes. Saving an adjudicated value overwrites the existing value in that REDCap field (for checkboxes, all options are rewritten). The change is logged as a record update marked as DDP.

**Q: Can I re-adjudicate a value that was already imported?**

**A:** Once a value has been adjudicated and saved, it is stored in the REDCap project as a standard field value. To change it, the user would edit the field directly through normal data entry (subject to their user rights).

**Q: I don't see a DDP option on Project Setup. What's wrong?**

**A:** DDP must be enabled at the system level by a REDCap Administrator, and may need to be enabled for your specific project as well. It may also be configured to not be displayed to users on the Project Setup page. Contact your REDCap support team to request access.

---

## 8. Common Mistakes & Gotchas

**Entering a record identifier before DDP is mapped.** The DDP will attempt to fetch data as soon as an identifier is entered. If mapping has not been completed yet, the fetch may occur but return no usable data.

**Forgetting to enter the associated date for temporal fields.** Temporal field data will not be fetched — and will not appear for adjudication — until the associated REDCap date/datetime field has a value. This is the most common reason temporal data does not appear.

**Assuming data is imported automatically — or assuming it never is.** By default every value must be reviewed and approved, and pending data sits in the queue until reviewed. Depending on your institution's setup, the mapping page may offer Instant or Auto adjudication, which saves the preselected value without reviewing each one — ask your REDCap team before using it.

**Saving without checking the suggested value.** The suggestion is only REDCap's best guess (matching value, then the pre-selection rule, then the first value). Check each one before saving, because approved values overwrite what is already in the field.

**Not seeing the pending-items column or red box.** These only appear for users with the **Adjudicate Data** privilege. Ask the project's user rights manager if you need it.

**Not using preview fields.** If no preview fields are configured and the record identifier is entered incorrectly, it is possible to adjudicate and import data belonging to a different subject. Preview fields are the primary safeguard against this.

---

## 9. Related Articles

- [RC-DDP-02 — Dynamic Data Pull — Admin Setup & Technical Specs](RC-DDP-02_Dynamic-Data-Pull-Admin-Setup-and-Technical-Specs.md) (administrator configuration, web service setup)
- [RC-NAV-REC-04 — Record Status Dashboard & Other Record Links](RC-NAV-REC-04_Record-Status-Dashboard-and-Links.md) (where the adjudication count column appears)
- [RC-DE-01 — Record Creation & the Record Home Page](RC-DE-01_Record-Creation-and-Record-Home-Page.md) (record identifier context)
- [RC-USER-02 — User Rights: Adding Users & Managing Roles](RC-USER-02_User-Rights-Adding-Users-and-Managing-Roles.md) (DDP privilege assignment)
