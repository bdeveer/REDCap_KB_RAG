

**REDCap AI Tools: Overview & Security**

| **Article ID** | [RC-AI-01 — REDCap AI Tools: Overview & Security](RC-AI-01_REDCap-AI-Tools-Overview-and-Security.md) |
|---|---|
| **Domain** | AI Tools |
| **Applies To** | All project types; feature availability depends on administrator configuration |
| **Requires** | REDCap v15.0.0+ |
| **Verified Against** | REDCap v17.6.5 (Standard) / v17.3.31 and v16.0.61 (LTS) — AI service, access and usage-recording behaviour checked against source code; pages not re-captured |
| **Prerequisite** | None |
| **Version** | 1.2 |
| **Last Updated** | 2026-11 |
| **Author** | [See KB-SOURCE-ATTESTATION.md](KB-SOURCE-ATTESTATION.md) |
| **Related Topics** | [RC-AI-02 — AI Writing Tools](RC-AI-02_AI-Writing-Tools.md); [RC-AI-03 — AI Translations](RC-AI-03_AI-Translations.md); [RC-AI-04 — AI Summarization](RC-AI-04_AI-Summarization.md); [RC-CC-26 — Control Center: AI Configuration Settings](RC-CC-26_Control-Center-AI-Configuration-Settings.md); [RC-CC-06 — Control Center: Modules & Services Configuration](RC-CC-06_Control-Center-Modules-and-Services.md) |
| **Synonyms** | what ai features does redcap have; is redcap ai safe to use with phi; which ai service does redcap send data to; redcap ai data privacy and security; does redcap send data to chatgpt; overview of redcap ai writing translation summarization; who can use redcap ai features; is redcap ai usage logged; redcap azure openai or gemini |

---

## 1. Overview

This article introduces the AI features available in current REDCap versions (17.3 LTS and 17.6 Standard; 16.0 LTS has the same three features with a simpler setup). REDCap can send requests to an AI service to perform a set of pre-defined actions — text generation and editing, language translation, and data summarization. Unlike general-purpose AI chat tools, REDCap's AI features are purpose-built and integrated directly into specific parts of the application. This article explains what the three features are, which AI services REDCap can use, what each feature sends, who can use it, and what data privacy and security considerations apply before using these features with sensitive data.

---

## 2. Key Concepts & Definitions

### AI Service

The AI service that processes AI requests from REDCap. REDCap sends each request to whichever service your REDCap administrators have configured — it has no AI service of its own and no built-in connection to a public tool such as ChatGPT. There are two service types: **OpenAI Service** (Azure OpenAI, which REDCap recommends; other OpenAI-compatible cloud services; or a locally hosted OpenAI-compatible server) and **Gemini AI Service** (Google's cloud API). Where your data goes, and whether the service retains it, depends on which service your institution chose. See Section 4.

### Pre-defined Actions

REDCap's AI features do not support open-ended chat. Instead, each feature offers a fixed set of operations — for example, "fix grammar," "translate," or "summarize." This approach gives users access to AI capabilities without requiring expertise in writing AI prompts.

### AI Writing Tools

The first of REDCap's three main AI features (Feature #1 on the AI Configuration Settings page). Accessible in many places where the rich text editor is available, this feature generates or rewrites text based on a selected action (grammar correction, tone adjustment, length changes, etc.). See [RC-AI-02 — AI Writing Tools](RC-AI-02_AI-Writing-Tools.md) for procedural details.

### AI Summarization

The second main AI feature (Feature #2, **Summarize data**). Located in the Reports section of a project, this feature summarizes free-text variable data across records. See [RC-AI-04 — AI Summarization](RC-AI-04_AI-Summarization.md) for procedural details.

### AI Translations

The third main AI feature (Feature #3, **auto-translate**). Integrated directly into the Multi-Language Management (MLM) module, this feature automatically translates instrument content and the REDCap interface into a target language. See [RC-AI-03 — AI Translations](RC-AI-03_AI-Translations.md) for procedural details.

### Rich Text Editor

A text formatting interface found in several areas of REDCap (instrument field labels, survey settings text, alert and invitation email bodies, etc.). When AI Writing Tools are enabled, the rich text editor toolbar includes the AI writing tools icon.

---

## 3. The Three AI Features at a Glance

| Feature | Where to find it | Who can use it | What it sends to the AI service |
|---|---|---|---|
| AI Writing Tools | Rich text editors in the project (purple wizard's wand icon); also Control Center custom text pages | Any project user who can open a page with a rich text editor; outside projects, Control Center users | The text currently in the editor, plus the chosen action or your custom prompt |
| AI Summarization | Reports (purple wizard's wand icon in column headers) | Anyone who can view the report and does not have No Access to the variable's instrument | The values of the one selected variable for the records in the report, plus the prompt. No record IDs and no variable labels are sent |
| AI Translations | Multi-Language Management module | Users with Project Design and Setup rights | The source text being translated (instrument text or built-in REDCap interface text) and the target language name. No record data is sent |

There is **no dedicated AI user right**. Access follows the rights listed above, so once a feature is enabled for a project, every user who meets those conditions can use it.

> **Note:** AI Summarization does not check export rights and does not de-identify anything. Values in the selected variable — including identifiers — are sent as entered. Only summarize variables that your institution allows to go to the configured AI service.

REDCap limits its AI functionality to these three features.

> **Version caveat (17.6):** An additional **AI Chatbot** feature may appear in 17.6 on some servers. It is not generally available. If you do not see it, nothing is missing from your installation.

---

## 4. AI Service Architecture & Security

### How the AI service works

REDCap sends each AI request directly to the AI service your REDCap administrators configure, and displays the response. Administrators choose the service type, the endpoint, the model and the credentials:

- **OpenAI Service** — Azure OpenAI (the option REDCap recommends), other OpenAI-compatible cloud services, or a locally hosted OpenAI-compatible server.
- **Gemini AI Service** — Google's Gemini cloud API.

Many institutions use an institution-controlled deployment — for example Azure OpenAI running in their own cloud tenant under their own agreements, or a model hosted on their own servers. In that setup the data goes to a service your institution controls, not to a public consumer tool like ChatGPT. Whether the service is isolated, and whether it retains submitted data, is a property of the deployment your institution chose; REDCap itself does not enforce it.

REDCap's own configuration help is explicit about third-party cloud services: when an administrator chooses one, REDCap cannot vouch for that service's security. Inside a project, the **AI Security & Privacy Info** popup explains that the AI connection is controlled by your institution's REDCap team.

> **Important:** The decision about whether AI features may be used with sensitive data such as Protected Health Information (PHI) rests with your institution. Verify with your local REDCap administrative team which service is configured and whether it is approved for the kind of data you plan to send.

### What REDCap records about AI use

REDCap records each AI request on the server: who made it, in which project, which feature, and character or word counts. It does **not** store the text sent to or returned by the AI service. These records feed the AI usage figures administrators see in the Control Center. AI use does **not** appear on the project's **Logging** page.

### Administrator controls

Nothing is turned on out of the box — every AI feature starts disabled until an administrator configures a service and enables it. Administrators can enable or disable each of the three AI features independently. If an AI feature is not visible in your project, it may not be enabled for your installation or your specific project. Contact your REDCap administrative team to confirm the local AI configuration.

> **Institution-specific:** Which AI features are enabled, which AI service they use, and applicable data privacy policies vary by installation. Contact your REDCap administrator to learn what AI tools are available at your institution and what data governance rules apply to their use.

---

## 5. Administrator Configuration

REDCap's AI tools require both a configured AI service and explicit enablement by a system administrator. None of the three AI features (Writing Tools, Summarization, Translations) are available to users until they have been turned on.

**What must be configured in the Control Center:**

- The AI service type, endpoint and credentials must be entered by an administrator. **Where this happens depends on your REDCap version** — see the table below.
- Each of the three AI features can be enabled or disabled independently.
- On 17.2.0+ administrators can restrict availability to specific projects rather than enabling globally, by assigning a configuration to a project or disabling AI for it.

| REDCap version | Where AI is configured |
|---|---|
| **17.2.0+ Standard, LTS 17.3.x+** | System Configuration → **AI Configuration Settings**, a dedicated page — see [RC-CC-26 — Control Center: AI Configuration Settings](RC-CC-26_Control-Center-AI-Configuration-Settings.md) |
| **Below 17.2.0, LTS 16.0.x and earlier** | System Configuration → **Modules/Services Configuration**, in the AI Services section — see [RC-CC-06 — Control Center: Modules & Services Configuration](RC-CC-06_Control-Center-Modules-and-Services.md) |

> **Version caveat (17.2.0+):** The AI Services section was **removed** from Modules/Services Configuration when the dedicated page was introduced — not replaced with a link. On a current instance there is nothing at the old location to indicate where the settings went. The change also allows several AI configurations to coexist, each mapped to a different service and to different features, where earlier versions supported exactly one global setup.

> **Version caveat (LTS 16.0.x):** The feature toggles apply to all projects; there is no per-project switch to turn AI off for one project. If you need AI in only some projects, plan for this when upgrading to 17.2 or later, where each project can be assigned a configuration or disabled.

If you do not see the AI writing tools icon (purple wizard's wand) in the rich text editor, AI translations in MLM, or the AI summarization icon in reports, the feature is either disabled system-wide or not enabled for your specific project. Contact your REDCap administrator.

---

## 6. Common Questions

**What AI features does REDCap have?**
REDCap has three main AI features: AI Writing Tools (text generation and editing via the rich text editor), AI Summarization (summarizing free-text variable data in reports), and AI Translations (language translation integrated into Multi-Language Management).

**Does REDCap send my data to ChatGPT or another public AI service?**
REDCap sends AI requests to the service your administrators configure — it does not connect to ChatGPT on its own. That service can be Azure OpenAI, another OpenAI-compatible cloud service, a locally hosted model, or Google's Gemini cloud API. Many institutions use a deployment they control, such as Azure OpenAI in their own tenant or a local server. Ask your REDCap administrative team which service your installation uses.

**Can I use the AI features with PHI or other sensitive data?**
That decision rests with your institution. Check with your local REDCap administrative team which AI service is configured and whether it is approved for PHI before sending sensitive data. For third-party cloud services, REDCap itself notes that it cannot vouch for the service's security.

**Who in my project can use the AI features?**
There is no separate AI user right. Writing Tools are available to any user who can open a page with a rich text editor; Summarization to anyone who can view the report and has access to the variable's instrument; Translations to users with Project Design and Setup rights.

**Is AI use logged?**
REDCap records who used which AI feature, in which project, with character or word counts — but not the text itself. These records are visible to administrators, not on the project's Logging page.

**Why don't I see any AI features in my project?**
All AI features are off by default. They may be disabled at the system level or not enabled for your project by your REDCap administrator. Contact your REDCap administrative team to find out what is enabled for your installation.

**Can I write my own prompts or instructions to the AI?**
Yes, within AI Writing Tools, which includes a custom prompt option. AI Summarization lets you edit the prompt; a saved prompt applies to that variable in that report and is shared by everyone who can view the report. AI Translations uses a system-defined prompt.

**Will REDCap get more AI features in the future?**
As of 17.3 LTS and 17.6 Standard, REDCap provides three main AI features. Additional capabilities may be introduced in future releases.

---

## 7. Common Mistakes & Gotchas

**Assuming the AI service is equivalent to a public tool.** The service behind REDCap's AI features is whatever your administrators configured, accessed through fixed actions — not the ChatGPT app. Behavior, capabilities, and response quality may differ from what you experience with public AI tools.

**Using AI features with sensitive data without checking first.** Where the data goes depends on your institution's chosen service. Don't assume approval for PHI — ask your REDCap administrative team.

**Summarizing identifiers.** AI Summarization sends the selected variable's values as entered, regardless of the user's export rights. Avoid summarizing variables that hold identifiers unless your institution has approved it.

**Not knowing which features are enabled.** Each of the three AI features can be turned on or off independently, and on 17.2.0+ can be restricted to specific projects. If a feature appears missing, it may simply be disabled — not absent from REDCap.

---

## 8. Related Articles

- [RC-AI-02 — AI Writing Tools](RC-AI-02_AI-Writing-Tools.md)
- [RC-AI-03 — AI Translations](RC-AI-03_AI-Translations.md)
- [RC-AI-04 — AI Summarization](RC-AI-04_AI-Summarization.md)
- [RC-CC-26 — Control Center: AI Configuration Settings](RC-CC-26_Control-Center-AI-Configuration-Settings.md) (where AI is configured on 17.2.0+)
- [RC-CC-06 — Control Center: Modules & Services Configuration](RC-CC-06_Control-Center-Modules-and-Services.md) (where AI is configured on 16.0.x LTS)
- [RC-NAV-UI-01 — Project Navigation UI](RC-NAV-UI-01_Project-Navigation-UI.md)
