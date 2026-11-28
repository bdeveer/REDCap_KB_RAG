

**AI Summarization**

| **Article ID** | [RC-AI-04 — AI Summarization](RC-AI-04_AI-Summarization.md) |
|---|---|
| **Domain** | AI Tools |
| **Applies To** | All project types; requires AI Summarization to be enabled by administrator |
| **Requires** | Any supported version |
| **Verified Against** | REDCap v17.6.5 (Standard) / v17.3.31 and v16.0.61 (LTS) — AI Summarization behaviour checked against source code; pages not re-captured |
| **Prerequisite** | [RC-AI-01 — REDCap AI Tools: Overview & Security](RC-AI-01_REDCap-AI-Tools-Overview-and-Security.md) |
| **Version** | 1.2 |
| **Last Updated** | 2026-11 |
| **Author** | [See KB-SOURCE-ATTESTATION.md](KB-SOURCE-ATTESTATION.md) |
| **Related Topics** | [RC-AI-01 — REDCap AI Tools: Overview & Security](RC-AI-01_REDCap-AI-Tools-Overview-and-Security.md); [RC-EXPRT-01 — Data Export: Overview & Workflow](RC-EXPRT-01_Data-Export-Overview-and-Workflow.md); [RC-EXPRT-06 — Custom Reports: Setup & Field Selection](RC-EXPRT-06_Custom-Reports-Setup-and-Field-Selection.md) |
| **Synonyms** | how do i summarize free text responses in redcap; ai summarize open-ended answers in a report; summarize a notes box variable across records; redcap report ai summary wizard wand icon; bulk summarize multiple variables with ai; find themes in free text data redcap; customize the ai summarization prompt; which field types can be summarized by ai |

---

## 1. Overview

This article explains how to use REDCap's AI Summarization feature. AI Summarization allows you to send the collected free-text data from a variable — for the records included in a report — to the AI service your administrators configured and receive a summary in return. This is useful for quickly understanding patterns or themes across open-ended responses without reading every record individually. The feature is accessed from within a report (including custom reports) via a purple wizard's wand icon in the column header of eligible variables, and from the report's **Stats & Charts** view next to eligible variables. You can summarize a single variable at a time or batch-process multiple variables. This article covers eligible variable types, the single-variable and bulk summarization workflows, prompt customization, what data is sent, and how to save or export results.

AI Summarization is off by default and must be turned on by a REDCap administrator.

> **Version caveat (16.0.x LTS vs 17.x):** On 16.0.x LTS, Summarization is switched on with a system-wide toggle in Control Center → Modules/Services Configuration, so it is either available in every project or in none. On 17.3 LTS and 17.6 Standard, it is available in a project only when the AI configuration applied to that project has **Feature #2** (Summarize data) enabled — see [RC-CC-26 — Control Center: AI Configuration Settings](RC-CC-26_Control-Center-AI-Configuration-Settings.md). If you do not see the wand icon or the **Summarize Data** button, ask your REDCap administrators whether Summarization is enabled for your project.

---

## 2. Key Concepts & Definitions

### Free-Text Variable

A variable that accepts unstructured text input and has no validation rule applied. In REDCap terms, this means a Text Box or Notes Box (paragraph field) with the validation field left blank. Date fields, email fields, phone number fields, and any other text box with a validation type applied are not eligible for AI Summarization.

### Notes Box

A multi-line text area field type in REDCap. Notes boxes accept free-form text of any length and are always eligible for AI Summarization (they have no validation option).

### Wizard's Wand Icon (in Reports)

The purple icon that appears in the column header of eligible free-text variables within a report, and next to eligible variables on the report's **Stats & Charts** view. Clicking it opens the Summarization menu for that variable. Variables that are not eligible (e.g., date fields, validated text boxes) do not display the wand icon.

### Summarize Data Button

A button at the top of a report page that opens the bulk summarization workflow, allowing you to process multiple variables in a single session rather than clicking the wand on each column individually. The button only appears when the report contains at least one eligible variable.

### Action Text (Prompt)

The instruction sent to the AI along with the variable data. The default prompt is "Summarize the following information in 150 words or less." You can modify it, save the customized prompt for that variable in that report, and reuse it in future summarization sessions.

---

## 3. Eligible Variable Types

AI Summarization works only on free-text variables. Use the table below to determine whether a given variable qualifies.

| Variable Type | Eligible? | Notes |
|---|---|---|
| Notes Box | Yes | Always eligible; no validation option |
| Text Box (no validation) | Yes | Must have the validation field left blank |
| Text Box (date validation) | No | Any validation makes it ineligible |
| Text Box (email validation) | No | Any validation makes it ineligible |
| Text Box (number validation) | No | Any validation makes it ineligible |
| Checkboxes | No | Not free text |
| Radio buttons / dropdowns | No | Not free text |
| Calculated fields | No | Not free text |

The wand icon appears only on eligible columns in the report header. If a column does not show the wand, the variable is not a supported type.

**Where Summarization is never offered**, even for an eligible variable:

- The **record ID** variable (the project's first variable).
- **Public reports** (reports shared by public link).
- The ad hoc export of **selected instruments** from the My Reports & Exports page — only saved reports (including All Data) and their Stats & Charts view offer it.

---

## 4. Single-Variable Summarization

Use this workflow to summarize one variable at a time.

1. Navigate to any report in your project. This can be the default All Data report or a custom report you have created.
2. Locate the column header for the free-text variable you want to summarize. A purple wizard's wand icon appears in eligible column headers.
3. Click the wand icon to open the Summarization menu.
4. The Summarization menu shows two steps:
   - **Step 1** — The variable to summarize is pre-set based on the column you clicked. This cannot be changed from within the menu.
   - **Step 2** — The action text (prompt). The default is: *"Summarize the following information in 150 words or less."*
5. Click **"Execute the action"** to send the prompt and that variable's data for the records included in the report to the AI server (see **What Data Is Sent to the AI** below).
6. Processing time varies based on the amount of data and current AI server load.
7. When processing is complete, the result appears in the Summarization menu.

### Modifying the prompt

To use a custom prompt instead of the default:

1. Click the **Modify** link next to the action text.
2. Edit the prompt in the text editor that opens. The AI will always include the variable data as input — your prompt guides how the AI should process it.
3. Click **"Execute the action"** to test your custom prompt.
4. If satisfied with the result, click **"Save action text"** to store this prompt for this variable in this report. Saved prompts are reused automatically the next time you open the Summarization menu for that variable in the same report. Saving also adds the variable to the report's bulk summarization list (see Section 6).

> **Note:** Saved prompts belong to the report, not to you. They are stored per variable per report — the same variable in a different report has its own prompt — and everyone who can view the report sees and uses the same saved prompts and bulk selections. Agree on prompts with your team before overwriting one someone else saved.

> **Note:** Keep prompts relevant to the data you are summarizing. The AI always receives the full variable data as context, so prompts asking for unrelated outputs will still produce a response but may not be useful.

### What Data Is Sent to the AI

Knowing exactly what is sent helps you scope the summary and write a better prompt.

- **The report decides which records are included.** Report filters and your Data Access Group limit the set of records.
- **All of the variable's values for those records are sent.** That includes values from every event and every repeating instance of the record, not only the rows that match the report's filter logic. Live filters you apply on the report page are not applied. In longitudinal or repeating projects, expect the summary to cover more values than the rows you see on screen — for example, a report filtered to the baseline event still sends that variable's follow-up values for the same records. Interpret the summary accordingly, and say in your prompt that answers may come from several visits or instances.
- **Only the text values are sent.** No record IDs, variable names, field labels, or event names go to the AI. Put the context the AI needs into your prompt — for example, "These are participants' answers to 'What barriers did you face attending clinic visits?' List the three most common themes."
- **Values are sent as stored.** Summarization is governed by report access (you can view the report and the variable's instrument is not set to No Access); there is no separate check against your data export rights, and identifier variables or free text containing identifying details are sent as-is, without de-identification or date shifting. Before summarizing, consider whether the variable may hold identifiers and whether your institution's AI service is approved for that data — see [RC-AI-01 — REDCap AI Tools: Overview & Security](RC-AI-01_REDCap-AI-Tools-Overview-and-Security.md).

### Input size limit

Each summarization request has an input limit of about 7,500 tokens (prompt plus data). If the variable's data exceeds it, you get no summary: REDCap instead shows a message saying it had to stop because the prompt was too long. Narrow the report (add filters, or split it by site, arm or date range) and summarize each part separately.

---

## 5. Working with Results

Once the AI returns a response, several options are available:

**Select and copy a passage** — Click and drag to select any portion of the result text, then copy it to your clipboard.

**Copy all** — Click the copy icon in the top right of the result area to copy the entire response to your clipboard.

**Download** — Click the download icon to save the result as a Word-compatible .doc file, which opens in Microsoft Word and most word processors.

> **Important:** Closing the Summarization menu discards the result. REDCap does not save AI-generated summaries, and summarization runs are not recorded in the project's Logging page. If you need to preserve the output — or a record of what was summarized and with which prompt — copy or download it before clicking Close.

---

## 6. Bulk Summarization

Use bulk summarization to process multiple free-text variables from a single report in one session.

### Step 1: Define your variable selections

1. Click the **"Summarize Data"** button at the top of the report page.
2. In the dropdown that appears, click **"Pre-select fields & compose action text."**
3. A popup opens showing all eligible free-text variables in the report.
4. Select the variables you want to summarize by checking the corresponding boxes.
   - Use **"Select all"** or **"Deselect all"** (offered per instrument) to quickly adjust your selections.
   - Adjust the action text (prompt) for any variable individually if the default is not appropriate.
5. Click **Save** to store your selections. Saving replaces the report's previous selection and prompts. You can return and edit these selections at any time by repeating this process. The selections are part of the report and are shared with everyone who can view it.

### Step 2: Generate summaries

After saving your selections, REDCap offers to take you directly to the generation step. You can also return to it later:

1. Click **"Summarize Data"** at the top of the report.
2. Click **"Generate data summaries using AI."**

> **Note:** The "Generate data summaries using AI" option is grayed out until you have saved a selection in Step 1. Complete the pre-selection step first.

3. The bulk summarization menu displays all selected variables with an "Execute the action" button next to each.
4. Choose one of two approaches:
   - Click **"Execute the action"** on an individual variable to generate its summary on demand.
   - Click the green **"Summarize All"** button to trigger the AI for all selected variables in one go.
5. **Summarize All** sends the variables one at a time, in order, and displays each result as it comes in. With many variables or large reports, expect the full run to take a while; each variable is subject to the input limit on its own.
6. Copy or download individual results the same way as in the single-variable workflow.

> **Important:** Closing the bulk summarization menu discards all unsaved results. Copy or download summaries before closing.

---

## 7. Common Questions

**Which variable types can be summarized?**
Only free-text variables without validation: Notes Boxes (always eligible) and Text Boxes with no validation type applied. Any field with a validation rule — including dates, emails, numbers, and phone numbers — is not eligible. Structured field types (checkboxes, dropdowns, radios, calculated fields) are also not eligible.

**Can I summarize data from a filtered report?**
Yes. The report's filters (and your Data Access Group) decide which records are included, which makes custom reports a powerful way to scope your summarization (e.g., summarize only records from a specific site or time period). For each included record, all of the variable's values are sent — including values from other events and repeating instances — and live filters applied on the report page are not used. In longitudinal or repeating projects the summary may therefore cover more values than the rows you see.

**How do I save a custom prompt so I don't have to re-enter it each time?**
After modifying the action text, click "Save action text." The prompt is saved for that variable in that report and pre-filled automatically the next time anyone who can view the report opens the Summarization menu for it.

**Does the AI know which record or question each answer came from?**
No. Only the text values are sent — no record IDs, variable names or field labels. If the AI needs to know what question was asked or who the respondents are, write that into your prompt.

**Can I summarize a variable that contains identifiers?**
REDCap does not stop you. Summarization only requires that you can view the report and the variable's instrument; it does not check your data export rights, and values are sent as stored, without de-identification or date shifting. Whether identifiable data may be sent to the AI service is a matter of your institution's policy — see [RC-AI-01 — REDCap AI Tools: Overview & Security](RC-AI-01_REDCap-AI-Tools-Overview-and-Security.md).

**Is summarization recorded in the project's Logging?**
No. Summarization runs do not appear on the project's Logging page, and results are not stored. Administrators can see aggregate AI usage statistics in the Control Center, but these do not include the content sent or returned.

**What happens if I close the Summarization menu without saving?**
The result is discarded. REDCap does not persist AI-generated summaries automatically. Always copy or download your result before closing.

**Can I summarize the same variable multiple times with different prompts?**
Yes. You can modify the prompt, run "Execute the action," review the result, and repeat with a new prompt. Only one prompt is saved per variable per report (the last one saved with "Save action text"), but you can run unsaved prompts interactively without overwriting the saved version.

**Why is the "Generate data summaries using AI" option grayed out?**
You must complete the pre-selection step first (click "Summarize Data" → "Pre-select fields & compose action text" → select fields and save). Once selections are saved, the generate option becomes active.

**How long does summarization take?**
Processing time depends on the amount of text data in the variable (number of records and text length per record), the AI service your institution uses, and its current load. Large reports with many free-text values may take several minutes; on Gemini-based services, large reports tend to be noticeably slower. Very large datasets do not just run longer — past the input limit (about 7,500 tokens) you get a "prompt too long" message instead of a summary.

**Why did I get a message that REDCap had to stop because the prompt was too long?**
The variable's data for the records in the report exceeded the input limit of about 7,500 tokens. Narrow the report with filters (or split it by site, arm or date range) and summarize each part separately.

---

## 8. Common Mistakes & Gotchas

> **Version caveat (15.0.0 through 17.4.2 Standard / 17.3.8 LTS):** An endpoint used by the reports **Summarize Data** feature had a **path traversal** vulnerability (medium security fix), exploitable by authenticated users where this AI feature was enabled. Fixed in 17.4.3 Standard / 17.3.9 LTS / 16.0.48 LTS. If your instance is older and the feature is on, upgrade or disable it.

**Closing the menu before saving the result.** REDCap does not save AI summaries automatically. If you close the Summarization menu — whether the single-variable or bulk version — without first copying or downloading the output, you must regenerate it. Make it a habit to copy or download results immediately.

**Trying to summarize a validated text box.** A text box with any validation type (date, email, number, phone, etc.) is not eligible for summarization, even though it appears to accept text. Only text boxes with no validation and notes boxes are eligible. If the wand icon does not appear on a column, the variable type is not supported.

**Not using reports to scope the summarization.** By default, a report shows all records. If you want to summarize only a subset — for example, responses from a specific arm or time period — set up a custom report with the appropriate filters before running the summarization. The report decides which records are included.

**Assuming the summary matches the rows on screen in a longitudinal or repeating project.** For each record the report includes, the variable's values from all events and repeating instances are sent, regardless of the report's filter logic or any live filters. A report scoped to one visit can still produce a summary that draws on other visits.

**Expecting the AI to know the question or the respondent.** Record IDs and field labels are not sent. A bare "Summarize the following information" prompt leaves the AI guessing what the answers are about; state the question and the population in the prompt.

**Summarizing too much data at once.** Each request has an input limit of about 7,500 tokens. A variable with many long responses across many records will exceed it, and REDCap shows a "prompt too long" message instead of a summary. Filter the report to a manageable subset and summarize in parts.

**Overwriting a colleague's saved prompt.** Saved prompts and bulk selections belong to the report and are shared by everyone who can view it. Saving a new prompt or re-saving the bulk selection replaces what was there for all users.

---

## 9. Related Articles

- [RC-AI-01 — REDCap AI Tools: Overview & Security](RC-AI-01_REDCap-AI-Tools-Overview-and-Security.md)
- [RC-AI-02 — AI Writing Tools](RC-AI-02_AI-Writing-Tools.md)
- [RC-AI-03 — AI Translations](RC-AI-03_AI-Translations.md)
- [RC-CC-26 — Control Center: AI Configuration Settings](RC-CC-26_Control-Center-AI-Configuration-Settings.md)
- [RC-EXPRT-01 — Data Export: Overview & Workflow](RC-EXPRT-01_Data-Export-Overview-and-Workflow.md)
- [RC-EXPRT-06 — Custom Reports: Setup & Field Selection](RC-EXPRT-06_Custom-Reports-Setup-and-Field-Selection.md)
- [RC-EXPRT-07 — Custom Reports: Filtering & Ordering](RC-EXPRT-07_Custom-Reports-Filtering-and-Ordering.md)
