

**Clinical Data Pull (CDP): Setup and Usage**

| **Article ID** | [RC-CDIS-02 — Clinical Data Pull (CDP): Setup and Usage](RC-CDIS-02_Clinical-Data-Pull-Setup-and-Usage.md) |
|---|---|
| **Domain** | Clinical Data Interoperability Services |
| **Applies To** | Institutions using real-time, prospective clinical data collection from an EHR |
| **Requires** | Any supported version |
| **Verified Against** | REDCap v17.6.5 (Standard) / v17.3.31 and v16.0.61 (LTS) — Clinical Data Pull behaviour checked against source code; pages not re-captured |
| **Prerequisite** | [RC-CDIS-01 — Clinical Data Interoperability Services: Overview & Control Center Setup](RC-CDIS-01_Clinical-Data-Interoperability-Services-Overview-and-Setup.md)|
| **Version** | 1.4 |
| **Last Updated** | 2026-12 |
| **Author** | [See KB-SOURCE-ATTESTATION.md](KB-SOURCE-ATTESTATION.md) |
| **Related Topics** | [RC-CDIS-01 — Clinical Data Interoperability Services: Overview & Control Center Setup](RC-CDIS-01_Clinical-Data-Interoperability-Services-Overview-and-Setup.md); [RC-CDIS-03 — Clinical Data Mart (CDM): Setup and Usage](RC-CDIS-03_Clinical-Data-Mart-Setup-and-Usage.md); [RC-CDIS-04 — CDP vs CDM: Feature Comparison](RC-CDIS-04_CDP-vs-CDM-Feature-Comparison.md)|
| **Synonyms** | how do i pull ehr data one patient at a time; set up clinical data pull cdp; adjudicate imported clinical data before saving; review and approve ehr data in redcap; real-time prospective clinical data collection; map ehr fields to redcap fields cdp; patient-by-patient clinical data import; cdp adjudication workflow; cdp most recent lab value; cdp day offset project-wide; cdp result date not saved; cdp country of birth |

---

> **Prerequisite:** CDIS must be configured at the system level before CDP can be used. See [RC-CDIS-01 — Clinical Data Interoperability Services: Overview & Control Center Setup](RC-CDIS-01_Clinical-Data-Interoperability-Services-Overview-and-Setup.md).

---

## 1. Overview

Clinical Data Pull (CDP) is a REDCap module that imports clinical data from an EHR system one patient at a time. Imported data is held in a temporary cache until it is **adjudicated** into the project: reviewed by users under the default **Manual** method, or saved in bulk or automatically under the **Instant** or **Automatic** method (section 6.1). CDP is ideal for real-time, prospective clinical studies and longitudinal research where data quality review is important.

---

## 2. What Is Clinical Data Pull (CDP)?

**Clinical Data Pull (CDP)** is a REDCap module that imports clinical data from an EHR into a REDCap project — one patient at a time. It uses an **adjudication workflow**: incoming EHR data is held in a temporary cache until it is accepted and saved into the project, by a reviewing user (**Manual**, the default) or in bulk using preselect strategies (**Instant** / **Automatic**).

CDP is best suited for:
- Real-time data collection
- Prospective clinical studies and trials
- Longitudinal and/or multi-arm studies

---

## 3. Enabling CDP for a Project

Only a REDCap administrator can enable CDP for a project. This is done via the **Project Setup** page for the individual project. Once enabled, users with the CDP **Setup / Mapping** user privilege can access the CDP Mapping page, and users with the **Adjudicate Data** privilege can review and save EHR data. By default only administrators can grant these privileges (unless **"Allow normal users to grant CDP user privileges"** is turned on in the CDIS Control Center settings).

To contact your REDCap administrator about enabling CDP for a project, follow your institution's process, which may include checks for IRB approval and EHR access authorization.

---

## 4. Field Mapping

Before data can be pulled, a user with CDP mapping privileges must map EHR data fields to REDCap fields. This is done on the **CDP Mapping page**, accessible from the Project Setup page.

### Field Types

CDP supports two types of mapped fields:

**One-time (non-temporal) fields** — Data that exists once per patient (e.g., demographics). This data is fetched immediately when a patient is added to the project via the EHR Launch.

**Temporal fields** — Data that repeats over time (e.g., lab results, vitals). These fields require an associated REDCap date or date/time field (a Text Box with date or datetime validation). Data is only retrieved once the associated date field has a value. The date field and the project's **day offset** together define the time window for the query. The offset defaults to 7 days, can be at most **365 days**, and looks before the date (**-**), after it (**+**) or both ways (**±**).

> **Important:** The day offset and its direction are **one project-wide setting** on the mapping page, not a setting per mapping. Every temporal mapping uses the same offset; only the anchor date field differs. A user can change the offset for one review session in the adjudication window, but that doesn't change the saved setting.

Example: If the associated date field contains `2024-03-15` and the day offset is `1`, REDCap queries the EHR for values from `2024-03-14` through `2024-03-16`. Values outside this range are ignored.

### Mapping Flexibility

- CDP supports one-to-many, many-to-one, and many-to-many field mappings between EHR fields and REDCap fields.
- Temporal fields can be mapped to fields in a classic project, to events in a longitudinal project, or to repeating instruments/events.
- Mappings for Allergies, Medications, and Problem List are merged per category and stored in a Notes/Paragraph field.
- Mappings can be adjusted at any time in a CDP project. Changing the mappings resets each record's fetch status, so data for all records is fetched again.
- Only one REDCap field can be mapped to the patient identifier (MRN).
- Checkbox, File Upload, Descriptive Text, SQL and instrument status (Complete?) fields cannot be mapped.
- **Blood pressure** comes as separate source fields: **Systolic blood pressure** (LOINC 8480-6) and **Diastolic blood pressure** (8462-4), plus position-specific variants. Map each to its own REDCap field; a single "120/80" field can't receive both.

### Designing temporal pulls: baseline and most-recent values

Studies often want a baseline value (around a first visit) and a "most recent" value for the same lab or vital sign. CDP can only partly do this:

- **The anchor date must have a value.** Use a plain date field that someone fills in or imports. Don't use **@TODAY** or **@NOW** as the anchor: those fill in only when someone opens the form while the field is empty, then keep that date. Records nobody reopens never get an anchor, so nothing is pulled for them.
- **"Latest" means latest within the window**, never latest overall. With a 365-day maximum offset, a result older than a year before the anchor isn't found. A cohort whose visits span several years can't get every patient's most recent value from one window.
- **Overlapping windows return the same result.** If the baseline and most-recent windows overlap, both fields can pick the same result, and you can't tell "no newer test" from "same value". Because the offset is project-wide, widening it for the most-recent pull also widens the baseline window. Use **Nearest value (based on timestamp)** as the baseline field's preselect strategy, so it picks the result closest to the first visit.
- **CDP doesn't save a result's date.** The adjudication screen shows each value's date and time, but only the value is saved to the mapped field; no source field carries the timestamp. If the date matters, add a date field next to the value and fill it in by hand during adjudication.

When a study needs each patient's most recent value **with its date**, regardless of how long ago it was, a one-time data extract from the EHR, imported into REDCap, is usually the better route.

> **Institution-specific:** Who handles one-time EHR data extracts, and how to request one, varies by institution. Ask your REDCap administrator.

### Preview Fields

On the mapping page, up to 5 source fields can be designated as **preview fields**. These are displayed when a record identifier (e.g., MRN) is entered, allowing the user to confirm they have the correct patient before importing data. Preview fields are optional but recommended for data quality.

### Clinical Notes (DocumentReference)

CDP can import clinical notes from the EHR using the FHIR `DocumentReference` resource. Notes are only stored if they are in HTML format; the HTML is cleaned of unsafe content and long notes are cut off at 65,535 characters. For clinical notes in other formats, use the Clinical Data Mart (CDM) instead.

When mapping a field for clinical notes:
- Use a **Notes Box** field type to accommodate large text
- Apply the **@RICHTEXT** action tag to preserve HTML formatting
- Set field alignment to **Left / Horizontal (LH)** for consistent presentation

### Demography Field Coding

For the fields **race**, **sex**, and **ethnicity**, CDP requires that answer choices be coded using specific standardized values aligned with FHIR terminology. The required code lists are shown in the CDP **"Tell me more"** dialog on the Project Setup page; your REDCap administrator can also provide them.

CDP does not translate codes. It compares the code the EHR sends (for example `2135-2` for Hispanic or Latino, `2186-5` for Not Hispanic or Latino) with the field's choice codes, and only an exact match imports. An ethnicity field coded `0, Hispanic or Latino | 1, Not Hispanic or Latino` never matches. In a production project that already has data, don't recode the existing field (that changes the meaning of saved values). Add a new field with the standard codes, for example:

`2135-2, Hispanic or Latino | 2186-5, Not Hispanic or Latino | UNK, Unknown`

and map that one instead. Branching logic or calculations that compare the coded field with `'0'`, `'1'` and so on must be updated too.

#### Available demographic fields

The demographic source fields CDP can map are: MRN and FHIR ID; first and last name; date of birth; sex, legal sex, sex for clinical use and gender identity (with code and text variants); race (first value, or all coded values); ethnicity; address (street, city, district/county, state, postal code, country); home and mobile phone numbers; email addresses; preferred language; pronouns; marital status; deceased flag and date of death; general practitioner; managing organization; and up to three emergency contacts (name, relationship, phone).

**Address (country)** is the country of the patient's current address. There is **no country of birth or place of birth** field: CDP doesn't read the FHIR Patient `birthPlace` extension. Collect country of origin in a regular field, or include it in an EHR data extract if your EHR records it.

#### Expanded demographic mappings

The set of demographic data CDIS can retrieve has widened considerably:

| Addition | Version |
| --- | --- |
| **FHIR ID** available as a patient identifier, plus personal preferences such as **patient pronouns** | 15.3.3 |
| **Multi-race mapping** — a new optional "Race (all coded values)" field captures **every** race the EHR sends, without breaking existing single-value mappings | 15.9.0 |
| **Gender identity** can be mapped **separately** from legal sex and sex for clinical use, where the EHR supplies those values distinctly | 17.1.3 |

> **Important:** The 15.9.0 and 17.1.3 additions exist because the earlier single-field model silently lost information. A patient recorded in the EHR with several races, or with a gender identity distinct from their legal sex, previously had that collapsed into one value on import. If your project began before these versions and those variables matter analytically, the historical data may be less complete than the current mapping suggests — check before combining old and new records.

> **Note:** Mapping these fields does not create them. The project still needs correctly coded answer choices, and the additional fields must be mapped explicitly.

---

## 5. Importing Data: Two Access Methods

### 1. EHR Launch

**EHR Launch** means opening REDCap as an embedded window from within the EHR interface. This is the usual first step — it initiates the user's OAuth2 authorization for FHIR services.

- A list of the CDP-enabled projects the user has access to is displayed. The user can add the current patient to a project by clicking **Add patient**, which requires the **Create Records** user right in that project.
- Non-temporal fields (e.g., demographics) are fetched immediately when a patient is added.
- Once inside a project, the user can enter data normally and adjudicate CDP data.

After completing at least one EHR Launch, the user is authorized and can use CDP from either inside the EHR window or from the REDCap side in a normal browser.

> **Note:** REDCap's help text says an EHR Launch is always required first, but the project's EHR access panel also offers a **Standalone Launch**, which authorizes the user from a normal browser without opening REDCap inside the EHR. Whether it works depends on how your institution's EHR app is registered — ask your REDCap administrator.

### 2. REDCap Side (Outside the EHR)

Users can access their REDCap project from a regular browser and pull data for existing patients:

- Navigate to the patient's record in the project.
- If the patient does not exist yet, create a new record and enter the patient's MRN into the mapped MRN field. REDCap will immediately begin pulling data from the EHR in real time.
- If temporal fields are mapped, those values will not be fetched until their associated date/time field has a value entered.

---

## 6. Adjudication

**Adjudication** is the process of accepting cached EHR data and saving it in the project. How it happens depends on the project's adjudication method (section 6.1).

With the **Manual** method, the adjudication screen can be accessed from two places:
1. **Record Status Dashboard** — For users with the Adjudicate Data privilege, a column shows the count of pending items per record. Click the count to open the adjudication screen.
2. **Data entry form** — A red counter at the top of the page indicates pending items. Click **View** to open the adjudication screen.

On the adjudication screen:
- REDCap pre-selects a value where it can: one matching the value already in REDCap, else the one picked by the field's preselect strategy (e.g. "Minimum value" or "Latest value", set on the mapping page), else the first value returned. Always check the pre-selected values.
- The user selects the radio button for each value to import, then clicks **Save** to store the values in the project.
- Unadjudicated items can be left and returned to later.

### 6.1 Adjudication method: Manual, Instant or Automatic

The **Adjudication method** setting on the CDP mapping page decides whether a person reviews each value:

| Method | What happens |
|---|---|
| **Manual** (default) | A user reviews and accepts each record's data on the adjudication screen, as above. |
| **Instant** | A Record Status Dashboard button (for users with Adjudicate Data) saves all pending data for the records on the current dashboard page in one step, optionally as a background process. |
| **Automatic** | A background job (which runs every few minutes) saves newly pulled data into the records, with no user review. |

- **Instant** and **Automatic** need a **preselect strategy** on **every** temporal field mapping, which REDCap uses to pick the value to save; otherwise the method switches back to **Manual**. Saved values can **overwrite existing data**.
- They are only offered if the administrator allows **"Enable Instant Adjudication for all CDP projects?"** in the CDIS Control Center settings (on by default in a new installation).

> **Important:** Instant and Automatic save EHR data without anyone looking at it first. Confirm with your study team that every preselect strategy picks the right value, and spot-check saved values.

### 6.2 Adjudication display options

The adjudication modal has controls for narrowing what is shown, which matters on records with many source values:

- **Show matching REDCap values** — a toggle, off by default
- limit results to the **current instrument** (**Display this form only**)
- then narrow further to the **current event or instance** (**Current event/instance only**)

> **Version caveat (16.0.x LTS):** Only the **Show matching REDCap values** toggle exists; the instrument and event/instance filters, and the pre-fetch check below, arrived in 17.2.1. On 16.0.x, check which event or instance each listed value belongs to.

REDCap also validates the record identifier and the mapped temporal reference field **before** fetching source data, so an invalid value produces a clear message rather than an empty or confusing result set.

### 6.3 How adjudication has changed

The adjudication workflow was rebuilt across many releases. If you are working from older notes or training material, expect differences.

| Change | Version |
| --- | --- |
| Cleaner layout and easier interaction throughout the CDP adjudication flow | 15.6.0 |
| Clearer display of adjudication values, and guidance on next steps when the EHR returns **no data** | 15.7.4 |
| Item counts reflect transformer-adjusted values; the modal always offers **Save** when selections are possible | 15.7.5 |
| Improved handling of empty clinical data — no more error messages when there is simply nothing to show | 15.9.0 |
| Pre-fetch validation and the display options above | 17.2.1 |

> **Version caveat (below 16.1.8 Standard / 16.0.19 LTS):** In longitudinal projects with repeating events, CDP and DDP users reviewing source data could see **blank REDCap date/time values**, and adjudicated values could be **saved to the wrong event instance**. This one silently misplaces data rather than failing visibly, so on affected versions it is worth spot-checking that adjudicated values landed in the instance you expected.

> **Version caveat (below 15.7.1 Standard):** In longitudinal projects adjudicating data across multiple events, the system could become confused about which event incoming EHR data belonged to, **possibly saving data to the wrong event**.

### 6.4 Mapping Helper

The **Mapping Helper** supports setup and troubleshooting without needing a live EHR fetch:

| Capability | Version |
| --- | --- |
| Review **pasted or uploaded FHIR payloads** to inspect supported resource data, without fetching live data from the EHR | 17.1.3 |
| **Search for available patient identifiers** by entering patient demographics, to validate patient lookup and mapping setup | 17.1.3 |
| CDP Mapping Setup reachable directly from the Clinical Data Interoperability Services section of the left-hand project menu, next to Mapping Helper | 17.2.0 |
| Mapping results gain a **collapsible summary** (entries per category, unique mappings, mapping-status coverage, REDCap workflow, EHR/FHIR source, progressive fetched totals, filtered vs. category totals); categories sorted alphabetically; table headings and mapping statuses stay visible while scrolling | 17.4.2 |

Both 17.1.3 additions address the same problem: previously, checking whether a mapping was correct meant pulling real patient data. Working from a pasted payload lets you validate the setup without touching live records.

Mapping management itself was also reworked — a form-based workflow with better performance on large mapping sets and event-aware tools for copying mappings across events (16.0.8), a sticky header with select-all and switch-style toggles when copying to multiple events (16.0.9), and validation messages shown under the related field column rather than only in the FHIR column (16.0.9).

---

## 7. Automatic Data Monitoring (Cron Job)

Once a patient has been added to a CDP project, REDCap automatically re-checks the EHR for new data for that record in the background. Both timings are set by the administrator on the CDIS Control Center page:

- Each record is re-checked at a set interval (default every **24 hours**).
- A record stays queued only while it was changed (data entry, file upload, locking or e-signature) within the **"Time of inactivity after which REDCap will stop checking for new data"** (default **7 days**). Editing it again re-queues it.
- The project must have had activity in that window and be in **Development** or **Production** status.
- Temporal fields with a future date keep being checked.

Background checks use a project user's stored EHR authorization (see Token Priority Rules in [RC-CDIS-01 — Clinical Data Interoperability Services: Overview & Control Center Setup](RC-CDIS-01_Clinical-Data-Interoperability-Services-Overview-and-Setup.md)). Fetched data waits for adjudication unless the project uses the **Automatic** method.

---

## 8. User Access Web Service (Optional)

Administrators can optionally set up a **User Access Web Service** to add an extra layer of control over which users are authorized to adjudicate data from the EHR. This is configured by the REDCap administrator and technical team. If no service address is set, everyone with the CDP privileges is allowed; if the service fails, the user is denied. REDCap checks once per project per login session.

---

## 9. Common Questions

**Q: Can I use CDP without mapping all of my EHR fields?**
Yes. Field mapping is flexible — you only map the EHR fields that are relevant to your study. You are not required to map every available EHR field. Map only what you need for your project.

**Q: What happens if a temporal field does not have an associated date field with a value?**
Temporal fields (like lab results or vitals) will not be fetched from the EHR until their associated date/time field has a value entered in REDCap. This is by design — the date field defines the time window for the query. Without a date, there is no time window to search.

**Q: Can I use the same EHR field mapped to multiple REDCap fields?**
Yes. CDP supports many-to-many field mappings, meaning one EHR field can map to multiple REDCap fields, and one REDCap field can receive data from multiple EHR fields. This flexibility allows you to organize EHR data according to your study's needs.

**Q: How long does the automatic cron job monitor for new EHR data after a patient is added?**
It depends on activity, not on when the patient was added. A record is re-checked (default every 24 hours) while it has been changed within the administrator's "Time of inactivity after which REDCap will stop checking for new data" (default 7 days); after that, monitoring stops until the record is edited again. Users can still pull data manually by opening the record.

**Q: What is the difference between adjudicating one value versus multiple values?**
REDCap pre-selects a value where it can (one matching REDCap, else the field's preselect strategy such as "Minimum value" or "Latest value", else the first value). When several values come back (e.g. multiple lab results on one date), check the pre-selection before clicking **Save**.

**Q: Does every value pulled from the EHR have to be reviewed by a person?**
Only with the default **Manual** adjudication method. With **Instant**, a user saves all pending data for a Record Status Dashboard page in one step; with **Automatic**, a background job saves newly pulled data every few minutes with no review. Both need a preselect strategy on every temporal field and the system-wide Instant Adjudication option (on by default).

**Q: How do I pull each patient's most recent lab value?**
Only within one window: anchor the field to a date that has a value (not @TODAY), set the preselect strategy to **Latest**, and remember the offset is at most 365 days and applies to every temporal mapping in the project. Results older than the window aren't found. For most-recent values regardless of age, use a one-time EHR data extract instead.

**Q: Can CDP save the date of the lab result it imports?**
No. The adjudication screen shows each value's date and time, but only the value is saved. Add a separate date field and fill it in by hand during adjudication if you need it.

**Q: Why doesn't my ethnicity (or race or sex) field get any data?**
The field's choice codes must be the standard codes the EHR sends (for example `2135-2` and `2186-5` for ethnicity). CDP matches codes exactly and doesn't translate. Use the code lists in the CDP **"Tell me more"** dialog; in a production project with data, add a new correctly coded field rather than recoding the old one.

**Q: Can CDP pull a patient's country of birth or country of origin?**
No. CDP can pull the country of the patient's current address, but not birthplace.

**Q: Can clinical notes be imported in any format?**
No. CDP only imports clinical notes if they are in HTML format. If your EHR stores notes in other formats (plain text, PDF, etc.), you cannot import them via CDP. Use the Clinical Data Mart (CDM) instead, which accepts notes in any format.

---

## 10. Common Mistakes & Gotchas

**Forgetting to map the patient identifier field (MRN) before enabling EHR Launch.** CDP requires a field mapped to the EHR patient identifier so that REDCap knows which patient record to retrieve. If the MRN field is not mapped, users will not be able to add patients from the EHR. Always map your institution's patient ID field first.

**Not understanding the difference between EHR Launch and REDCap-side access.** EHR Launch (opening REDCap from inside the EHR) is the usual way to get the initial OAuth2 authorization (a **Standalone Launch** from the project may also work, depending on your institution's EHR app registration). After that, users can access CDP from a regular browser. A common mistake is assuming users must always launch from the EHR. Once authorized, users have the flexibility to use either method.

**Using day offsets that are too narrow for temporal fields.** The day offset defines a ± window around a date (e.g., ±1 day means 3 days total). If you set too narrow a window, relevant lab results or vitals that fall outside the range will be missed. Discuss appropriate windows with your clinical team before mapping temporal fields.

**Expecting a different day offset per mapping.** The offset is one project-wide setting (maximum 365 days). Widening it for a "most recent" field also widens the window for every baseline field. Set baseline fields to **Nearest value (based on timestamp)** and check the pre-selections.

**Using @TODAY as the anchor date for temporal fields.** @TODAY fills in only when someone opens the form while the field is empty, then keeps that date. Most records end up with no anchor (so nothing is pulled) or a stale one. Use a plain date field that you fill in or import.

**Assigning demography fields without using the correct FHIR terminology codes.** If you map race, sex, or ethnicity fields without the required standardized FHIR code lists, REDCap still lets you save the mapping, but the EHR values will not match your answer choices and will not import cleanly (they show up as problems at adjudication). Use the code lists in the CDP "Tell me more" dialog on the Project Setup page, or ask your REDCap administrator.

**Adjudicating data without reviewing field names and units.** It is easy to approve EHR data quickly without noticing that values are in different units or that field labels don't match expectations. Always review the adjudication screen carefully, especially for numeric values (e.g., is this lab value in mg/dL or mmol/L?).

**Switching to Instant or Automatic adjudication without checking the preselect strategies.** These save EHR data unreviewed and can overwrite existing values. Test the preselect strategies on a few records with Manual adjudication first.

**Changing mappings on a live project without expecting a full re-fetch.** Any mapping change makes REDCap re-fetch data for every record, so new pending items can appear on records already adjudicated.

---

## 11. Related Articles

- [RC-CDIS-01 — Clinical Data Interoperability Services: Overview & Control Center Setup](RC-CDIS-01_Clinical-Data-Interoperability-Services-Overview-and-Setup.md)
- [RC-CDIS-03 — Clinical Data Mart (CDM): Setup and Usage](RC-CDIS-03_Clinical-Data-Mart-Setup-and-Usage.md)
- [RC-CDIS-04 — CDP vs CDM: Feature Comparison](RC-CDIS-04_CDP-vs-CDM-Feature-Comparison.md)
- [RC-AT-09 — Action Tags: @CALCTEXT & @CALCDATE — Calculations](RC-AT-09_Action-Tags-Calculations.md) (for the @RICHTEXT action tag context, see [RC-AT-07 — Cosmetic Action Tags](RC-AT-07_Action-Tags-Cosmetic.md))
- [RC-AT-07 — Cosmetic Action Tags](RC-AT-07_Action-Tags-Cosmetic.md) (includes @RICHTEXT)
- [RC-LONG-01 — Longitudinal Project Setup](RC-LONG-01_Longitudinal-Project-Setup.md)
- [RC-LONG-02 — Repeated Instruments & Events Setup](RC-LONG-02_Repeated-Instruments-and-Events-Setup.md)
