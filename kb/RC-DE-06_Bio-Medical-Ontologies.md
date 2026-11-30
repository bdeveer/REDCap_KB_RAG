

**Data Entry — Bio-Medical Ontologies**

| **Article ID** | [RC-DE-06 — Bio-Medical Ontologies](RC-DE-06_Bio-Medical-Ontologies.md) |
|---|---|
| **Domain** | Data Entry |
| **Applies To** | All REDCap project types; data entry users |
| **Requires** | Any supported version |
| **Verified Against** | REDCap v17.6.5 (Standard) / v17.3.31 and v16.0.61 (LTS) — ontology field behaviour checked against source code; pages not re-captured |
| **Prerequisite** | [RC-DE-05 — Field Validations](RC-DE-05_Field-Validations.md) |
| **Version** | 1.2 |
| **Last Updated** | 2026-11 |
| **Author** | [See KB-SOURCE-ATTESTATION.md](KB-SOURCE-ATTESTATION.md) |
| **Related Topics** | [RC-DE-05 — Field Validations](RC-DE-05_Field-Validations.md); [RC-DE-02 — Basic Data Entry](RC-DE-02_Basic-Data-Entry.md); [RC-CC-06 — Control Center: Modules & Services Configuration](RC-CC-06_Control-Center-Modules-and-Services.md) |
| **Synonyms** | how do i search a medical terminology field; use icd-10 rxnorm or loinc lookup in redcap; bioportal ontology field data entry; enter a diagnosis or medication using a controlled vocabulary; search standardized clinical codes during data entry; ontology field type how to use; pick a coded term from a lookup table; bio-medical ontology autocomplete field |

---

## 1. Overview

This article explains how to use bio-medical ontology fields during data entry in REDCap. Ontology fields are a special type of text input that connect to standardized medical terminology lookup tables hosted on an external server (BioPortal). Rather than typing a value directly, you search a controlled vocabulary and select a matching term. This ensures that clinical concepts like diagnoses, medications, and lab tests are recorded using standardized codes and descriptions. REDCap provides access to over 400 ontologies; the most common in clinical research are ICD-9/ICD-10, RxNorm, and LOINC.

---

## 2. Key Concepts & Definitions

**Bio-Medical Ontology**

A standardized, hierarchical vocabulary of terms used to describe concepts in a particular domain of medicine or biology. In REDCap, ontology fields connect to these vocabularies so that entries conform to recognized codes and descriptions rather than free text.

**BioPortal**

The third-party server that hosts the ontology databases REDCap queries. BioPortal is maintained by the National Center for Biomedical Ontology. When you type in an ontology field, your browser asks the REDCap server, and the **REDCap server** sends the search query to BioPortal in real time. Your own computer never contacts BioPortal directly.

**Ontology Code**

A unique identifier assigned to each term within an ontology (e.g., `E11` for Type 2 diabetes mellitus in ICD-10). Most ontologies allow searching by either the code or the descriptive term.

**Controlled Vocabulary**

A fixed, curated set of terms. On data entry forms and surveys, ontology fields enforce controlled vocabulary — you must select from the lookup results rather than entering arbitrary free text. (Data imports are not checked against the ontology; see Section 5.)

**What is stored**

REDCap stores the selected term's **code** as the field value and displays the descriptive label next to it (the label is kept by REDCap so it does not have to be looked up again). Raw data exports therefore contain the code; exports with labels, reports, PDFs and piping show the label.

---

> **Note (15.6.1):** Where **BioPortal** is the only ontology service configured on the server, it is now **selected automatically** in the Edit Field dialog rather than requiring an explicit choice from a single-item list.

---

## 3. How to Use an Ontology Field

Using an ontology field is similar to using a search engine. The field looks like a text box but behaves differently from a standard validated field.

**Step 1: Start typing.** Click the ontology field and begin typing either the descriptive name of the concept or its corresponding code. The search starts once you have typed at least **2 characters**, and results appear as a dropdown list below the field.

**Step 2: Review the results.** The dropdown shows up to **20** terms from the configured ontology that match your search. Each result typically displays both the term's descriptive name and its code. If the term you want is not listed, type more of it to narrow the search.

**Step 3: Select a match.** Click the result that best matches what you intend to record. The field is populated with the selected term. You cannot manually type a final value — the value must be selected from the lookup results.

> **Note:** If your search returns no results, try alternative spellings, broader terms, or the numeric code directly. If the ontology field is not returning results at all, this may indicate a connectivity issue between the REDCap server and BioPortal — contact your project manager or REDCap support.

**On surveys.** Ontology fields work on surveys in the same way. On a public survey protected by a CAPTCHA, the search only works after the respondent has passed the CAPTCHA.

**Missing data codes.** If the project defines missing data codes, they can be used on an ontology field like on any other field.

#### Setting up an ontology field (project designers)

In the Online Designer, an ontology field is a **Text Box** field with a biomedical ontology selected instead of a validation type. In a data dictionary, put `BIOPORTAL:ACRONYM` in the **Choices, Calculations, OR Slider Labels** column of a Text field, where ACRONYM is the BioPortal acronym of the ontology (for example `BIOPORTAL:ICD10CM`). The option only appears if your REDCap administrators have set up BioPortal (see Section 7).

---

## 4. Common Ontologies in Clinical Research

#### 4.1 ICD-9 / ICD-10 (International Classification of Diseases)

ICD-9 and ICD-10 are the standard vocabularies for recording diagnoses and health conditions. They allow you to record diagnoses at varying levels of specificity:

- Broad categories (e.g., "Diabetes mellitus, Type 2" — E11)
- More specific diagnoses (e.g., E11.22 — "Type 2 diabetes mellitus with diabetic chronic kidney disease")

You can search by descriptive text or by the ICD code directly. ICD-10 is the current standard in most countries; ICD-9 remains available for historical or legacy data.

#### 4.2 RxNorm

RxNorm is the standard vocabulary for medications. It provides normalized names for drugs and allows you to search by:

- Brand name (e.g., "Tylenol")
- Active ingredient / generic name (e.g., "acetaminophen")
- Medication with dosage (e.g., "acetaminophen 500 mg oral tablet")

> **Important:** RxNorm tracks what medication was prescribed or administered, not the actual dose given to a specific patient. If you need to record a specific administered dose, that information should be captured in a separate numeric field.

#### 4.3 LOINC (Logical Observation Identifiers Names and Codes)

LOINC is the standard vocabulary for laboratory tests, clinical observations, and measurement panels. You can search for:

- Individual lab tests (e.g., "Creatinine [Mass/volume] in Serum or Plasma")
- Panels of related tests (e.g., "Creatinine kinase panel — Serum or Plasma")

> **Important:** LOINC identifies which lab test was performed — it does not record the result or the result value. The numeric result of a lab test should be recorded in a separate validated number field.

---

## 5. Common Questions

**Q: Can I type a free-text value into an ontology field instead of selecting from the lookup?**

**A:** Not on a data entry form or survey. Ontology fields require you to select a term from the lookup results there. If no appropriate term exists in the ontology, contact your project manager — they may be able to add a free-text fallback field or select a different ontology. Note that data imports (Data Import Tool or API) are **not** checked against the ontology, so imported free text is accepted as-is — check imported values carefully.

**Q: Why does my export show a code instead of the term name?**

**A:** REDCap stores the code. A raw export gives the code; choose an export with labels, or use a report, PDF or piping, to see the descriptive label.

**Q: The ontology field is not returning any results when I type. What should I do?**

**A:** First, try a different search term — a broader term, an alternate spelling, or the numeric code. If the field returns no results for any search, the issue is likely a connectivity problem with BioPortal. Contact your project manager or REDCap administrator.

**Q: Can I search ICD-10 by code instead of by the diagnosis name?**

**A:** Yes. Most ontologies, including ICD-10, RxNorm, and LOINC, support searching by code directly. Entering "E11" will return results related to Type 2 diabetes mellitus.

**Q: What is the difference between an ontology field and a standard validated text field?**

**A:** A standard validated text field checks that what you type matches a format (e.g., a date or a number). An ontology field replaces free typing entirely with a live search against an external controlled vocabulary — you select a pre-defined term rather than entering your own text.

**Q: The ontology lookup shows multiple very similar terms. How do I choose the right one?**

**A:** Select the term that most precisely matches the concept you are recording. For clinical data, prefer the most specific term that is supported by the source documentation. When in doubt, consult the protocol or a clinical team member — and use the field comment log ([RC-DE-08 — Field Comment Log](RC-DE-08_Field-Comment-Log.md)) to document your reasoning.

---

## 6. Common Mistakes & Gotchas

**Treating ontology fields like free-text fields.** You cannot type a final value into an ontology field — you must select from the dropdown results. If you type a complete term and press Tab or Enter without selecting from the dropdown, the field may remain empty.

**Assuming RxNorm captures dose information.** RxNorm records what medication was ordered or administered, not the administered dose for a specific patient. Dose values must be captured in a separate numeric field in the instrument.

**Assuming LOINC captures lab result values.** LOINC identifies the test performed, not the result. Lab result values (e.g., a creatinine level of 1.2 mg/dL) must be recorded in a separate field.

**Not checking the connectivity to BioPortal before data entry sessions.** Ontology fields depend on a live connection to an external server. If BioPortal is unreachable, the fields will not function. Verify connectivity early in a data entry session. Because it is the REDCap server that queries BioPortal, "restricted internet access" here means the server's network, not yours — if lookups fail for everyone, ask your REDCap administrator.

**Assuming imported data was validated.** Values loaded through a data import are not checked against the ontology. Review imported ontology fields for free text or invalid codes.

---

## 7. Administrator Configuration

Bio-medical ontology field lookup depends on two system-level requirements that must be configured by a REDCap administrator:

1. **Auto-Suggest for Biomedical Ontologies must be enabled** — This feature toggle is in the Control Center under System Configuration → Modules/Services Configuration (see **[RC-CC-06 — Control Center: Modules & Services Configuration](RC-CC-06_Control-Center-Modules-and-Services.md)**). When disabled, no ontology lookup is available in any project.
2. **A valid BioPortal API key must be entered** — The BioPortal integration requires an API key from [BioPortal](https://bioportal.bioontology.org/). There is **one system-wide token**, set by administrators in the same Modules/Services Configuration page (administrators can also enter it from the Online Designer). Individual users do not need their own token. Without a valid key, ontology lookups will fail even if the feature is enabled.
3. **Outbound network access to BioPortal** — The REDCap server must be able to make HTTP requests to `https://data.bioontology.org/`. Servers in restricted-network environments may need a firewall rule added. If the server is not allowed to make outbound connections at all, the ontology option is hidden in the Online Designer.

If ontology fields are not appearing in your instruments or the lookup returns no results, contact your REDCap administrator to verify all three requirements.

> **See also:** [RC-CC-06 — Control Center: Modules & Services Configuration](RC-CC-06_Control-Center-Modules-and-Services.md)

---

## 8. Related Articles

- [RC-DE-05 — Field Validations](RC-DE-05_Field-Validations.md) (standard format-checking validations that accompany or complement ontology fields)
- [RC-DE-02 — Basic Data Entry](RC-DE-02_Basic-Data-Entry.md) (foundational data entry skills)
- [RC-DE-08 — Field Comment Log](RC-DE-08_Field-Comment-Log.md) (how to document uncertainty when selecting an ontology term)
- [RC-CC-06 — Control Center: Modules & Services Configuration](RC-CC-06_Control-Center-Modules-and-Services.md) (system-level ontology enablement and BioPortal API key)
