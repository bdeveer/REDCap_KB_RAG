

**AI Translations**

| **Article ID** | [RC-AI-03 — AI Translations](RC-AI-03_AI-Translations.md) |
|---|---|
| **Domain** | AI Tools |
| **Applies To** | Projects using the Multi-Language Management module |
| **Requires** | Any supported version |
| **Verified Against** | REDCap v17.6.5 (Standard) / v17.3.31 and v16.0.61 (LTS) — AI translation behaviour checked against source code; pages not re-captured |
| **Prerequisite** | [RC-AI-01 — REDCap AI Tools: Overview & Security](RC-AI-01_REDCap-AI-Tools-Overview-and-Security.md) |
| **Version** | 1.1 |
| **Last Updated** | 2026-11 |
| **Author** | [See KB-SOURCE-ATTESTATION.md](KB-SOURCE-ATTESTATION.md) |
| **Related Topics** | [RC-AI-01 — REDCap AI Tools: Overview & Security](RC-AI-01_REDCap-AI-Tools-Overview-and-Security.md); [RC-MLM-01 — Multi-Language Management](RC-MLM-01_Multi-Language-Management.md) |
| **Synonyms** | how do i translate my project with ai in redcap; ai translation in multi-language management; auto translate instruments and surveys redcap; translate redcap interface to another language with ai; set up a new language for ai translation; keep ai translations updated when project changes; redcap mlm ai translate button; machine translate survey content redcap |

---

## 1. Overview

This article explains how to use REDCap's AI Translation feature, which is built into the Multi-Language Management (MLM) module. The feature allows you to translate your instrument content, the REDCap user interface, survey settings, alerts, and miscellaneous text into one or more target languages with a single button click — instead of manually entering translations or copying from an external translation tool. REDCap sends the text to be translated to your institution's AI service and returns translated strings, which you can then review and save. Only design text is sent — labels, choices, survey settings, alert text and built-in interface strings — never record data. You need **Project Design and Setup** rights to use it, and your administrator must have enabled AI translation for the project. This article covers how to set up a language, translate the interface, translate instruments, and keep translations current when your project changes.

> **Note:** Certain regulatory contexts (such as clinical trial consent forms) require certified translations. AI-generated translations are not certifications. Verify with your Institutional Review Board (IRB) or compliance office whether certified translation documentation is required for your use case.

---

## 2. Key Concepts & Definitions

### Multi-Language Management (MLM)

The REDCap module that enables a project to present content in multiple languages. The AI Translation feature is located inside this module. AI translation becomes available once the project has at least one language besides the base language: the **Translate using AI** button appears whenever you are working on a non-base language. That language does not need to be active yet.

### Language ID

A short code that uniquely identifies a language in REDCap's MLM configuration. Language IDs follow international standards (e.g., `es` for Spanish, `fr` for French). The ID is used internally; the Language Display Name is what participants see.

### Language Display Name

The name of the language as it should appear to end users. Best practice is to write this in the language itself (e.g., "Español" for Spanish, "Français" for French). REDCap uses this name, together with the Language ID, to tell the AI which language to translate into — if the name is misspelled or in the wrong language, translations may be incorrect.

### Base Language

The primary language in which your instruments are built. REDCap uses the base language as the source for all translations. The first language you add to a project automatically becomes both the base language and the fallback language.

### Fallback Language

The language REDCap displays when a translation for a specific element is missing. This is typically set to the same language as the base language. If no translation exists for an element in the user's selected language, REDCap shows the fallback language version instead; if that is also missing, it shows the default text as entered in the Online Designer.

> **Version caveat (17.x vs 16.0.x LTS):** On 17.3 LTS and 17.x Standard, the fallback language is only used if it is **Active** and switched on for the instrument; otherwise REDCap skips it and shows the default text. On 16.0.x LTS an inactive fallback is still used. On 17.x, keep the fallback language active and enabled for each instrument — see [RC-MLM-01 — Multi-Language Management](RC-MLM-01_Multi-Language-Management.md).

### Translation Status Indicators

Red and green dots displayed next to translatable elements in the MLM interface. A red dot means the element has not yet been translated; a green dot means a translation exists. After running the AI translation, all previously red dots for translated elements turn green. If the base-language text of an item changes after it was translated, REDCap flags the item as changed separately — the existing translation stays in place until you update it.

---

## 3. Setting Up a Language

Before you can translate anything, you must add the target language to your project.

1. Navigate to **Multi-Language Management** in the project menu.
2. Click the **+ Add a new language** button.
3. Select **"by creating the language from scratch."**
4. In the popup, enter:
   - **Language ID** — use the standard international code (e.g., `es` for Spanish).
   - **Language Display Name** — enter the name of the language in the language itself (e.g., `Español`).

   > **Important:** REDCap uses the Language Display Name as the AI translation prompt input. If this name is incorrect or written in English rather than the target language, the AI may translate into the wrong language or produce inaccurate results.

5. Click **+ Add Language**.
6. Toggle the language to **Active** using the switch next to the language name when you want users or participants to be able to choose it. You can translate before activating — the language does not need to be active for AI translation.

> **Institution-specific:** Administrators can restrict how languages are added. If the "from scratch" option is not offered, check with your REDCap administrators.

### Base Language and Fallback Language

The first language you add to a project automatically becomes both the **Base Language** and the **Fallback Language**. Add the language your instruments are built in (e.g., English) first, then add your target languages. If you added a target language first, add your working language and select it as both Base Language and Fallback Language using the corresponding radio buttons.

> **Note:** The **Translate using AI** button appears when you are working on any language other than the base language. If you are viewing the base language, there is nothing to translate into, so the button is not shown.

---

## 4. Translating the REDCap Interface

Translating the user interface (UI) ensures that navigation elements, button labels, and system messages are displayed in the target language — not just your instrument content. This step is recommended before translating instruments.

1. In the Multi-Language Management menu, navigate to the **User Interface** tab.
2. Confirm the correct target language is selected in the language selector at the top of the page.
3. Choose a category. The User Interface tab holds all of REDCap's standard interface text — everything that is not specific to your instruments — which comes to more than 600 items in total:
   - **All** — every interface item across all categories (600+). Use this for a complete translation in one pass.
   - **Common** — a short list of the items users and participants see most often. A good place to start, or enough on its own for a quick first pass.
   - **Field Types**, **Data Entry**, **Survey**, **Validation**, **Protected Mail**, **reCAPTCHA** — the remaining items grouped by area. Use these to translate or review one area at a time.
4. Click **"Translate using AI"**. One click translates every empty item in the category you are viewing. This can take several minutes for large categories such as **All**.
5. REDCap displays a progress message showing how many elements are being translated.
6. When complete, red dots turn green and the translated text fills in. If some items are still blank, click **Translate using AI** again — each run fills only the boxes that are still empty.
7. Review the translations for accuracy. AI translations are generally reliable but may miss nuanced or context-specific phrasing — ideally, have a fluent speaker review the output.
8. Click **Save Changes** to preserve the translations.

> **Version caveat (16.0.x and 17.3 LTS):** From 17.4 Standard (including 17.6), REDCap shows an error message when the AI service call fails. On 16.0.x and 17.3 LTS, a failed call shows nothing — the boxes simply stay empty. If clicking **Translate using AI** fills in nothing at all, contact your REDCap administrators to check the AI configuration.

> **Note:** After each REDCap upgrade, new interface elements may be added. Return to the User Interface tab after upgrades and run the AI translation again to cover any new items. Untranslated elements fall back as described in §2.

> **Note:** Administrators can also use **Translate using AI** on the Control Center's own Multi-Language Management page to translate interface strings system-wide. That page uses the AI configuration for non-project pages — see [RC-CC-26 — Control Center: AI Configuration Settings](RC-CC-26_Control-Center-AI-Configuration-Settings.md).

---

## 5. Translating Instruments

1. In the Multi-Language Management menu, navigate to the **Forms/Surveys** tab.
2. Confirm the correct target language is selected.
3. For each instrument, use the **Data Entry** toggle (and the **Survey** toggle, if surveys are enabled) to control whether the language is offered on that instrument in data entry and survey mode. These toggles are not needed to run the AI translation — you can translate first and switch them on when the translation is ready to use.
4. Click the **Translate** button for the instrument.
5. Click **"Translate using AI"**. One click translates every empty item in the view you are on. Processing time varies by instrument size.
6. REDCap displays a progress message while translating.
7. When complete, red dots turn green. If some items are still blank, click **Translate using AI** again.
8. Review translations for accuracy and edit any individual strings directly if corrections are needed. Check that piping (e.g. `[first_name]`) and any HTML formatting came through unchanged — the AI can alter them.
9. Click **Save Changes**.
10. Repeat steps 4–9 for each instrument you want to translate.

### Survey settings, ASIs and MyCap

If surveys are enabled on an instrument, a separate **Translate** option appears for survey settings (e.g., survey title, completion text). This is separate from translating the instrument fields. Click the corresponding Translate option and run "Translate using AI" the same way.

The **Translate using AI** button is also available on the **ASIs** view (Automated Survey Invitation subject and message) and, in projects using MyCap, on the **MyCap** tab.

> **Note:** AI translation does not cover the custom survey queue text or the survey login error message. Translate those by hand.

---

## 6. Keeping Translations Current

### When you modify an instrument

AI translation only fills boxes that are empty. After you change an instrument:

- **New items** (added variables, choices, labels) have empty boxes. Run **Translate using AI** again on the instrument to fill them.
- **Changed items** keep their existing translation. REDCap flags them as changed, but re-running the AI will not update them because the box is not empty. To re-translate a changed item, clear its translation box, then run **Translate using AI** again — or edit the translation by hand.
- **Removed items** no longer need a translation.

### Alerts & Misc tabs

These tabs are always shown in projects and work the same way as instrument content:

- **Alerts** — alert subjects and messages from Alerts & Notifications.
- **Misc** — less common elements such as missing data codes. Which sub-tabs appear depends on the features used in the project.

The **MyCap** tab appears only in projects with MyCap enabled.

---

## 7. Common Questions

**Why don't I see the "Translate using AI" button?**
Check three things: (1) you are working on a language other than the base language (the language does not need to be active); (2) you have **Project Design and Setup** rights; (3) your administrator has enabled AI translation for the project. If all three are true and the button is still missing, contact your REDCap administrators.

> **Version caveat (16.0.x LTS vs 17.x):** On 16.0.x LTS, AI translation is switched on system-wide by an administrator. On 17.3 LTS and 17.x Standard, it depends on the project's AI configuration having **Feature #3** (auto-translate) enabled. If the button is missing on 17.x, ask your administrators to check which AI configuration the project uses and whether auto-translate is enabled on it.

**What language does REDCap translate from?**
REDCap translates from the Base Language you set in the MLM module. Your instrument content is read in the Base Language and translated into the selected target language.

**Does the AI re-translate items that are already translated?**
No. The AI translation only fills empty boxes. Already-translated elements are skipped, which prevents overwriting manual corrections. This also means that if you change the base-language text, the old translation stays; clear the box and re-run the AI to translate the new text.

**I clicked "Translate using AI" but some items are still blank. What now?**
Click it again. Each run fills whatever is still empty in the current view. If nothing fills in at all, the AI service call may have failed — from 17.4 (including 17.6) REDCap shows an error message; on 16.0.x and 17.3 LTS ask your REDCap administrators to check the AI configuration.

**What gets sent to the AI service?**
Only the text being translated: the design text from the Online Designer (labels, choices, survey settings, alert text) or the built-in interface strings, plus the target language name and ID. No record data is sent.

**What happens if an interface element is not translated?**
REDCap falls back to the Fallback Language (typically English) for any element that does not have a translation, and to the default text if the fallback has none either. Participants or users will see that version for the specific element. On 17.x the fallback language must be active and enabled for the instrument to be used (see §2).

**Can I edit an AI-generated translation?**
Yes. Click directly on any translated string in the MLM interface to edit it manually. This is the recommended approach for correcting inaccurate translations.

**Do I need certified translations for my study?**
It depends on your regulatory context. Clinical trials with consent forms often require certified translations. REDCap's AI translations are not certifications. Consult your IRB or compliance office.

**What happens if I misspell the Language Display Name?**
REDCap passes the Language Display Name to the AI as the target language instruction. A misspelled or incorrect name (e.g., "Spaniss" instead of "Español") may cause the AI to translate into an unintended language or produce poor-quality output. Correct the name and re-run the translation.

---

## 8. Common Mistakes & Gotchas

**Setting the Language Display Name in English instead of the target language.** REDCap uses the display name as the AI prompt. If you enter "Spanish" instead of "Español," the translation quality may be affected. Always enter the display name in the language itself.

**Adding the target language first.** The first language added becomes the Base Language. If you add Spanish first, Spanish becomes the base and REDCap shows no AI button for it. Add your working language, then select it as Base Language and Fallback Language.

**Forgetting to click "Save Changes" after translating.** The AI populates translation strings in the interface, but they are not persisted until you explicitly save. Navigating away without saving discards all AI-generated translations for that session.

**Not re-translating after instrument changes.** New elements have empty boxes and need another AI run. Edited elements keep their old translation — REDCap flags them as changed, but the AI will not overwrite them. Clear the box for each changed element before re-running, or correct it by hand.

**Not checking piping and HTML.** The AI can translate or reshape piping such as `[first_name]` and HTML tags. Compare these against the base text after every AI run.

**Assuming AI translations are always accurate.** AI translation quality is generally high but not perfect, particularly for specialized medical or scientific terminology, culturally nuanced phrasing, or languages with limited training data. Always have a fluent speaker review the output before deploying to participants.

---

## 9. Related Articles

- [RC-AI-01 — REDCap AI Tools: Overview & Security](RC-AI-01_REDCap-AI-Tools-Overview-and-Security.md)
- [RC-AI-02 — AI Writing Tools](RC-AI-02_AI-Writing-Tools.md)
- [RC-AI-04 — AI Summarization](RC-AI-04_AI-Summarization.md)
- [RC-MLM-01 — Multi-Language Management](RC-MLM-01_Multi-Language-Management.md)
