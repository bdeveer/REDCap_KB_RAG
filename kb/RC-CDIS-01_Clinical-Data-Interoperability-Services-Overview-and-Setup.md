

**Clinical Data Interoperability Services (CDIS): Overview and Control Center Setup**

| **Article ID** | [RC-CDIS-01 — Clinical Data Interoperability Services: Overview & Control Center Setup](RC-CDIS-01_Clinical-Data-Interoperability-Services-Overview-and-Setup.md) |
|---|---|
| **Domain** | Clinical Data Interoperability Services |
| **Applies To** | Institutions with FHIR/HL7 integration and EHR connectivity |
| **Requires** | Any supported version |
| **Verified Against** | REDCap v17.6.5 (Standard) / v17.3.31 and v16.0.61 (LTS) — CDIS setup and Break the Glass behaviour checked against source code; pages not re-captured |
| **Prerequisite** | None |
| **Version** | 1.2 |
| **Last Updated** | 2026-11 |
| **Author** | [See KB-SOURCE-ATTESTATION.md](KB-SOURCE-ATTESTATION.md) |
| **Related Topics** | [RC-CDIS-02 — Clinical Data Pull (CDP): Setup and Usage](RC-CDIS-02_Clinical-Data-Pull-Setup-and-Usage.md); [RC-CDIS-03 — Clinical Data Mart (CDM): Setup and Usage](RC-CDIS-03_Clinical-Data-Mart-Setup-and-Usage.md); [RC-CDIS-04 — CDP vs CDM: Feature Comparison](RC-CDIS-04_CDP-vs-CDM-Feature-Comparison.md)|
| **Synonyms** | how do i connect redcap to an ehr; set up cdis in the control center; smart on fhir integration with redcap; import clinical data from electronic health records; what is the difference between cdp and cdm; configure ehr connectivity for redcap; fhir hl7 clinical data setup; enable clinical data pull and data mart |

---

> **Administrator access required.** The CDIS Control Center page is only available to REDCap administrators. Any administrator with Control Center access can view it (read-only); saving changes requires the **Modify system configuration pages** administrator right.

---

## 1. Overview

Clinical Data Interoperability Services (CDIS) is the technical infrastructure that enables REDCap to communicate with Electronic Health Record (EHR) systems. It uses the SMART on FHIR technology stack to standardize how clinical data flows from an EHR into REDCap. CDIS must be configured once at the system level; after setup, two distinct modules — Clinical Data Pull (CDP) and Clinical Data Mart (CDM) — can use it independently to import clinical data in different ways suited to different use cases.

---

## 2. What Is CDIS?

**Clinical Data Interoperability Services (CDIS)** is the technical infrastructure within REDCap that enables communication between REDCap and an EHR (Electronic Health Record) system. It powers two built-in REDCap modules:

- **Clinical Data Pull (CDP)** — imports clinical data one patient at a time, with an adjudication workflow
- **Clinical Data Mart (CDM)** — imports clinical data in bulk for many patients at once

Both modules rely on the same CDIS foundation. Once CDIS is configured at the system level, both CDP and CDM can use it independently.

---

## 3. Key Terminology

| Term | Meaning |
|---|---|
| **EHR / EMR** | Electronic Health Record system (e.g., Epic, Cerner) |
| **CDP** | Clinical Data Pull — one patient at a time |
| **CDM / Data Mart** | Clinical Data Mart — bulk import for many patients |
| **CDIS** | Clinical Data Interoperability Services — the shared infrastructure |
| **FHIR** | Fast Healthcare Interoperability Resources — standardized data format (pronounced "fire") |
| **SMART on FHIR** | Technology stack combining SMART (app authorization) with FHIR web services |
| **OAuth2** | Authorization protocol used by FHIR services to authenticate EHR users |
| **Break the Glass (BTG)** | Epic's mechanism for restricting access to a protected patient's record, requiring the requester to take a deliberate, logged action to obtain it. See Section 6a |

---

## 4. How CDIS Works

CDIS uses the **SMART on FHIR** technology stack — a set of HTTP web services that transfer structured clinical data out of an EHR in a standardized FHIR format. Most major EHR systems (Epic, Cerner, etc.) implement their own version of FHIR web services, so the setup process varies by EHR, but the overall framework is consistent.

From a security standpoint, CDIS requires **HTTPS (encryption-in-transit)** for all communication between the EHR's FHIR server and the REDCap server. OAuth2 is used to authorize users when data is exported from the EHR.

---

## 5. System-Level Setup (Control Center)

Before any project can use CDP or CDM, an administrator must configure CDIS on the **Clinical Data Interoperability Services** page in the Control Center.

### Setup Steps

1. **Download the setup ZIP file** from the CDIS Control Center page. The ZIP contains setup instructions and technical specifications. Use the EHR-specific instructions if available, otherwise use the "Instructions - General" file.

2. **Create a FHIR client/app on the EHR side** — An EHR technical team contact must create a FHIR app (client) on the EHR system with credentials (e.g., client ID, client secret) that REDCap will use to call the FHIR web services.
   - For Epic, you do not build your own app: your Epic team requests the published REDCap app from Epic's app marketplace (formerly App Orchard). You still enter that app's Client ID, Client Secret and FHIR URLs in REDCap.

3. **Enter configuration details in the Control Center** — Enter the credentials and endpoint information provided by the EHR team on the **FHIR Systems** tab, and set either or both modules (CDP, CDM) to **Enabled** on the **Settings** tab.

4. **Create an EHR launch point** — The EHR technical team creates a launch point (e.g., a button, link, or menu item) inside the EHR user interface that opens REDCap embedded within the EHR. Plan for this for every EHR, including Epic.

Once a user has authorized REDCap (normally by launching it from inside the EHR), REDCap can make outbound calls to the EHR when that user works with CDP or CDM from the REDCap side (i.e., in their web browser, outside the EHR).

> **Note — EHR launch vs. Standalone Launch.** REDCap's own help text says users must launch REDCap from the EHR at least once. In practice, every supported version also offers a **Standalone Launch** link in the project's EHR access panel, which lets a user authorize from REDCap directly if your institution's EHR app registration supports it. Ask your administrator which route your users should take; the EHR launch point remains the safest default.

### Where to Find CDIS in the Control Center

The **Clinical Data Interoperability Services** page is listed under **Miscellaneous Modules** in the Control Center menu, separate from the general Modules/Services Configuration page. Besides documentation links and the CDP/CDM comparison, it has four tabs:

| Tab | What it holds |
|---|---|
| **Settings** | Module switches and system-wide options (see below) |
| **FHIR Systems** | One entry per connected EHR/FHIR system (more than one is possible): Client ID, Client Secret, FHIR base and authorization URLs (with URL auto-discovery), the **Redirect URL** to give your EHR team, and identity provider / patient identifier strings |
| **Custom Mappings** | Additional local FHIR mappings |
| **Tools** | Maintenance utilities, including a list of expired FHIR tokens |

Notable options on the **Settings** tab include: Instant Adjudication for CDP, which user type is used for Break the Glass, an optional User Access Web Service URL, whether CDP information is shown on the Project Setup page, whether normal users may grant CDP rights, how often CDP re-fetches data (default 24 hours) and how long a record may be inactive before background fetching stops (default 7 days), whether EHR times are GMT, importing patient email addresses, and CA certificate handling.

> **Version caveat (17.x):** SHARE has its own separate configuration page in 17.x and is not part of the four tabs above. It is absent from 16.0.x LTS.

---

## 6. Additional Control Center Resources on the CDIS Page

The CDIS Control Center page also links to:

- A user-facing handout (covers CDP only), plus a separate overview PDF covering both CDP and CDM under **Resources** (suitable for sharing with users)
- The setup instructions ZIP file with technical specifications
- A comparison table of CDP vs CDM differences (see [RC-CDIS-04 — CDP vs CDM: Feature Comparison](RC-CDIS-04_CDP-vs-CDM-Feature-Comparison.md))
- A survey for requesting additional FHIR data mappings
- Reference lists for mappable FHIR data (DSTU2 and R4 versions)

### 6.1 CDIS Infrastructure Settings

Several changes affect where CDIS puts things and how background work behaves. They rarely need attention until something breaks, at which point they are the first place to look.

| Change | Version |
| --- | --- |
| Twig replaces Blade as the templating engine for the EHR authorisation workflow; the enhanced error page lists relevant pages visited | 15.5.0 |
| Data Mart FHIR fetching runs each MRN and resource — including paginated FHIR results — in **separate subprocesses**, improving performance and isolation | 15.9.0 |
| A weekly **cron job** prunes expired FHIR tokens, preventing memory issues | 16.0.0 |
| Administrators may set a single **dedicated CDIS folder** for CDIS temporary/cache files, keeping CDIS temp data out of the system temp directory. Improves stability where load balancers or multiple app servers are in play | 16.0.8 |
| A **fetch reconciler** resets records stuck in a "fetching" state | 16.0.8 |
| Temporary state moved to temp-data database tables with cron cleanup, so storage does not grow unbounded (17.x; 16.0.x LTS still uses temp files) | 16.1.1 |
| Data Mart processing follows **record sort order** rather than MRN sort order | 16.1.2 |
| Grouped diagnostics, suggested next steps, safe callback metadata and sanitized token-endpoint response details on the FHIR launcher error page | 17.2.0 |
| SMART on FHIR EHR launch better maintains launch context and returns users to the intended REDCap workflow through browser restrictions, Shibboleth or external login handoffs | 17.1.2 |
| CDP, FHIR and Data Mart workflows report additional progress detail, identifying the affected project and processing stage | 17.3.1 |

> **Note — the dedicated CDIS folder (16.0.8) is worth setting on multi-server 16.0.x LTS deployments.** Where CDIS temp files land in a per-server system temp directory, a background job started on one application server may not find state written by another. The dedicated folder makes the location explicit and shared.

> **Version caveat (17.x):** The CDIS folder setting is shown on 16.0.x LTS but no longer shown in 17.x, where temporary state lives in the database. A path saved before upgrading still applies, so if you set one on 16.0.x, keep that folder in place and reachable from every application server after upgrading.

> **Version caveats — background fetching.** Two defects left background CDP work silently incomplete rather than visibly failing. Background workflows could **stop before processing all selected data**, leaving records incomplete (fixed 16.1.6 Standard / 16.0.17 LTS), and background jobs could **crash repeatedly** where large fetch histories or stale fetch states exhausted server memory (fixed 17.0.6 Standard / 16.0.28 LTS). If background fetching on an older instance appears to run but leaves gaps, these are the likely cause rather than the mapping.

---

## 6a. Break the Glass (Epic only)

Some patients' records are **protected** in Epic — VIP patients, employees, staff family members, or anyone flagged for restricted access. Retrieving their data requires the requester to deliberately "break the glass": an explicit, logged action acknowledging they are accessing a protected record.

When CDIS encounters such a patient, the data does not simply arrive. REDCap detects the protection, surfaces it, and requires a user to confirm before the pull can proceed.

> **Note:** This is an **Epic-only** feature. It has no equivalent in other EHR systems CDIS connects to.

### 6a.1 The workflow

Two switches must be on: Break the Glass in the system CDIS settings (labelled "(for Epic only)"), and **Break-the-Glass settings for this project**, which only an administrator can set per project.

1. During a data pull, CDIS detects that a patient — or, from 16.0.4, a specific **resource or endpoint** — is protected.
2. The patient is added to a per-project **protected patient list**.
3. A user with access opens the **Break the Glass** page, chooses to proceed, and enters a reason and an explanation.
4. Only at that point does REDCap request a fresh BTG-enabled FHIR token from Epic.
5. The user completes a **sensitive-data confirmation** step (see the version caveat below).
6. Data flows, and the action is logged.

> **Important — the token is requested late, deliberately.** Before 15.8.1, REDCap requested the BTG token as soon as a protected patient was detected. Those tokens could expire before anyone acted on them, so the break would fail when finally attempted. Since 15.8.1 the token is requested only when a user actually chooses to break the glass, guaranteeing it is valid at the moment it is used.

### 6a.2 How the feature has changed

| Change | Version |
| --- | --- |
| BTG logging extended to cover failures and no-op cases — not just successful breaks, but also where BTG was deemed unnecessary or errored | 15.0.0 |
| Data can flow from Epic even when the **Patient (demographics) endpoint is not part of the pull**. Previously, patients could not be evaluated for BTG unless that endpoint was explicitly requested | 15.4.0 |
| Token requested on user action rather than on detection; protected patients remain listed for **5 days** rather than 1 | 15.8.1 |
| Clearer feedback when obtaining a FHIR token during the BTG process | 15.8.4 |
| **Resource/endpoint-level** protection detection, not only patient-level, so BTG can be tracked and re-verified against the specific request that returned partial or limited data | 16.0.4 |
| Protected-patient list TTL raised from 5 days to **10 days**, and the list consolidated into a single managed location to avoid mismatches between storage paths | 16.0.6 |
| Candidate lists cached in the REDCap `temp` folder using a `.btg` extension and a filename containing the project PID (still the behaviour on 16.0.x LTS) | 16.0.8 |
| Temporary state moved into **temp-data database tables** rather than files, removing sensitivity to filesystem timestamp and locking quirks; expired entries cleaned by cron (17.x only) | 16.1.1 |
| Sensitive-data confirmation accepts **email code, SMS code, authenticator app code and Duo** in addition to password, plus an attestation (17.x only) | 16.1.2 |

> **Version caveat (16.0.x LTS):** Sensitive-data confirmation is password-only, which is awkward for anyone authenticating through SSO who may not have a REDCap password to type. On 17.x, users choose password, email, SMS, authenticator or Duo and confirm an attestation; the step is blocked if the user has no mapped EHR user name. If SSO users on 16.0.x cannot complete Break the Glass, plan an upgrade to a 17.x release.

> **Version caveat (below 17.1.3 Standard):** On institutions whose web server requires explicit page file names in URLs, users could not open the Break the Glass page at all. Fixed in 17.1.3.

> **Version caveat (below 17.4.1 Standard):** When Clinical Data Pull met a BTG-protected patient during a **background** fetch, repeated patient requests could exhaust memory and crash the REDCap background system before any clinical data was retrieved. On affected versions a single protected patient can stall background fetching for the whole instance, so this is worth ruling out when background CDP jobs fail without an obvious cause.

---

## 6b. Access Token Priority Rules (project level) *(15.1.0+)*

This is a **project** page, not part of the Control Center: open it from the **Token Priority Rules** link in the project's EHR access panel. The project creator or an administrator can define **prioritisation rules for selecting which FHIR access token** is used to fetch data from the EHR.

It matters where several users in a project each hold a FHIR access token and data is fetched in the **background** (for example, scheduled CDP fetches). Without rules, the token chosen is not necessarily the one you would pick — and tokens differ in what they can reach, so the same fetch can return different results depending on whose token was used. When you fetch interactively, REDCap uses your own token, so the rules have little effect there.

---

## 7. Common Questions

**Q: What is the difference between CDIS, CDP, and CDM?**
CDIS is the underlying infrastructure and configuration layer that must be set up first. CDP and CDM are two separate modules that both use CDIS to import data. CDP is best for small-scale, real-time, patient-by-patient data pulls with adjudication; CDM is best for bulk imports of many patients at once. You can use both modules simultaneously once CDIS is configured.

**Q: What EHR systems does CDIS support?**
CDIS supports any EHR system that implements FHIR (Fast Healthcare Interoperability Resources) web services. Major systems include Epic, Cerner, and others. The REDCap CDIS Control Center page includes EHR-specific setup instructions for some systems (like Epic) and a general setup guide for others.

**Q: Do I need to configure CDIS separately for CDP and CDM?**
No. CDIS configuration is done once at the system level. After initial setup, you can enable either CDP, CDM, or both modules independently. Both will use the same CDIS credentials and FHIR connection.

**Q: Who can access the CDIS Control Center page?**
Only REDCap administrators can access the CDIS Control Center page. Any administrator with Control Center access can view it read-only; saving changes requires the **Modify system configuration pages** administrator right. This is where system-level FHIR credentials are entered and where CDP/CDM modules are enabled. Non-administrators cannot view this page.

**Q: What happens if CDIS is not configured — can projects still use CDP or CDM?**
No. CDIS must be configured and enabled at the system level before any project can use CDP or CDM. If a project tries to use these modules without CDIS configuration, they will not function.

**Q: Is OAuth2 authorization required every time a user accesses CDP or CDM?**
No. After the user completes the initial authorization (an EHR launch, or a **Standalone Launch** from the project's EHR access panel where your institution's EHR app registration supports it), they can access CDP or CDM from the REDCap side in a regular web browser without launching from within the EHR again, as long as their token can be refreshed.

---

## 8. Common Mistakes & Gotchas

**Not downloading and reviewing the EHR-specific setup instructions.** The CDIS Control Center provides a setup ZIP file with institution-specific or EHR-specific instructions. Some EHR systems (like Epic) have simplified procedures or different technical requirements. Skipping this step often leads to misconfigured FHIR endpoints or missing required credentials. Always download the ZIP and follow the instructions for your specific EHR.

**Forgetting to create the EHR launch point.** Users must authorize REDCap through OAuth2 before CDP or CDM can fetch data for them, and the usual route is launching REDCap from within the EHR (as an embedded window). A **Standalone Launch** link in the project's EHR access panel is an alternative, but whether it works depends on how your EHR app is registered. Without a launch button or link inside the EHR interface, users at many institutions will not be able to authorize. Coordinate with your EHR technical team to confirm the launch point is created before going live.

**Assuming FHIR endpoints and credentials are the same across all environments.** If your institution has separate DEV, TEST, and PROD EHR environments, each one will have its own FHIR endpoints, client IDs, and secrets. A common mistake is to use TEST credentials in a PROD REDCap instance (or vice versa). Verify which environment your REDCap instance connects to and ensure the credentials match that environment.

**Enabling CDP and CDM without clear use-case planning.** Both modules use the same CDIS infrastructure but serve different needs (CDP for real-time, patient-by-patient; CDM for bulk retrospective). Enabling both without a clear plan can lead to confusion about which module to use for a given project. Plan ahead which projects will use which module.

---

## 9. Related Articles

- [RC-CDIS-02 — Clinical Data Pull (CDP): Setup and Usage](RC-CDIS-02_Clinical-Data-Pull-Setup-and-Usage.md)
- [RC-CDIS-03 — Clinical Data Mart (CDM): Setup and Usage](RC-CDIS-03_Clinical-Data-Mart-Setup-and-Usage.md)
- [RC-CDIS-04 — CDP vs CDM: Feature Comparison](RC-CDIS-04_CDP-vs-CDM-Feature-Comparison.md)
- [RC-CC-06 — Control Center: Modules & Services Configuration](RC-CC-06_Control-Center-Modules-and-Services.md)
- [RC-CC-07 — Control Center: Users & Access Management](RC-CC-07_Control-Center-User-Management.md) (for granting Data Mart privileges)
