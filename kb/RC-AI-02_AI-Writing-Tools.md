

**AI Writing Tools**

| **Article ID** | [RC-AI-02 — AI Writing Tools](RC-AI-02_AI-Writing-Tools.md) |
|---|---|
| **Domain** | AI Tools |
| **Applies To** | All project types; requires AI Writing Tools to be enabled by administrator |
| **Requires** | Any supported version |
| **Verified Against** | REDCap v17.6.5 (Standard) / v17.3.31 and v16.0.61 (LTS) — AI Writing Tools behaviour checked against source code; pages not re-captured |
| **Prerequisite** | [RC-AI-01 — REDCap AI Tools: Overview & Security](RC-AI-01_REDCap-AI-Tools-Overview-and-Security.md) |
| **Version** | 1.1 |
| **Last Updated** | 2026-11 |
| **Author** | [See KB-SOURCE-ATTESTATION.md](KB-SOURCE-ATTESTATION.md) |
| **Related Topics** | [RC-AI-01 — REDCap AI Tools: Overview & Security](RC-AI-01_REDCap-AI-Tools-Overview-and-Security.md); [RC-CC-26 — Control Center: AI Configuration Settings](RC-CC-26_Control-Center-AI-Configuration-Settings.md); [RC-FD-02 — Online Designer](RC-FD-02_Online-Designer.md) |
| **Synonyms** | how do i use ai writing tools in redcap; fix grammar with redcap ai; redcap purple wizard wand icon for text; ai rewrite text in rich text editor redcap; change tone of survey text with ai; generate field labels using redcap ai; where is the ai writing tool in online designer; ai assist for email body and survey text |

---

## 1. Overview

This article explains how to use REDCap's AI Writing Tools feature. AI Writing Tools allow you to generate, edit, correct, or reformat text in most areas of REDCap that use the rich text editor — for example, field labels in the Online Designer, survey instructions, or alert and invitation email bodies. The feature is accessed through a purple wizard's (magic) wand icon that appears when the rich text editor is active. You select a pre-defined action (such as "Fix Grammar" or "Change Tone"), the AI generates a suggestion, and you decide whether to accept it. This article walks through each action, the interface layout, and important behaviors to know when working with the tool.

---

## 2. Key Concepts & Definitions

### Rich Text Editor

A text formatting toolbar embedded in various parts of REDCap that allows styled text input (bold, italic, hyperlinks, etc.). AI Writing Tools are only available when this editor is active. In some locations — such as field labels in the Online Designer — the rich text editor must be manually enabled before the AI icon appears.

### Wizard's Wand Icon

The purple icon that opens the AI Writing Tools menu. It appears in the rich text editor toolbar when the AI Writing Tools feature is enabled. The same purple wizard's wand icon is used for AI Summarization in reports (a different feature — see [RC-AI-04 — AI Summarization](RC-AI-04_AI-Summarization.md)).

### Finalized Text Box

The upper text area in the AI Writing Tools popup. It is pre-filled with whatever text was already in the rich text editor field. You can edit this text directly before or after generating an AI suggestion.

### Suggestion from AI Section

The lower section of the AI Writing Tools popup, labelled **Suggestion from AI (Recommended)**, where the AI's generated response appears after you trigger an action. You review the suggestion here before deciding whether to use it.

### [TEXT] Placeholder

A literal placeholder string you include in a custom prompt to tell the AI to use the contents of the Finalized Text box as its input. Without `[TEXT]` in a custom prompt, the AI will not consider your existing text.

---

## 3. Finding and Opening AI Writing Tools

### Where the feature is available

AI Writing Tools appear in the rich text editors that REDCap staff and project builders use. The wand is available in:

- **Online Designer** — field labels (once the rich text editor is enabled for the field) and, in 17.x, matrix section headers
- **Alerts & Notifications** — the alert message body
- **Survey Settings** — the rich text survey texts, such as survey instructions and the completion text
- **Survey invitations** — manual invitation emails and Automated Survey Invitation emails
- **e-Consent** settings
- **Project Dashboards**
- **Reports** — the report description
- **Descriptive popups**
- **MyCap** — messages sent to participants
- **Control Center** pages with custom text that use the rich text editor (administrators only)

Field notes are plain text and do not have the wand.

> **Version caveat (17.0+):** The wand in the matrix section header editor in the Online Designer exists only in 17.x. On 16.0.x LTS, write or edit matrix section headers by hand, or draft the text with the wand in a field label and copy it across.

> **Note:** The wand is never shown to survey participants, including in fields that use the `@RICHTEXT` action tag on a survey. AI Writing Tools are a tool for the people building and running the project, not for respondents.

### Who can use it

There is no dedicated user right for AI Writing Tools. Once the feature is enabled for a project, any user who can reach one of the editors above — for example, a user with Project Design and Setup rights in the Online Designer, or a user with Alerts & Notifications rights in the alert editor — can use the wand there. On Control Center pages, it is available to the administrators who can open those pages.

### How the feature is enabled

AI Writing Tools are off by default. Your REDCap administrators turn them on; see [RC-CC-26 — Control Center: AI Configuration Settings](RC-CC-26_Control-Center-AI-Configuration-Settings.md).

> **Version caveat (16.0.x vs 17.x):** On 16.0.x LTS, Writing Tools is a single system-wide setting on the Control Center's Modules/Services Configuration page: on for every project or off for every project. On 17.x, it is **Feature #1** on the AI configuration assigned to the project, so it can be enabled for some projects and not others, and Writing Tools on Control Center pages follow the configuration set for all non-project pages. If the wand is missing on 17.x, ask your administrators to check which AI configuration your project uses and whether Feature #1 is enabled on it.

> **Institution-specific:** Whether AI Writing Tools are enabled, and for which projects, varies between installations. Check with your REDCap administrators.

### Enabling the rich text editor (where required)

In some locations — particularly field labels in the Online Designer — the rich text editor is not enabled by default. Look for a toggle or button labeled to enable rich text formatting on the field. Once enabled, the toolbar appears including the purple wizard's wand icon.

### Opening the AI Writing Tools menu

Click the purple wizard's wand icon in the rich text editor toolbar. The AI Writing Tools popup opens with:

- The **Finalized Text** section (top) — contains the current field text, editable
- The **Suggestion from AI (Recommended)** section (bottom) — where generated responses appear

When the popup opens, REDCap automatically checks the existing text and shows:

- **A grammar indicator** — whether the text has grammar or spelling issues. If no issues are found, the **Fix Grammar** button is disabled.
- **An estimated reading grade level** for the current text, which helps you decide whether to use **Reading Level**.

---

## 4. Available Actions

Each action instructs the AI to perform a specific operation on the text in the Finalized Text box. Only one action can be executed at a time — there is no batch mode within a single session.

### Fix Grammar

Checks and corrects grammar and spelling in the Finalized Text. Clicking this button sends the text to the AI and returns a corrected version in the Suggestion from AI box. The button is disabled when the automatic check on open found no issues.

**Set Length**, **Change Tone** and **Reading Level** are drop-downs. There is no separate button to click: choosing an option sends the request to the AI immediately.

### Set Length

Rewrites the Finalized Text to make it shorter or longer. The options are:

- **Reduce by 25%**
- **Reduce by 50%**
- **Reduce by 75%**
- **Reduce to One Paragraph**
- **Increase by 25%**
- **Increase by 50%**
- **Increase by 75%**

### Change Tone

Rewrites the text in a different register. There are exactly four options:

- **Formal and polite**
- **Friendly and appreciative**
- **Encouraging and motivational**
- **Professional and concise**

For any other tone, use a Custom Prompt (e.g., `Rewrite [TEXT] in a conversational tone.`).

### Reading Level

Rewrites the text to match a target complexity level, based on the American school grade system. Compare against the estimated grade level shown when the popup opened. The options are:

- **5th grade - Very easy**
- **6th grade - Easy**
- **7th grade - Fairly easy**
- **8th & 9th grade - Plain English**
- **10th to 12th grade - Fairly difficult**
- **College - Difficult**
- **College graduate - Very difficult**
- **Professional - Extremely difficult**

### Piping and other bracketed text

If your text contains piping (e.g., `[first_name]`) or other bracketed placeholders, Set Length, Change Tone and Reading Level instruct the AI to keep them unchanged. Fix Grammar and Custom Prompt do not, so the AI may alter, translate or drop them. After any action, check that every piped variable is still present and spelled exactly as before.

### Custom Prompt

Allows you to write any instruction to the AI. Use this when none of the pre-defined actions fit your need, or when you want to combine multiple operations in a single prompt.

To reference the current contents of the Finalized Text box in your prompt, include the placeholder `[TEXT]`. Without it, the AI will not use your existing text.

Examples:
- `Fix the grammar of [TEXT] and shorten it by 25%.`
- `Translate [TEXT] into Dutch.`
- `Summarize [TEXT] in one sentence.`
- `Tell me a story based on [TEXT].`

In the **Custom Prompt** area, under "Enter custom action text to generate a response from AI", type your prompt in the box (its hint reads "E.g. Translate [TEXT] to French") and click **Generate Response**.

> **Note:** Custom prompts are not limited to text editing tasks. You can ask the AI to do other things entirely (e.g., "Rank the top 10 TV shows in the US."), though results unrelated to your content will not use `[TEXT]`.

---

## 5. Working with Suggestions

Once the AI generates a response, it appears in the Suggestion from AI section. Three buttons let you act on it:

**Use It!** — Copies the entire suggestion into the Finalized Text box, replacing its current contents. You can also manually select and copy only part of the suggestion.

**Copy** — Copies the full suggestion text to your clipboard so you can paste it elsewhere.

**Clear** — Removes the suggestion from the Suggestion from AI section without affecting the Finalized Text box.

### Full screen mode

If you are working with a long piece of text, use the full screen button to expand the AI Writing Tools popup. This gives you more space for both the Finalized Text and the Suggestion sections.

---

## 6. Finalizing and Saving

### Finalize Text & Close

When you are satisfied with the contents of the Finalized Text box, click **Finalize Text & Close**. A **Preview Text** confirmation shows the text as it will appear; confirm it to copy the text from the Finalized Text box into the rich text editor field in REDCap and close the popup. This is a good moment to check piping and formatting.

> **Important:** Finalizing the text does not save the field in REDCap. After closing the popup, you must save your work using the standard save mechanism for the page you are on (e.g., clicking "Save" in the Online Designer). Failing to save will discard the finalized text.

### Cancel

Closes the AI Writing Tools popup without copying anything into the rich text editor. Any suggestions generated during the session are discarded.

---

## 7. Common Questions

**Where is the purple wizard's wand? I don't see it.**
The wizard's wand only appears when the rich text editor is active. In some locations (like field labels in the Online Designer), you must manually enable the rich text editor first. Field notes never have it, because they are plain text. If the rich text editor is active and the icon is still missing, AI Writing Tools may not be enabled for your project — contact your REDCap administrative team. On 17.x, AI features are enabled per AI configuration, so the wand can work in one project and not another.

**Do I need a special user right to use AI Writing Tools?**
No. There is no AI-specific user right. If the feature is enabled for the project, anyone who can open an editor that shows the wand can use it.

**Will survey participants see the wand?**
No. The wand is never shown on surveys, including in `@RICHTEXT` fields.

**Why is the Fix Grammar button greyed out?**
When the popup opens, REDCap checks the text automatically. If no grammar or spelling issues are found, Fix Grammar is disabled.

**I chose a tone (or length, or reading level) and the AI started straight away. Is that expected?**
Yes. Set Length, Change Tone and Reading Level are drop-downs that run as soon as you pick an option. If the result is not what you wanted, click **Clear** and choose again, or keep editing the Finalized Text.

**Will the AI break my piping?**
It can. Set Length, Change Tone and Reading Level tell the AI to keep bracketed placeholders such as `[first_name]` unchanged; Fix Grammar and Custom Prompt do not. Check every piped variable before you finalize.

**Can I use the AI to combine multiple actions in one step?**
Not with the pre-defined action buttons — each one performs a single operation. Use the Custom Prompt option to combine actions in a single instruction (e.g., "Fix the grammar of [TEXT] and change the tone to formal.").

**What happens if I don't include [TEXT] in my custom prompt?**
The AI will respond to your prompt without considering the text currently in the Finalized Text box. If your goal is to modify your existing text, always include `[TEXT]` in the prompt so the AI knows what to work with.

**Can I partially accept a suggestion?**
Yes. Instead of clicking **Use It!** (which copies the entire suggestion), select only the portion of the suggestion text you want, copy it manually, and paste it into the Finalized Text box.

**Does clicking "Finalize Text & Close" save my work?**
No. It copies the finalized text into the REDCap field, but you must still save the page using the standard save button. If you close the page or navigate away without saving, the changes will be lost.

**Can I run multiple actions on the same text in sequence?**
Yes. After you use a suggestion (copying it into the Finalized Text box), you can run another action on the updated text. Iterative refinement is supported.

**Is there a limit to what the custom prompt can do?**
Custom prompts support general AI requests, not just text editing. However, prompts that go far outside the text-editing use case (e.g., asking for a recipe) will generate a result in the Suggestion box but the content will be unrelated to your field text unless you include `[TEXT]`.

---

## 8. Common Mistakes & Gotchas

**Not enabling the rich text editor first.** In the Online Designer and some other locations, the rich text editor is not on by default. If you don't see the wizard's wand, look for a "rich text" toggle on the field — you may need to enable it before the AI icon appears.

**Forgetting to save after "Finalize Text & Close".** Clicking "Finalize Text & Close" copies text into the REDCap field but does not trigger a save. Many users assume the field is saved when the popup closes. Always click the page's own save button afterward.

**Omitting [TEXT] in custom prompts.** If your goal is to edit or transform your existing text using a custom prompt, you must include the `[TEXT]` placeholder. Without it, the AI responds to your prompt in isolation and ignores what's in the Finalized Text box.

**Not checking piping after Fix Grammar or a custom prompt.** These two actions do not protect bracketed text, so a piped variable such as `[first_name]` can come back altered, translated or missing. A broken piping reference shows as literal text or blank to the reader. Compare the suggestion against your original before clicking **Use It!**.

**Expecting multi-action execution from a single pre-defined button.** Each pre-defined action (Fix Grammar, Set Length, etc.) performs one operation. To combine operations, use the Custom Prompt option with a single instruction that covers all desired changes.

---

## 9. Related Articles

- [RC-AI-01 — REDCap AI Tools: Overview & Security](RC-AI-01_REDCap-AI-Tools-Overview-and-Security.md)
- [RC-CC-26 — Control Center: AI Configuration Settings](RC-CC-26_Control-Center-AI-Configuration-Settings.md)
- [RC-AI-03 — AI Translations](RC-AI-03_AI-Translations.md)
- [RC-AI-04 — AI Summarization](RC-AI-04_AI-Summarization.md)
- [RC-FD-02 — Online Designer](RC-FD-02_Online-Designer.md)
