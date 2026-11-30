

**Longitudinal Clinical Research Design Patterns**

| **Article ID** | [RC-LONG-03 — Longitudinal Clinical Research Design Patterns](RC-LONG-03_Longitudinal-Clinical-Research-Design-Patterns.md) |
|---|---|
| **Domain** | Longitudinal & Repeated Setup |
| **Applies To** | Longitudinal project types; requires Project Design and Setup rights |
| **Requires** | Any supported version |
| **Verified Against** | REDCap v17.6.5 (Standard) / v17.3.31 and v16.0.61 (LTS) — REDCap behaviour checked against source code; design advice not re-reviewed; pages not re-captured |
| **Prerequisite** | [RC-LONG-01 — Longitudinal Project Setup](RC-LONG-01_Longitudinal-Project-Setup.md); [RC-LONG-02 — Repeated Instruments & Events Setup](RC-LONG-02_Repeated-Instruments-and-Events-Setup.md) |
| **Version** | 1.2 |
| **Last Updated** | 2026-11 |
| **Author** | [See KB-SOURCE-ATTESTATION.md](KB-SOURCE-ATTESTATION.md) |
| **Related Topics** | [RC-LONG-01 — Longitudinal Project Setup](RC-LONG-01_Longitudinal-Project-Setup.md); [RC-LONG-02 — Repeated Instruments & Events Setup](RC-LONG-02_Repeated-Instruments-and-Events-Setup.md); [RC-BL-05 — Branching Logic in Longitudinal Projects](RC-BL-05_Branching-Logic-in-Longitudinal-Projects.md); [RC-CALC-02 — Calculated Fields](RC-CALC-02_Calculated-Fields.md); [RC-RAND-02 — Randomization Setup](RC-RAND-02_Randomization-Setup.md); [RC-AT-06 — Autofill Action Tags](RC-AT-06_Action-Tags-Autofill.md); [RC-SURV-04 — Survey Link Types & Access Methods](RC-SURV-04_Survey-Link-Types-and-Access-Methods.md) |
| **Synonyms** | best practices for longitudinal clinical trial design in redcap; standard event architecture for a cohort study; how should i structure events for a clinical trial; design patterns for screening through follow-up; reuse the same instrument across multiple events; call log and adjudication instrument patterns; scoring instrument separate from raw responses; gcp source document checklist setup; annual survey of the same respondents every year; repeat survey wave design with one event per year; new respondents land in the wrong year event |

---

## 1. Overview

This article documents design patterns observed in complex longitudinal clinical research projects — multi-event studies with validated instruments, medical record abstraction, care coordination tracking, and regulatory data management requirements. The patterns here extend the foundational setup covered in [RC-LONG-01 — Longitudinal Project Setup](RC-LONG-01_Longitudinal-Project-Setup.md) and [RC-LONG-02 — Repeated Instruments & Events Setup](RC-LONG-02_Repeated-Instruments-and-Events-Setup.md) and focus on recurring architectural decisions that arise when REDCap supports a full research protocol lifecycle.

These patterns are drawn from real projects and reflect tested design choices. Each pattern includes the problem it solves, how it is implemented, and the trade-offs involved.

---

## 2. Key Concepts & Definitions

**Validated Instrument**

A standardized assessment tool (e.g., a quality-of-life questionnaire, a cognitive screen) with fixed items, response scales, and scoring algorithms. In REDCap, this is typically one instrument (form) whose field names and structure must remain stable to preserve scoring integrity.

**Event Architecture**

The full sequence of events defined in a longitudinal project, representing the study timeline from screening through completion or discontinuation. The event architecture determines which instruments are collected at which time points and in what order.

**Instrument Reuse**

Assigning the same instrument to more than one event. REDCap stores a separate set of values for each event, so participants can have different responses at each time point even though the fields are identical.

**Call Log**

A repeating instrument used to track outreach attempts within a contact window. Each attempt (phone call, email, voicemail) is one instance of the repeating instrument.

**Adjudication Instrument**

A dedicated instrument used to review, confirm, or override data quality decisions — typically completed by a separate staff role after initial data entry.

**Source Document Checklist**

An instrument used to confirm that required paper or electronic source documents have been received, verified, and filed. Common in GCP-regulated studies.

**Scoring Instrument**

A standalone instrument containing only calculated fields that derive scores from responses entered in a separate assessment instrument. Separates raw item responses from computed outputs.

---

## 3. Standard Clinical Trial Event Architecture

### 3.1 The Pattern

Complex longitudinal studies typically follow a progression of distinct workflow phases. A well-tested event structure for a prospective cohort or interventional study looks like this:

| Event | Purpose |
|---|---|
| Screening | Assess eligibility; document inclusion/exclusion criteria |
| Enrollment | Obtain consent; assign participant to study |
| Baseline | Collect pre-intervention assessments and demographics |
| [Intervention/Visit events] | Collect data at defined follow-up intervals |
| Medical Abstraction | Capture clinical data from medical records |
| [N-month Follow-up] | Collect post-intervention outcomes |
| Readmission Review | Track unplanned healthcare encounters |
| Discontinuation | Document early withdrawal or loss to follow-up |

This structure separates workflow phases cleanly. Each event has a defined role and a distinct set of instruments. Instruments are not duplicated across events unnecessarily — the same instrument is reused where the same data needs to be collected at multiple time points (see Section 4).

### 3.2 Why Event Naming and Ordering Matter

Events are displayed in the order they appear on the Define My Events page, and this order controls the record status dashboard layout. Define events in chronological order so the dashboard reads left-to-right as a timeline.

The unique event name is generated from the event label and cannot be manually changed through the UI after creation. Choose event labels carefully before adding records — renaming an event label changes its unique event name, which breaks any branching logic or piping that references it. See [RC-LONG-01 — Longitudinal Project Setup](RC-LONG-01_Longitudinal-Project-Setup.md) Section 2 for the naming algorithm.

### 3.3 Interview Bookend Instruments

For studies that conduct structured interviews at multiple visits, a pair of lightweight instruments — an **Interview Start** and an **Interview End** — can be placed at the beginning and end of the interview instrument sequence for each event. Staff complete the Start instrument when the session begins and the End instrument when it concludes.

These bookends capture: interview date and start/end times; the interviewing staff member; and any session-level notes or interruptions. This creates a natural workflow wrapper around the substantive instruments in the event, provides an independent completion signal that QC checks can verify, and captures session timing data without embedding it inside any individual validated instrument.

The pattern adds two instruments per event but keeps session metadata cleanly separated from research data. It is most useful when interview duration is tracked for protocol adherence, when multiple staff members may conduct interviews at different events, or when a QC workflow needs a clear "session completed" trigger.

### 3.4 Screening and Eligibility Exception Instruments

Projects with multi-step screening workflows often benefit from separating the primary eligibility check from protocol exceptions:

- **Screening Form** — the main inclusion/exclusion checklist. Fields are structured to gate progression (e.g., all inclusion criteria = "Yes" and all exclusions = "No" to proceed).
- **Eligibility Exception Instrument** — a separate form for documenting cases where a participant was enrolled despite not fully meeting standard criteria (e.g., a medically justified exception approved by a coordinating center). This form is completed only when an exception applies, preventing exception fields from cluttering the main screening form.

Branching logic on the eligibility exception instrument should be set to show only when a flag on the screening form indicates an exception was granted.

### 3.5 Discontinuation Event

A dedicated Discontinuation event (placed last in the event sequence) provides a structured place to record why a participant left the study early. Common fields include:

- Reason for discontinuation (dropdown: withdrew consent, lost to follow-up, deceased, physician decision, other)
- Date of discontinuation
- Date of last contact
- Whether any final data collection was completed

Placing this in its own event (rather than in a miscellaneous field on a visit form) makes it easy to filter for discontinued records in reports and exports, and avoids contaminating follow-up data with withdrawal metadata.

---

## 4. Reusing Validated Instruments Across Events

### 4.1 The Pattern

The same instrument can be assigned to multiple events. REDCap stores a separate, independent set of values for each event, so assigning an instrument to Baseline and to a 6-Month Follow-up event creates two separate data collection instances with no shared storage.

This is correct behavior by design. It means you do not need to create `phq_baseline` and `phq_followup` as separate instruments — a single `physician_health_questionnaire` instrument assigned to both events is cleaner and easier to maintain.

### 4.2 When to Reuse

Reuse an instrument across events when:
- The fields, labels, and response options are **identical** at each time point
- The intent is to measure the **same construct** at multiple time points for longitudinal comparison
- The instrument represents a **validated scale** whose field structure must not change

Do **not** reuse an instrument across events when:
- The time points require meaningfully different fields or response options
- The instrument needs to capture context-specific data that differs per visit (create a separate event-specific instrument instead)

### 4.3 Instrument-Event Mapping

Assign instruments to events via Project Setup → Define My Events → Designate Instruments for My Events. Any instrument can be assigned to any subset of events. There is no limit on how many events can share the same instrument.

When a validated instrument is reused across events, keep these conventions:
- Do not rename the instrument between events — it is the same instrument
- Do not add or remove fields between time points in production — scoring algorithms depend on field consistency
- Use branching logic at the event level (e.g., `[event-name] = 'baseline_arm_1'`) only when a question is genuinely applicable to one time point only

### 4.4 Cross-Event Calculated Fields

When the same instrument appears at multiple events, calculated fields in later events can reference earlier event values using the `[event_name][field_name]` syntax. This enables change-score calculations:

```
[baseline_arm_1][phq_total] - [6_month_followup_arm_1][phq_total]
```

See [RC-BL-05 — Branching Logic — Longitudinal Projects](RC-BL-05_Branching-Logic-in-Longitudinal-Projects.md) for the full syntax rules for cross-event references, and [RC-CALC-02 — Calculated Fields](RC-CALC-02_Calculated-Fields.md) for calculated field behavior.

---

## 5. Contact Log as a Repeating Instrument

### 5.1 The Problem

Follow-up data collection in clinical research rarely happens in a single contact. Staff may make multiple phone calls, leave voicemails, send letters, or reach out via proxy before completing an interview or confirming a participant's status. Tracking these attempts is required for protocol adherence documentation, but embedding attempt fields directly on the follow-up instrument creates a messy and fixed-count structure.

### 5.2 The Pattern

Create a lightweight standalone repeating instrument — a **call log** — and assign it to the relevant follow-up event. Each contact attempt is one instance of the repeating instrument. Staff create a new instance for each outreach attempt and record:

- Date and time of attempt
- Contact method (phone, letter, email, proxy contact)
- Outcome (reached participant, left voicemail, no answer, wrong number, deceased)
- Staff initials or username
- Notes

The actual follow-up assessment lives on a separate, non-repeating instrument in the same event. The call log and the interview instrument are distinct — one tracks attempts, the other captures research data.

### 5.3 Setup

1. Create the call log instrument with the fields above.
2. Assign it to the follow-up event(s) where it applies.
3. Go to Project Setup → Repeating Instruments and Events → enable the call log instrument as a repeating instrument within that event.
4. Set a custom form label that pipes the date and outcome so instances are identifiable on the record dashboard (e.g., `[contact_date] — [contact_outcome]`).

See [RC-LONG-02 — Repeated Instruments & Events Setup](RC-LONG-02_Repeated-Instruments-and-Events-Setup.md) Section 6 for repeating instrument setup details and [RC-LONG-02 — Repeated Instruments & Events Setup](RC-LONG-02_Repeated-Instruments-and-Events-Setup.md) Section 3 for guidance on using a repeating instrument (rather than a repeating event) when only one instrument within an event needs to repeat.

### 5.4 Why Not a Repeating Event?

A repeating event would repeat all instruments in the event together — including the follow-up assessment instrument. That is not the goal here: you want unlimited contact attempts tracked independently, while the assessment itself is completed once (when contact succeeds). A single repeating instrument within a non-repeating event achieves exactly this.

---

## 6. Adjudication Instruments

### 6.1 The Pattern

Some data collection workflows require a second-stage review of entered data — for example, confirming a clinical endpoint, adjudicating whether an event meets protocol-defined criteria, or reconciling discrepancies between data sources. An **adjudication instrument** handles this review as a separate, role-restricted form.

### 6.2 Structure

A typical adjudication instrument contains:

- Read-only or piped display of the original data being reviewed (using piping or @CALCTEXT to pull in key values from the primary instrument)
- A decision field: adjudicator's ruling (dropdown or radio: confirmed, not confirmed, needs further review)
- Date of adjudication
- Adjudicator identity (staff field or @USERNAME)
- Notes field for rationale

The adjudication instrument is assigned to the same event as the primary data instrument. User rights can restrict which users see the adjudication instrument (via instrument-level user access settings), keeping it accessible only to authorized staff.

### 6.3 Data Separation

Keeping adjudication on its own instrument rather than appending adjudication fields to the primary instrument avoids mixing raw data entry with reviewed conclusions. This matters for:

- Data exports (analysts can query adjudicated status without parsing primary fields)
- Audit clarity (the primary instrument's completion status reflects data entry, not adjudication)
- Role separation (data entry staff and adjudicators may be different people)

---

## 7. Source Document Checklist Instruments

### 7.1 The Pattern

In GCP-regulated or sponsor-monitored studies, staff must verify that required source documents (consent forms, medical records, lab results, signed paper forms) have been received and are on file. Rather than embedding checklist fields across multiple instruments, a dedicated **source document checklist instrument** centralizes this tracking.

### 7.2 Structure

A source document checklist instrument typically contains:

- One checkbox or yes/no field per required document type (e.g., "Signed consent form received", "Hospital discharge summary obtained")
- Date fields for when each document was received or verified
- A notes field for exceptions or pending items
- A staff-verified-by field (@USERNAME or text)

Multiple checklists may exist for different phases: one for consent and baseline documents, one for medical record abstraction documents. Each is its own instrument assigned to the appropriate event.

### 7.3 Why a Separate Instrument

- Source document tracking is operational, not scientific — it should not appear in data exports used for analysis
- Instrument-level completion status (complete/incomplete) provides a clear monitoring signal independent of the scientific data
- A monitor or coordinator can review checklist completion on the record status dashboard without opening the primary data forms

---

## 8. Separate Scoring Instruments

### 8.1 The Pattern

Validated multi-item instruments (e.g., SF-12, PHQ-9, ESAS) involve complex scoring algorithms that produce summary scores (subscales, total scores, component summaries). These scores can be computed as calculated fields directly on the assessment instrument — or they can be placed in a **dedicated scoring instrument**.

A dedicated scoring instrument contains only calculated fields. No data entry happens there. It is assigned to the same events as the assessment it scores.

### 8.2 When to Separate Scores

| Approach | When to use |
|---|---|
| **Scores on the assessment instrument** | Simple instruments; scores are few and immediately useful to data entry staff during the session |
| **Separate scoring instrument** | Complex scoring with many intermediate calculations; scoring logic may be updated independently of item text; analysts need a clean scores-only export slice |

### 8.3 Benefits of Separation

- **Maintainability** — if the scoring algorithm needs revision (e.g., a missing-item imputation rule changes), only the scoring instrument's calculated fields need updating; the item instrument is untouched
- **Export clarity** — a separate instrument gives analysts a single export target for all computed scores without having to filter out raw items
- **Data entry clarity** — staff completing the assessment see only items to fill in; scoring fields do not clutter the form
- **Completion status** — the scoring instrument has its own completion status, set only when someone saves that form, so it does not interfere with the assessment instrument's completion status

### 8.4 Implementation Notes

Calculated fields in the scoring instrument reference fields on the assessment instrument using standard bracket notation. In a longitudinal project, since both instruments are in the same event, no cross-event reference syntax is needed — `[phq9_item1]` resolves to the current event's value automatically.

If the scoring instrument is assigned to multiple events (the same events as the assessment), calculations for each event automatically resolve to that event's item values. No per-event adjustments to the formula are needed.

---

## 9. Adverse Event Log as a Repeating Instrument

### 9.1 The Problem

Interventional studies must track adverse events (AEs) throughout the study period. Each event is discrete — it has its own onset date, severity grade, relationship to study treatment, and outcome. The number of AEs per participant is unpredictable. Embedding fixed AE fields directly on a visit instrument (e.g., `ae1_date`, `ae2_date`, `ae3_date`) caps the number that can be recorded, creates mostly-blank data, and makes reporting queries awkward.

### 9.2 The Pattern

Create a dedicated **adverse event log** instrument and configure it as a repeating instrument within each follow-up event. Each AE is one instance. Staff open a new instance for each event to report.

A typical AE log instrument contains:

- Onset date (date field, `date_mdy`)
- Brief description (text field)
- Severity grade (radio: Mild / Moderate / Severe / Life-threatening)
- Relationship to study (radio: Unrelated / Unlikely / Possible / Probable / Definite)
- SAE criteria checklist (checkbox: Hospitalization / Prolonged hospitalization / Permanent disability / Life-threatening / Death) — **display conditionally**, only when severity is Severe or Life-threatening
- Outcome (radio: Resolved / Resolving / Ongoing / Fatal / Unknown)
- Date resolved (date field) — display conditionally when outcome = Resolved
- SAE report submitted to sponsor (yes/no) — display conditionally when SAE criteria are met or severity is Life-threatening
- Date report submitted (date field) — display conditionally when report submitted = Yes
- Action taken (notes field)

Set a custom form label that pipes the onset date and a short description (e.g., `[ae_date] — [ae_description]`) so each instance is identifiable on the record status dashboard.

### 9.3 Severity-Gated Branching Logic

The SAE criteria checklist and regulatory reporting fields should only appear when the event meets the threshold for serious classification. Branching logic on those fields follows this pattern:

```
[ae_severity] = '3' or [ae_severity] = '4'
```

Where `'3'` = Severe and `'4'` = Life-threatening. This keeps the form clean for routine AEs while surfacing the full SAE workflow only when required.

The resolution date field should appear only when the outcome indicates resolution:

```
[ae_outcome] = '1'
```

The reporting date field should appear only after the staff have confirmed a report was submitted:

```
[ae_report_submitted] = '1'
```

### 9.4 Assignment to Events

Assign the AE log instrument to every event where adverse events should be captured (typically Baseline through End of Study). Do not assign it to Screening — eligibility assessments occur before the participant is enrolled and exposed to study treatment.

Both arms in a two-arm study should have the AE log assigned to the same corresponding events. Since the instrument is shared across arms, no duplication is needed.

### 9.5 Why Not a Fixed Set of Fields?

| Approach | Limitation |
|---|---|
| Fixed fields (`ae1_date`, `ae2_date` …) | Hard cap on recordable events; sparse data; awkward to query |
| Repeating event | Repeats all instruments in the event together — visit assessments would also repeat, which is not the intent |
| **Repeating instrument (AE log only)** | Unlimited instances; clean data structure; AE log repeats independently of other visit instruments |

---

## 10. Proxy Assessment Instruments

### 10.1 The Problem

Some validated instruments have a proxy version — designed to be completed by a caregiver, surrogate, or staff observer when the participant cannot self-report (e.g., due to cognitive impairment, illness severity, or inability to communicate). Managing both versions in the same project requires a deliberate design choice about when each version is applicable and how the switch is triggered.

### 10.2 The Pattern

Create the proxy version as a **separate instrument** alongside the self-report version. Assign both to the same event(s) where the assessment occurs. Use a screener field — typically a capacity or eligibility assessment completed earlier in the event — to gate which version is displayed, via branching logic on the first field of each instrument, or via instrument-level user rights restrictions.

**Key design decisions:**

- **Baseline vs. follow-up applicability.** Proxy assessment is often not applicable at baseline (where eligibility criteria may require self-report capacity) but becomes applicable at follow-up visits if cognitive or functional status declines. Assign the proxy instrument only to the events where it is protocol-permitted, rather than to all events.
- **Switching criterion.** Identify the field that determines which version is used — a cognitive screener score, a staff judgment field, or a participant capacity flag — and reference it in branching logic on both instruments so only one is active per record per event.
- **Naming convention.** Distinguish the proxy instrument clearly in both its instrument name and field prefixes (e.g., `eq5d5l` for self-report vs. `eq5d5l_proxy` for caregiver-reported). This prevents confusion in exports and makes the data structure self-documenting.
- **Data model clarity.** Keep self-report and proxy fields entirely separate — do not merge them into one instrument with a "who completed this?" flag. Separate instruments produce separate completion statuses, which is important for protocol adherence tracking, and they produce separate export rows that are easier to analyse.

---

## 11. Multi-Arm Parallel-Group Study Design

### 11.1 The Pattern

Parallel-group studies (e.g., randomized controlled trials with a control arm and one or more intervention arms) are supported in REDCap by creating multiple arms with **identical event sequences**. Each arm represents one group in the study; each participant is assigned to exactly one arm at enrollment.

A two-arm RCT with arms "Control" and "Intervention" might define the following events under each arm:

| Event | Day Offset | Notes |
|---|---|---|
| Screening | 0 | Eligibility assessment |
| Baseline | 7 | Pre-intervention assessments |
| 3 Month | 90 | First follow-up |
| 6 Month | 180 | Second follow-up |
| 9 Month | 270 | Third follow-up |
| End of Study | 365 | Final assessments and study completion |

This sequence is created twice — once under Arm 1 (Control) and once under Arm 2 (Intervention). REDCap generates unique event names for each: `screening_arm_1`, `screening_arm_2`, `3_month_arm_1`, `3_month_arm_2`, and so on.

### 11.2 Instrument Assignment

Assign the same instruments to the corresponding events in both arms. Since REDCap stores data separately per event (including per-arm event), no duplication of instruments is needed:

- The same Screening instrument is assigned to both `screening_arm_1` and `screening_arm_2`
- The same PHQ-9 is assigned to all follow-up events in both arms
- The same AE log repeating instrument is assigned to all post-enrollment events in both arms

This mirrors the study protocol: both groups complete the same assessments at the same time points.

### 11.3 Branching Logic and Event References

Branching logic checks where it is running with smart variables: `[arm-number]` returns the current arm and `[event-name]` the current event's unique (arm-qualified) name. If a field on the End of Study instrument should only display for participants in the intervention arm, check the arm:

```
[arm-number] = '2'
```

To target one event, compare `[event-name]` with the arm-qualified unique event name. Logic that applies to the same event in both arms uses `or`:

```
[event-name] = 'end_of_study_arm_1' or [event-name] = 'end_of_study_arm_2'
```

In practice, most instruments in a parallel-group study do not require arm-specific branching logic — both groups complete identical assessments. Reserve event-qualified branching for fields that genuinely differ by group.

### 11.4 Arm Assignment

A record's arm is set when the record is created: staff choose the arm when adding the record (or import its data into that arm's events). There is no field that assigns an arm, and there is no feature to move a record to another arm — you re-enter its data in the new arm and delete it from the old one (see Section 16). The REDCap Randomization module (see [RC-RAND-02 — Randomization Setup Guide](RC-RAND-02_Randomization-Setup.md)) does not place a record in an arm either: it writes the allocation to the randomization field, and the record must already exist in the arm where that field is collected. Plan how staff will create the record in the allocated arm, or keep a single arm and use the randomization field for group-specific logic.

### 11.5 Record Status Dashboard

In a multi-arm project, the record status dashboard shows one arm at a time, with a tab for each arm; each tab lists that arm's records and events. For arms with many events this still produces a wide grid. Consider using short custom event labels and grouping related events to keep the dashboard readable.

---

## 12. Cross-Event Carry-Forward for a Repeating Instrument

### 12.1 The Problem

A repeating medication list collected at every visit requires staff to re-enter the same medications visit after visit unless the prior visit's data is brought forward automatically. REDCap does not have a built-in "copy repeating instances from last event" feature, but the combination of `@IF`, `@DEFAULT`, `[current-instance]`, `[previous-event-name]`, and instance qualifiers can replicate this behaviour.

### 12.2 The Pattern

Place a `@IF` + `@DEFAULT` expression in the **Field Annotation** column of every field on the repeating instrument. The expression checks the current instance number, looks up the matching instance from the previous event, and pre-fills the field if that prior instance had data. If it did not, the field opens blank.

For a medication name field, the annotation for a list that supports up to N instances looks like this (shown here truncated to 3 instances for readability):

```
@IF([current-instance]=1 AND [previous-event-name][med_name][1]<>'',
  @DEFAULT='[previous-event-name][med_name][1]',
  @IF([current-instance]=2 AND [previous-event-name][med_name][2]<>'',
    @DEFAULT='[previous-event-name][med_name][2]',
    @IF([current-instance]=3 AND [previous-event-name][med_name][3]<>'',
      @DEFAULT='[previous-event-name][med_name][3]',
      @DEFAULT='')))
```

Extend the nesting as far as the maximum number of instances the project needs to support.

#### Smart variables used

| Smart Variable | What it resolves to |
|---|---|
| `[current-instance]` | The instance number of the repeating instrument currently open |
| `[previous-event-name]` | Used as a prefix on a field: the closest earlier event in the event list where that field's instrument is designated |
| `[field][N]` | The value of `field` from the Nth instance of a repeating instrument (at the referenced event) |

### 12.3 Design Details

**The `<> ''` guard** — The condition `[previous-event-name][med_name][N] <> ''` ensures a field is only pre-filled from a prior instance that actually had data; otherwise the expression falls through to the final fallback. `@DEFAULT` never creates instances: it only fills a field when staff open a new instance. Staff add each instance themselves, and instance N opens pre-filled from instance N of the previous event.

**Defaulting "ongoing" to Yes** — For a field that tracks whether the participant is still taking the medication, the final fallback (when there is no matching prior instance) can default to `@DEFAULT='1'` (Yes/ongoing) rather than blank. This is appropriate for a medication list because any medication that appears at this visit is presumed ongoing unless the staff explicitly changes it.

**Intentionally excluding certain fields** — The end-date field (`med_end_date`) should not carry forward. A discontinuation date from a prior visit is historical; at the current visit, the field should open blank so staff actively record a new end date only if the medication has since been stopped. Omit the `@IF`/`@DEFAULT` annotation entirely from fields that should never carry forward.

**`[previous-event-name]` resolves structurally, not by completion** — As a field prefix, the smart variable points to the closest earlier event in the event list where the field's instrument is designated, regardless of whether data was collected at that event. The lookup follows the whole event list, not just the record's arm. If a participant skipped the 3-month visit, the 6-month carry-forward still looks to the 3-month event — and finds nothing there. Consider whether skipped visits are expected and whether the carry-forward behavior is still acceptable when they occur.

### 12.4 The Workflow This Creates

At a follow-up visit, the coordinator adds one instance per medication recorded at the previous visit; each new instance opens pre-filled from the matching prior instance. The coordinator reviews each instance, updates the dose or frequency if anything changed, marks discontinued medications as ended (which triggers the end-date field via branching logic), and adds new medications as fresh instances. Data entry becomes a review-and-update task rather than a full re-entry task.

### 12.5 Caveats

- This pattern applies only when the instrument is a **repeating instrument within a non-repeating event**. It does not work across repeating events.
- The maximum instance count supported is equal to the nesting depth you build into the `@IF` chain. A medication list designed for up to 10 concurrent medications requires 10 nested `@IF` conditions per field.
- The annotations for each field are identical in structure — only the field name changes. Build the annotation for one field, verify it, then replicate it across all carry-forward fields, substituting the field name.

---

## 13. HTML Summary Panels in Descriptive Fields

### 13.1 The Pattern

A `descriptive` field type in REDCap renders its `Field Label` content as HTML. This means you can use a descriptive field as a **styled data review panel** — placing a table of key study data pulled from earlier events directly at the top of a late-stage form. Staff see the participant's full history before they start entering data, without navigating away from the form.

A typical summary panel includes:

- Demographic and contact information piped from the baseline event
- A table of longitudinal outcome scores (one row per follow-up event)
- Colour-coded rows for threshold flags or milestones
- A brief note reminding staff to review before proceeding

### 13.2 HTML in Descriptive Fields

REDCap renders HTML markup in the `Field Label` of descriptive field types. The following are supported:

- **Structural tags**: `<div>`, `<table>`, `<tr>`, `<td>`, `<th>`, `<br>`, `<span>`
- **Inline CSS**: `style="..."` attributes on any element — including colours, padding, font sizes, borders, border-radius, and CSS gradients
- **Text formatting**: `<b>`, `<i>`, `<em>`, `<strong>`
- **`<style>` blocks** in the label, for classes used within that label

The following are **not** supported or should be avoided:

- External stylesheets (`<link>`)
- `<script>` tags — REDCap strips these for security
- `<small>` — REDCap removes the tag but keeps the text; use `style="font-size:..."` instead
- Relying on REDCap's own CSS classes — they can change between versions; inline styles are the most predictable

Piping syntax within HTML works normally. `[event_name][field_name:modifier]` references inside an HTML attribute or tag body resolve exactly as they would in plain text.

Test descriptive field HTML in both data entry mode and survey mode. Survey mode may strip certain styling for accessibility reasons.

### 13.3 Arm-Agnostic Piping

In a two-arm longitudinal project, a field from the baseline event exists in two namespaces: `[baseline_arm_1][field]` and `[baseline_arm_2][field]`. A given participant has data in exactly one of these — the arm they were enrolled in. The other resolves to blank.

Rather than building one descriptive field per arm with arm-specific branching logic, the two references can be **concatenated** in a single field:

```
[baseline_arm_1][field:hideunderscore][baseline_arm_2][field:hideunderscore]
```

For any given participant, one reference resolves to the field value and the other resolves to empty string (suppressed by `:hideunderscore`). The result is always the value, regardless of which arm the participant is in. This technique avoids duplicating the descriptive field or adding instrument-level branching.

The `:hideunderscore` modifier is essential here. Without it, the blank arm's reference renders as `______`, making the output appear as `value______` or `______value`.

This technique works for any element of the panel that must be arm-agnostic: demographic fields, baseline scores, any event-level variable that exists under both arms.

### 13.4 Cross-Event Score Trajectories

A summary table showing all follow-up events in rows and outcome scores in columns is built by piping each event-specific value into the corresponding table cell:

```html
<tr>
  <td>Baseline</td>
  <td>[baseline_arm_1][score_total:hideunderscore][baseline_arm_2][score_total:hideunderscore]</td>
  <td>[baseline_arm_1][score_category:hideunderscore][baseline_arm_2][score_category:hideunderscore]</td>
</tr>
<tr>
  <td>3 Month</td>
  <td>[3_month_arm_1][score_total:hideunderscore][3_month_arm_2][score_total:hideunderscore]</td>
  <td>[3_month_arm_1][score_category:hideunderscore][3_month_arm_2][score_category:hideunderscore]</td>
</tr>
```

If a visit has not yet been completed, the cell displays as empty. This is expected and informative — staff can see at a glance which visits have data.

### 13.5 Practical Considerations

- **Display only** — descriptive fields are never exported. The HTML panel is purely a review aid for data entry staff; it does not appear in data exports or reports.
- **Data dictionary editing** — a descriptive field with hundreds of characters of HTML makes manual DD editing impractical. Use the Online Designer or a template-based approach when building these fields.
- **Piping resolves at form load** — the values shown in the summary panel reflect whatever was saved at the referenced events at the time the form is opened. If a prior event is edited after the End of Study form is opened and saved, the panel will reflect the updated values on the next load.
- **Keep the HTML simple and self-contained** — inline styles, a single `<div>` wrapper, and `<table>` are the most reliable elements. Avoid deeply nested CSS that is hard to maintain.

---

## 14. Quality Control Checklist Instruments

### 14.1 The Pattern

In coordinated or monitored studies, a dedicated **Quality Control Checklist** instrument — completed by coordinating centre staff for each record at each event — is an effective way to enforce data quality standards systematically rather than relying on ad-hoc review.

### 14.2 Structure: Paired Pass/Fail Fields

The most useful QC checklist design uses a consistent paired-field pattern throughout:

1. A Yes/No or radio question for the QC item (e.g., "Consent form uploaded to file repository?")
2. A notes field immediately following, visible **only on failure** via branching logic (e.g., the notes field shows only when the Yes/No answer is "No")

This pattern can be applied across all QC domains: consent documentation completeness, data entry timeliness, questionnaire completion, source document receipt, protocol visit windows, and safety event reporting.

**Benefits:**
- The form is uncluttered for passing items — notes fields are hidden until needed
- Deficiency documentation is captured precisely where it applies
- Any QC field can be used in a report filter to identify records with open issues
- The instrument's overall completion status provides a clean monitoring signal on the record status dashboard

### 14.3 Event-Specific Items in a Shared Form

A single QC checklist instrument can serve multiple events by using `[event-name]` branching to show or hide items that apply only to specific time points — for example, a baseline consent verification section that appears only at the baseline event, or a final status field that appears only at the last follow-up. This reduces the number of instruments to maintain while keeping each event's checklist focused.

### 14.4 When to Split Into Multiple Instruments

For large studies a single QC checklist can exceed 100 fields. Consider splitting by domain (e.g., Consent QC, Interview QC, Medical Records QC) as separate instruments all assigned to the same event. This also allows different team members to own and complete their respective sections independently.

### 14.5 Design Timing

Design the QC checklist before data collection begins. The instrument effectively codifies the study operations manual in REDCap. Retrofitting QC structure onto an ongoing project is considerably harder and leaves early records without systematic checks.

---

## 15. Recurring Survey of the Same Respondents (Annual Waves)

### 15.1 The Problem

Some projects survey the same respondents again and again: an annual survey of member organizations, a yearly staff questionnaire, a cohort followed up each year by survey only. Each wave has to be kept separately so it can be compared over time, returning respondents shouldn't retype answers that haven't changed, and new respondents still join in later waves. A longitudinal project with one event per wave handles this well, but two built-in behaviours catch designers out: the public survey link always opens the **first** event, and `[previous-event-name]` carry-forward accepts old values without anyone checking them.

### 15.2 The Pattern

- **One event per wave**, with every survey instrument assigned to every wave event. Name the events by wave from the start (`2025`, `2026`). The unique event name is generated from the label, and renaming an event later regenerates it (see Section 17).
- **One record per respondent**, kept across all waves.
- **A stored wave identifier on every response.** Don't rely on the event alone to say which wave an answer belongs to (see 15.3).
- **Carry forward stable answers only.** Use `@DEFAULT='[previous-event-name][field]'` for answers that rarely change, and show changing values in the field note instead (see 15.5).

### 15.3 Store the Wave Explicitly

The **public survey link** always opens the first instrument in the **first event** (in a multi-arm project, each arm has its own public link to its first event; see [RC-SURV-04 — Survey Link Types & Access Methods](RC-SURV-04_Survey-Link-Types-and-Access-Methods.md)). A respondent who joins in the third wave through the public link therefore lands in the first wave's event, next to other respondents' first-wave answers. If the analysis treats "event = wave", that respondent's data is filed under the wrong year without any sign of it.

Capture the wave as data on the first instrument of every wave:

| Field | Setup | Purpose |
|---|---|---|
| `wave_date` | Text, date validation, `@TODAY @HIDDEN-SURVEY @READONLY` | Records when the response was started |
| `wave` | Text, `@CALCTEXT(year([wave_date]))` and `@HIDDEN-SURVEY`, or a hidden dropdown the team sets | The wave label used in analysis |

If a wave runs across a calendar year boundary, map dates to waves in analysis rather than using the calendar year. Analyse and report by `wave`, never by event.

### 15.4 Getting Respondents Into the Right Event

| Respondent | Route |
|---|---|
| Returning, known email | Send the invitation from the **Participant List** of the current wave's event, or use an Alert or Automated Survey Invitation that pipes the wave's survey link |
| New, joining in a later wave | Either accept that the public link files them in the first event (safe once the wave is stored as data, 15.3), or make the first event a short **Registration** event that isn't a wave and route people from there to the current wave's survey with an Alert or the Survey Queue |

The Registration approach keeps every wave's data in its own event, at the cost of one more step for respondents. Settle on the route before the first wave goes out, because moving existing responses between events later is manual work.

### 15.5 What to Carry Forward

| Kind of answer | Examples | Carry forward? |
|---|---|---|
| Stable identity and profile | Organization name, country, contact | Yes, `@DEFAULT='[previous-event-name][field]'` |
| Policies and models that change occasionally | Funding model, support model, settings | Yes, but say in the instructions that pre-filled answers need checking |
| Counts, measurements, current status | Active users, staff numbers, salaries, version in use | **No.** Pipe the previous value into the field note: `Last year you reported: [previous-event-name][field]` |

Pre-filled numbers that are expected to change get resubmitted unchanged, and the trend data then looks flatter than reality. See [RC-AT-06 — Autofill Action Tags](RC-AT-06_Action-Tags-Autofill.md) Section 4.5. `[previous-event-name]` resolves to the previous event in the event list, not the previous wave the respondent answered (Section 12.3). A respondent who skipped a wave gets no carry-forward.

### 15.6 Planning for Future Waves

- Create the next wave's event before its invitations go out. In production, adding events may need an administrator, depending on the instance's settings.
- To show something other than the event name on the Record Status Dashboard, such as the response date, use a **Custom Event Label** that pipes a field (see [RC-LONG-01 — Longitudinal Project Setup](RC-LONG-01_Longitudinal-Project-Setup.md)). It changes the display without changing the unique event name.
- Survey timestamps per event are already stored and can be exported with the records. Don't build extra fields to copy them unless you need them in logic.

---

## 16. Common Questions

**Q: Can I assign an instrument to every event in a project?**

**A:** Yes. There is no limit on how many events share an instrument. If an instrument is relevant at every time point (e.g., a vital signs form), assign it to all events.

**Q: In our annual survey, why are some of this year's responses showing up in last year's event?**

**A:** Those respondents most likely came in through the public survey link, which always opens the first event. Store the wave as data on each response and analyse by that field, or route new respondents through a registration event (see Section 15).

**Q: Does reusing an instrument across events mean the data is shared?**

**A:** No. REDCap stores a separate, independent set of values for each event. Data entered at Baseline does not appear at 6-Month Follow-up, even if the same instrument is used. Each event has its own complete copy of the instrument's data.

**Q: Can a repeating call log instrument coexist with non-repeating instruments in the same event?**

**A:** Yes. Within a longitudinal event, you can configure individual instruments to repeat independently of others. Only the instruments explicitly designated as repeating in Project Setup → Repeating Instruments and Events will repeat; others in the same event remain non-repeating. The two cannot be mixed within a *repeating event* (where the whole event repeats), but a single instrument repeating within a non-repeating event is fully supported.

**Q: Should the adjudication instrument be a survey?**

**A:** Typically no. Adjudication is an internal staff workflow, not a participant-facing task. Keep it as a standard data entry instrument with appropriate user rights restrictions.

**Q: Can calculated fields in a scoring instrument reference items from another event?**

**A:** Yes, using the `[event_name][field_name]` syntax. This is useful for change-score calculations. See [RC-BL-05 — Branching Logic — Longitudinal Projects](RC-BL-05_Branching-Logic-in-Longitudinal-Projects.md) for cross-event reference syntax.

**Q: What is the best way to restrict who can see the adjudication or source document checklist instruments?**

**A:** Use instrument-level user access settings (User Rights → select a user or role → expand instrument permissions). Set the instrument to "No Access" for roles that should not see it, "Read Only" for roles that only review it, and "View & Edit" for authorized roles (plus "Edit survey responses" if the instrument is a survey).

**Q: How do I flag a record for clinical follow-up based on a total score threshold but also on a specific safety item, regardless of total score?**

**A:** Use a `@CALCTEXT` calculated field with an `if()` expression that combines both conditions using `or`:

```
@CALCTEXT(if([total_score] >= 10 or [safety_item] = '3', 'Yes', 'No'))
```

This pattern is appropriate for validated screening instruments where a high total score indicates clinical concern, but a specific item (e.g., suicidal ideation, self-harm) should trigger follow-up on its own even when the total score falls below the threshold. The `or` condition ensures neither pathway is missed. Place this field on the scoring instrument or directly on the assessment instrument. On the assessment instrument it updates as the items are entered; on a separate scoring instrument it updates when the items are saved only if automatic calculation on save is enabled on your instance (otherwise open and save the scoring form, or run Data Quality rule H).

**Q: Why would a project have two parallel medical record abstraction instruments?**

**A:** In multi-site studies, sites may have different data elements available in their medical records, or a coordinating center may perform a second-pass abstraction using a standardized form while sites use a site-adapted version. Two instruments assigned to the same event — one per abstraction pass — keeps the site-collected data and the coordinating-center-reviewed data separate, with independent completion statuses.

**Q: Can arms represent sequential lifecycle phases rather than parallel patient cohorts?**

**A:** Yes. Arms are not limited to patient stratification — they can model sequential workflow phases in operational, process management, or validation projects. A practical example is a UAT/validation tracking project where each arm represents a distinct testing cycle: initial build, round 2 testing, pre-production testing, and post-production changes. Each arm carries its own complete event sequence (e.g., Setup → Testing → Approval), and a record progresses from one arm to the next as the workflow moves on (by re-entering it in the next arm, see below).

This approach works well when:

- The workflow has a fixed, named set of phases known at design time
- Each phase follows the same event structure
- Reporting needs to be segmented cleanly by phase

The key constraint is that each record should be in only one arm, and there is no feature to move a record between arms: you re-enter its data in the new arm and delete it from the old one. If the number of phases is variable or unknown at build time, repeating events may be more flexible.

When using arms this way, ensure the repeating instrument configuration is identical across all arms that share the same event structure. A common oversight is configuring a form as repeating in Arms 2–4 but leaving it non-repeating in Arm 1 (which was built first) — this creates inconsistent data collection capacity across phases. See [RC-DSGN-01 — REDCap Project Design Best Practices](RC-DSGN-01_REDCap-Project-Design-Best-Practices.md) §7.2 for the audit procedure.

---

## 17. Common Mistakes & Gotchas

**Duplicating instruments instead of reusing them.** A common mistake is creating `phq_baseline` and `phq_followup` as two separate instruments when the same `physician_health_questionnaire` instrument could simply be assigned to both events. Duplicate instruments double the maintenance burden: any field label change or branching logic fix must be applied to both copies. If the data structure at each time point is identical, use one instrument and assign it to multiple events.

**Using the event as the only record of which wave a response belongs to.** In a recurring survey with one event per wave, the public survey link always opens the first event, so new respondents in a later wave land in the first wave's event. Store the wave as data on every response and analyse by that field (see Section 15.3).

**Renaming events after the project has data.** Changing an event label regenerates the unique event name. Branching logic, piping, or calculated fields that reference the old unique event name are not updated; REDCap may flag the unknown name when that logic is next edited, but until then those fields stop showing or calculating as intended. In Production, event changes may be limited to administrators. Audit all logic before renaming an event in a project that has collected data.

**Putting contact log fields directly on the assessment instrument.** Projects sometimes add `call_attempt_1_date`, `call_attempt_2_date`, etc. as fixed fields on the interview instrument. This limits the number of trackable attempts and creates sparse data (most fields are blank for records reached on the first try). A repeating call log instrument is more flexible and produces cleaner data.

**Assuming the scoring instrument's status updates itself.** A form's completion status never changes on its own. If a data entry user saves the assessment instrument and the scores are saved in the background (see Section 16), the scoring instrument's status icon on the record status dashboard stays gray until someone opens and saves it. This is expected behavior but can confuse staff. Document it in training materials.

**Building the carry-forward annotation without the `<> ''` guard.** Without the `[previous-event-name][field][N] <> ''` condition, the expression never reaches its fallback, so an instance beyond what the prior visit had gets a blank instead of the intended default (such as "ongoing = Yes"). The annotation never creates instances itself: staff still add one instance per prior medication.

**Forgetting to omit carry-forward from end-date or stop-date fields.** Fields that record when something ended (a medication, a side effect) should not carry forward — the end date at a prior visit is historical, not a default for the current visit. Review every field in a carry-forward instrument and explicitly decide whether it should carry or open blank.

**Using arm-qualified piping without `:hideunderscore` in HTML panels.** When concatenating `[arm_1][field][arm_2][field]` for arm-agnostic display, the arm without data renders as `______` unless `:hideunderscore` is appended to both references. The result without the modifier looks like `value______` and is confusing to staff.

**Not assigning the AE log to all post-enrollment events.** If the AE log repeating instrument is only assigned to some events, adverse events occurring between unassigned visits cannot be logged at the correct time point. Assign the AE log to every event from Baseline (or first post-enrollment visit) through End of Study in all arms.

**Writing arm-specific branching logic for instruments that are identical across arms.** In a parallel-group study, most instruments behave the same way in both arms. Adding `[event-name] = 'baseline_arm_1'` logic to fields that should display at Baseline in both arms will silently suppress them for Arm 2 participants. Only use arm-qualified event names in branching logic when behavior genuinely differs by arm.

**Using arm-hardcoded event names in field labels.** Field labels support piping using `[event_name][field_name]` syntax. When that event name includes a specific arm qualifier (e.g., `[base_information_arm_1][tester_fname]`), the piped value resolves correctly only when the record is in Arm 1. In Arms 2, 3, and 4 the label renders with a blank or underscore in place of the value — the record still holds the data, but the label appears unpopulated, which confuses data entry staff. If a field label needs to display data from a fixed reference event, either restrict the instrument to the intended arm, or build a `@CALCTEXT` field that dynamically selects the correct arm's value. The `:hideunderscore` modifier suppresses the blank underscore display but does not resolve cross-arm data lookup.

**Using surveys for internal adjudication or source doc checklists.** These instruments are staff-only workflows. Enabling survey mode on them lets anyone holding a survey link open them (and only the first instrument can have a public link), outside the normal user rights protections. Keep internal operational instruments as standard data entry forms.

**Forgetting to set a custom form label on the call log.** Without a custom form label, all call log instances show as "Instance 1," "Instance 2," etc. with no indication of content. A label that pipes in the date and outcome (e.g., `[contact_date] — [contact_outcome]`) makes the record status dashboard immediately scannable. See [RC-LONG-02 — Repeated Instruments & Events Setup](RC-LONG-02_Repeated-Instruments-and-Events-Setup.md) Section 6 for setup details.

**Omitting custom form labels from safety or adverse event reporting instruments.** The same principle applies to any repeating instrument with regulatory significance. Safety report instances labelled only "Instance 1", "Instance 2" force monitors to open each one individually to identify its content. Set a label that surfaces the report status and date at minimum (e.g., `[ae_status], [ae_date]`) so instances are distinguishable on the record status dashboard without opening them.

**Using a simple Yes/No for consent outcome on the screening form.** A binary "consent obtained / not obtained" field loses the reason for non-enrollment, which is required for CONSORT flow diagrams, IRB reporting, and retention analysis. Use a structured radio or dropdown with a named reason set — for example: Obtained / Refused / Language barrier / Temporary inability / Did not approach / Unwilling / Other / Unknown. Build this taxonomy into the screening form at project design time; retrofitting it after data collection begins loses historical non-enrollment data.

**Collecting adverse event onset time without applying time validation.** AE and SAE forms frequently include an onset time field alongside the onset date. Without explicit `time` (HH:MM) field validation, any string can be entered — producing inconsistent data that is difficult to use for causality timelines. Apply time validation to every field that collects a clock time on a regulatory safety form. REDCap's time validation accepts 24-hour time only, so say so in the field note (e.g., "24-hour clock, e.g. 14:30").

---

## 18. Related Articles

- [RC-LONG-01 — Longitudinal Project Setup](RC-LONG-01_Longitudinal-Project-Setup.md) (arms, events, and instrument designation — foundational prerequisite)
- [RC-LONG-02 — Repeated Instruments & Events Setup](RC-LONG-02_Repeated-Instruments-and-Events-Setup.md) (configuring repeating instruments; custom form labels)
- [RC-BL-05 — Branching Logic — Longitudinal Projects](RC-BL-05_Branching-Logic-in-Longitudinal-Projects.md) (cross-event and arm-qualified references in branching logic)
- [RC-CALC-02 — Calculated Fields](RC-CALC-02_Calculated-Fields.md) (building scoring instruments and change-score formulas)
- [RC-AT-06 — Autofill Action Tags](RC-AT-06_Action-Tags-Autofill.md) (@DEFAULT and [previous-event-name] — foundational building blocks for carry-forward)
- [RC-AT-09 — Action Tags: @CALCTEXT & @CALCDATE — Calculations](RC-AT-09_Action-Tags-Calculations.md) (implementing score-based category labels and clinical flags)
- [RC-PIPE-02 — Piping: Longitudinal, Repeated Instruments & Modifiers](RC-PIPE-02_Piping-Longitudinal-Repeated-Instruments-and-Modifiers.md) (`:hideunderscore` modifier and event-qualified references)
- [RC-PIPE-10 — Smart Variables: Repeating Instruments and Events](RC-PIPE-10_Smart-Variables-Repeating-Instruments-and-Events.md) ([current-instance] and instance qualifier syntax)
- [RC-RAND-02 — Randomization Setup Guide](RC-RAND-02_Randomization-Setup.md) (using the Randomization module for arm assignment in RCTs)
- [RC-FD-08 — Data Dictionary: Column Reference & Advanced Techniques](RC-FD-08_Data-Dictionary-Column-Reference-and-Advanced-Techniques.md) (HTML in field labels)
- [RC-PROJ-04 — Project Setup: Additional Customizations](RC-PROJ-04_Project-Setup-Additional-Customizations.md) (custom record label using piped patient identifiers)
- [RC-FD-10 — Advanced Workflow Patterns: Multi-Stage Review and Operational Processing](RC-FD-10_Advanced-Workflow-Patterns-Multi-Stage-Review-and-Operational-Processing.md) (adjudication and multi-stage review patterns)
- [RC-SURV-04 — Survey Link Types & Access Methods](RC-SURV-04_Survey-Link-Types-and-Access-Methods.md) (why the public survey link always opens the first event — relevant to recurring surveys)
