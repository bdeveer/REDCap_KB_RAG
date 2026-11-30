

**REDCap Versions, Release Lines & Patching**

| **Article ID** | [RC-INFRA-03 — REDCap Versions, Release Lines & Patching](RC-INFRA-03_REDCap-Versions-Release-Lines-and-Patching.md) |
|---|---|
| **Domain** | Self-Hosting, Deployment & Release Management |
| **Applies To** | All REDCap users; REDCap Administrators (Sections 5–7) |
| **Requires** | Any supported version |
| **Verified Against** | REDCap v17.6.5 (Standard) / v17.3.31 and v16.0.61 (LTS) — upgrade and version-display behaviour checked against source code; release tables from the 2026-10-09 changelogs |
| **Prerequisite** | None |
| **Version** | 1.2 |
| **Last Updated** | 2026-11 |
| **Author** | [See KB-SOURCE-ATTESTATION.md](KB-SOURCE-ATTESTATION.md) |
| **Related Topics** | [RC-INFRA-01 — Self-Hosting a Private REDCap Instance](RC-INFRA-01_Self-Hosting-a-Private-REDCap-Instance.md); [RC-INFRA-02 — Self-Hosting REDCap on a Synology NAS with Docker Compose](RC-INFRA-02_Self-Hosting-REDCap-on-Synology-Docker.md); [RC-API-44 — Export REDCap Version API](RC-API-44_Export-REDCap-Version.md); [RC-CC-23 — Backup Options](RC-CC-23_Backup-Options.md); [RC-PLUS-01 — REDCap+: Overview and Subscription](RC-PLUS-01_REDCap-Plus-Overview-and-Subscription.md) |
| **Synonyms** | what redcap version am i running; difference between redcap lts and standard; should we use lts or standard redcap; how often is redcap released; what does long term support mean in redcap; why is our redcap version number lower than another site; how to read the redcap changelog; how do i know if my redcap needs patching; what redcap version introduced this feature; redcap release schedule and upgrade cadence |

---

## 1. Overview

REDCap is not distributed as a single stream of releases. It is published on **two parallel release lines** — Standard and Long Term Support (LTS) — that carry different version numbers, ship on different schedules, and are aimed at institutions with different priorities. An instance running "REDCap 17.3.7" and one running "REDCap 17.4.1" may have received the same security patch on the same day, despite the different numbers.

This article explains what the two lines are, how to read a REDCap version number, how to find the version your instance is running, how to read the official changelog, and why keeping current is the main risk control an institution actually has. It does not cover the mechanics of performing an upgrade — see [RC-INFRA-01 — Self-Hosting a Private REDCap Instance for Development, Testing & Validation](RC-INFRA-01_Self-Hosting-a-Private-REDCap-Instance.md) for that.

Understanding this matters even if you never touch a server. Every KB article carries a `Requires` and a `Verified Against` version, colleagues at other institutions will quote version numbers that look older or newer than yours, and the answer to "why does that feature not appear in my REDCap?" is very often the release line rather than a configuration setting.

---

## 2. Key Concepts & Definitions

### Release line

One of the two parallel streams in which REDCap is published. Every REDCap installation follows exactly one line at a time. The two lines are **Standard** and **LTS**. Moving between them is a deliberate administrative decision, not something that happens automatically. REDCap cannot be moved to a lower version number, so an LTS instance can move to Standard at any time (any higher Standard release), but a Standard instance can move to LTS only once an LTS release with a higher version number than yours exists.

### Standard release

The line that receives **new features, improvements, changes, bug fixes and security fixes**. It is the line where everything appears first. Institutions that want current functionality and can absorb frequent change run Standard.

### LTS (Long Term Support) release

A line **branched from a specific Standard release** and thereafter maintained with **fixes only** — bug fixes and security fixes, no new features. The functional surface of an LTS line is frozen at the moment it was cut. Institutions that prioritise stability, or that operate under validation and regulatory obligations, run LTS.

### Branch point

The Standard release an LTS line was cut from. For example, LTS 17.3.5 was branched from Standard 17.3.4 on 2026-07-30. The LTS line inherits that release's feature set permanently and then diverges only in its patch number.

### Version number

Three dot-separated integers, `MAJOR.MINOR.PATCH` — e.g. `17.4.1`. What each position signifies differs between the two lines; see Section 3.

### Patch release

An incremental release within an existing line that raises only the third number. On the LTS line, essentially every release after the branch point is a patch release.

### Changelog

The official cumulative record of every change in every release. Published separately for each line, and the authoritative source for what a given version contains. See Section 6.

### Severity label

The classification the changelog assigns to each entry — `New Feature`, `Improvement`, `Change`, `Bug fix`, `Major bug fix`, and four grades of security fix (`Minor`, `Medium`, `Major`, `Critical`). These labels are how you triage whether a release needs to be applied urgently.

---

## 3. How the two release lines differ

| | **Standard** | **LTS** |
|---|---|---|
| New features | Yes | No — frozen at the branch point |
| Bug fixes | Yes | Yes |
| Security fixes | Yes | Yes, in parallel with Standard |
| New line cut | Continuous | Roughly every 6 months |
| Typical release interval | About weekly | About weekly |
| Functional change between releases | Expected | Minimal by design |
| Suited to | Teams wanting current features | Regulated, validated or change-averse environments |

The essential trade is **features versus stability**, and it is a real trade rather than a tiering: LTS is not a lesser product, and Standard is not less safe. Both lines receive the same security fixes, typically on the same day.

### 3.1 Release cadence

Both lines release frequently — the median gap between consecutive releases on either line is **7 days**. An institution on either line should expect to see a new version available most weeks. The great majority of those releases are fixes, not functional change.

A new LTS line is cut roughly **every six months**, historically at the end of January and the end of July. Recent branch points:

| LTS line begins | Date | Branched from |
|---|---|---|
| 15.0.9 | 2025-01-30 | Standard 15.0.8 |
| 15.5.7 | 2025-07-31 | Standard 15.5.6 |
| 16.0.10 | 2026-01-29 | Standard 16.0.9 |
| 17.3.5 | 2026-07-30 | Standard 17.3.4 |

### 3.2 Version numbers are not comparable across lines

This is the single most common source of confusion, and the reason every version reference in this KB names its line.

An LTS line **keeps the version prefix of the Standard release it was branched from** and then increments only the patch number. So LTS 16.0.10 through 16.0.55 all carry the `16.0` prefix inherited from Standard 16.0.9 — even though, by the time 16.0.55 shipped, Standard had moved on to 17.5.4.

The consequence: a *lower* version number does not mean a *less current* instance.

> **Important:** On 2026-08-13, three releases shipped on the same day — Standard **17.4.1**, LTS **17.3.7**, and LTS **16.0.47**. All three contained the same security fix. Their version numbers differ by more than a full major version, but none of them was behind on patches. Always ask which line a version belongs to before concluding anything about how current it is.

The pattern repeats. On 2026-09-09 a **critical** unauthenticated remote code execution fix shipped as Standard **17.4.4**, LTS **17.3.10** and LTS **16.0.49**; on 2026-10-08 the next batch of security fixes shipped as Standard **17.5.4**, LTS **17.3.18** and LTS **16.0.55**.

### 3.3 Two LTS lines are supported at once

When a new LTS line is cut, the previous one does not stop immediately. There is an overlap of several months during which both receive fixes, giving institutions a window to plan and test their move rather than being forced onto the new line on cut day.

Observed lifespans of recent LTS lines:

| LTS line | Releases | Active from | Through |
|---|---|---|---|
| 15.0.x | 32 | 2025-01-30 | 2025-10-29 |
| 15.5.x | 34 | 2025-07-31 | 2026-04-23 |
| 16.0.x | 46 | 2026-01-29 | *(still receiving fixes — 16.0.55 on 2026-10-08)* |
| 17.3.x | 14 | 2026-07-30 | *(current — 17.3.18 on 2026-10-08)* |

Each line runs roughly nine months in practice — about six months as the current LTS, then a further overlap period after its successor is cut. Counts for the two active lines are as of the 2026-10-09 changelogs.

On the Standard line, a new minor version starts every few weeks: 17.4.0 on 2026-08-06 (seven releases, through 17.4.6) and 17.5.0 on 2026-09-17 (17.5.4 on 2026-10-08).

> **Note:** These lifespans are observed from the published changelogs, not a stated guarantee. Confirm the supported window for your line before planning around it.

---

## 4. Finding the version you are running

| Method | Where | Who can use it |
|---|---|---|
| Page footer | Bottom of REDCap pages for logged-in users — displays the version number. Survey pages show only "Powered by REDCap", without a version | All users |
| Control Center home | The main Control Center page states the current version and can list newer versions available to upgrade to (see below) | Administrators |
| API | The **Export REDCap Version** method returns the version string as plain text — see [RC-API-44 — Export REDCap Version API](RC-API-44_Export-REDCap-Version.md) | Any user with an API token |

The list of available updates on the Control Center home page is shown only to administrators with upgrade rights, and only when the server can make outbound web requests to check for new versions. On 17.x it is split into LTS and Standard versions, with links to each changelog and a banner when a security or critical release is available. It also indicates your line indirectly: the upgrade buttons for versions on your own line are green, and versions that exist only on Standard are marked "(only for Standard Release)".

> **Version caveat (16.0 LTS):** On 16.0.x the list of available updates appears only when one-click Easy Upgrade is possible on your server. If it is not shown, check the changelog for your line manually.

The footer and API return a bare version number without naming the line. To determine your line, compare against the branch points in Section 3.1, check the Control Center update list on 17.x, or check whether your instance receives new features between releases — if the feature set never changes, you are on LTS.

> **Important:** On 17.x the Control Center update list also offers Standard releases to LTS installs. Check which line a version belongs to before clicking its upgrade button, or you may move an LTS instance onto Standard by accident.

---

## 5. Choosing a line

The decision belongs to whoever owns the institutional instance, and it is normally made once and revisited rarely.

**Reasons to run LTS:**

- The instance supports research under regulatory obligations where a changing feature set creates validation burden — 21 CFR Part 11 environments are the usual case.
- Local validation, SOP or training material must be re-checked whenever behaviour changes, making frequent functional change genuinely expensive.
- Support staff need the UI to stay put so documentation and training remain accurate.

**Reasons to run Standard:**

- Users need features soon after release rather than up to six months later.
- The institution wants access to newly introduced capability without waiting for the next branch point.
- There is no validation regime that makes functional change costly.

> **Important:** The choice affects how long you wait for a feature, not whether you receive security fixes. Both lines are patched in parallel. Choosing LTS is not a decision to be less current on security, and choosing Standard does not mean accepting unpatched risk.

> **Institution-specific:** *[Record here which line this institution's production, test and development instances run, who owns the upgrade decision, and the expected lag between a release being published and being applied locally. Leave blank until confirmed with the local REDCap administration team.]*

---

## 6. Reading the changelog

The changelog is the authoritative record of what a version contains, published separately for each line. Every entry carries a **release date**, a **version**, a **type** and a **severity label**, followed by a description.

### 6.1 Entry types

| Type | Meaning | Documentation impact |
|---|---|---|
| `New Feature` | Capability that did not previously exist | High — may need new documentation |
| `Improvement` | Existing capability made better | Moderate — often changes described behaviour |
| `Change` | Behaviour deliberately altered | Moderate to high — can invalidate existing guidance |
| `Bug fix` | Defect repaired | Usually none |
| `Major bug fix` | Defect with significant impact repaired | Sometimes high — may define a window when documented behaviour did not hold |

### 6.2 Security severity grades

| Grade | Typical response |
|---|---|
| `Critical security fix` | Apply as soon as practical. Historically these have included Remote Code Execution issues. |
| `Major security fix` | Apply promptly. |
| `Medium security fix` | Apply in the normal cycle. |
| `Minor security fix` | Apply in the normal cycle. |

### 6.3 Provenance statements

Some entries state when a defect was introduced — *"Bug emerged in REDCap 17.2.0"* or *"Bug exists in REDCap 15.0.0 and higher."* These are the most useful sentences in the changelog. They let you determine whether **your** instance was ever affected, and therefore whether you need to go back and check your own data.

> **Note:** Where an entry gives no provenance, the fix version tells you only when the defect was repaired — never when it started. Do not infer an affected range from a fix version alone.

---

## 7. Patching practice

Running an unpatched instance is the largest controllable risk an institution carries with REDCap, and it compounds silently.

- **Security fixes ship in most releases, on both lines simultaneously.** Staying near the head of your line is the single most effective control available.
- **Most vulnerabilities require an authenticated user.** This is not reassurance. In a typical REDCap instance, the authenticated population is large — every study team member across every project. A handful of issues have been exploitable by unauthenticated survey participants. The clearest example is the 2026-09-09 critical fix (Standard 17.4.4 / LTS 17.3.10 / LTS 16.0.49): remote code execution through survey passthrough routing, present since 13.3.0, exploitable by anyone holding a valid survey hash — which every survey link contains.
- **Remove old version directories from the server.** REDCap has explicitly flagged that leaving prior version directories in place keeps known vulnerabilities reachable. Current releases on all three lines (16.0 LTS, 17.3 LTS and 17.6 Standard) refuse calls to survey and API endpoints that contain a version directory in the URL, and redirect many other requests to the current version, but the old files stay on disk until you delete them.
- **Check upgrade prerequisites before planning a jump.** Minimum PHP version and database charset requirements have both changed, and either can block an upgrade — see [RC-INFRA-01 — Self-Hosting a Private REDCap Instance for Development, Testing & Validation](RC-INFRA-01_Self-Hosting-a-Private-REDCap-Instance.md).
- **Read the changelog between your version and your target**, not just the target's entry. A multi-version jump accumulates changes, and provenance statements in intermediate releases may tell you to go re-check data.

### 7.1 Recent critical and major security fixes

The 17.4.2 → 17.5.4 window (2026-08-20 to 2026-10-08) carried an unusually heavy run: **1 critical and 17 major** security fixes. Each shipped on Standard, the current LTS line and the 16.0.x LTS line on the same day.

| Fixed in (Std / LTS / 16.0 LTS) | Grade | Issue | Who could exploit |
|---|---|---|---|
| 17.4.4 / 17.3.10 / 16.0.49 | **Critical** | Remote code execution via survey passthrough routing (13.3.0+) | **Anyone with a valid survey hash** — no login |
| 17.4.4 / 17.3.10 / 16.0.49 | Major | Control Center POST tampering could switch on the Database Query Tool and other protected settings | Admins with configuration rights |
| 17.4.4 / 17.3.10 / 16.0.49 | Major | Stored XSS in BioPortal ontology search (6.7.0+) | Users with Project Design |
| 17.4.5 / 17.3.11 / 16.0.50 | Major | Deterministic AES-CBC IV in the encryption helper; predictable project salts; weak MyCap code randomness | Attackers able to infer related values |
| 17.4.5 / 17.3.11 / 16.0.50 | Major | Legacy document-hash formats still accepted on file download and image endpoints | Anyone who could obtain a document ID and legacy hash |
| 17.4.5 / 17.3.11 / 16.0.50 | Major | Project XML API export bypassed the full-export check | Authenticated users with limited export rights |
| 17.4.5 / 17.3.11 / 16.0.50 | Major | Hook-loader file inclusion via `hook_functions_file` | Depends on deployment |
| 17.5.1 / 17.3.14 / 16.0.52 | Major | Fail-open `SUPER_USER` check could grant full admin rights | Unauthenticated or improperly initialised requests |
| 17.5.1 / 17.3.14 / 16.0.52 | Major | 2FA authenticator secrets generated from a non-cryptographic random source (all versions) | Attackers targeting TOTP |
| 17.5.1 / 17.3.14 / 16.0.52 | Major | Two MyCap SQL injections (13.0.0+); further Control Center configuration tampering | Authenticated users / config admins |
| 17.5.4 / 17.3.18 / 16.0.55 | Major | SSRF in content fetching; project-settings authorization weakness; stored XSS in record-locking text; PHP-type upload block | Authenticated users |
| 17.5.7 / 17.3.21 / 16.0.57 | Major | Project XML API export ignored per-instrument export rights when the user had Full Data Set rights on any one instrument | Authenticated users with API Export and mixed per-instrument export rights |

Two consequences reach beyond patching:

- The 17.4.5 / 17.3.11 document-hash fix is what **broke legacy image and file links** created before 15.7.3 — see [RC-CC-02 — Control Center: General System Configuration](RC-CC-02_Control-Center-General-Configuration.md), Fix Legacy Image/File URL. The upgrade to 17.5.4 Standard / 17.3.18 LTS / 16.0.55 LTS repairs those links automatically.
- The 2FA fix changes how **new** secrets are generated; secrets created before it stay weak until replaced. **Regenerate existing authenticator secrets after upgrading** — see [RC-CC-03 — Control Center: Security & Authentication](RC-CC-03_Control-Center-Security-and-Authentication.md) §3.1 for the procedure.

> **Important:** Because LTS lines carry an older version prefix, an LTS instance can look alarmingly out of date to someone who does not know the release model. Judge currency by how far behind the head of your own line you are — not by comparing against a Standard version number.

---

## 8. Common Questions

**Q: What REDCap version am I running?**

**A:** Look at the footer of any REDCap page. Administrators can also see it on the Control Center home page, and any user with an API token can call the Export REDCap Version method — see [RC-API-44 — Export REDCap Version API](RC-API-44_Export-REDCap-Version.md). Note that none of these names the release line you are on; compare against the branch points in Section 3.1 to work that out. On 17.x, the Control Center update list gives an indirect hint: upgrade buttons for your own line are green, and Standard-only versions are marked "(only for Standard Release)".

**Q: What is the difference between REDCap LTS and Standard?**

**A:** Standard receives new features, improvements, changes and fixes. LTS is branched from a Standard release and then receives fixes only — its feature set is frozen at the branch point. Both receive security fixes in parallel, usually on the same day. A new LTS line is cut roughly every six months.

**Q: Our REDCap is on 16.0.47 and another institution is on 17.4.1. Are we badly out of date?**

**A:** Not necessarily. Those two versions shipped on the same day and contained the same security fix. 16.0.47 is an LTS release; 17.4.1 is Standard. You have fewer features, but you are not behind on patches. What matters is the gap between your version and the head of *your own* line.

**Q: Why can't I find a feature that the documentation describes?**

**A:** Three likely reasons, in order. First, you may be on an LTS line branched before the feature existed — check the article's `Requires` field against your version. Second, the feature may require a REDCap+ subscription — see [RC-PLUS-01 — REDCap+: Overview and Subscription](RC-PLUS-01_REDCap-Plus-Overview-and-Subscription.md). Third, it may be disabled at the system level by your administrators.

**Q: Should we switch from Standard to LTS, or the other way around?**

**A:** It depends on whether functional change is expensive for you. If you operate under validation or regulatory obligations where every behaviour change triggers re-validation, LTS is designed for exactly that. If your users need features promptly and you have no validation regime, Standard suits better. It is not a decision about security — both lines are patched in parallel. Because REDCap cannot move to a lower version, LTS to Standard is possible at any time, but Standard to LTS has to wait until an LTS release numbered higher than your current version exists.

**Q: How often do we need to upgrade?**

**A:** Releases appear on both lines roughly weekly, but few institutions apply every one. A common approach is to apply security releases promptly according to their severity grade and batch the rest into a regular maintenance window. What you should avoid is falling far enough behind that a future upgrade becomes a large, risky jump across accumulated prerequisites.

**Q: How do I tell whether a bug ever affected our data?**

**A:** Look for a provenance statement in the changelog entry — "Bug emerged in REDCap X" or "Bug exists in REDCap X and higher." Compare that range against the versions your instance has actually run. If your instance was never on an affected version, no action is needed. If it was, the entry description usually indicates what to re-check.

---

## 9. Common Mistakes & Gotchas

**Comparing version numbers across release lines.** Treating 16.0.47 as older than 17.0.0 because the number is lower. The two lines number independently, and an LTS release can ship the same day as a Standard release with a much higher number. Always establish which line a version belongs to before drawing any conclusion about currency. When quoting a version anywhere — a ticket, an email, a KB article — name the line alongside it.

**Assuming LTS means "not patched as often."** LTS receives security fixes in parallel with Standard, typically on the same day. What LTS withholds is new features, not fixes. Institutions sometimes move off LTS for the wrong reason, believing they are improving their security posture when they are only accepting more functional churn.

**Inferring when a bug started from the version that fixed it.** A fix in 17.1.2 does not mean the defect appeared in 17.1.1 — it may have existed for years. Only an explicit provenance statement establishes the affected range. Guessing produces false confidence in exactly the situation where you most need accuracy: deciding whether your own data was affected.

**Letting the gap to the head of your line grow.** Skipping releases is normal; skipping them indefinitely is not. Upgrade prerequisites accumulate — minimum PHP versions and database charset requirements have both changed — so a long-deferred upgrade becomes a multi-step project rather than a maintenance task. Deferring also means every intermediate security fix remains unapplied.

**Leaving old version directories on the server after upgrading.** The upgrade succeeds and the instance works, so the old directories are easy to forget. They stay on disk and carry the vulnerabilities that were fixed by upgrading; current versions block or redirect many requests to them, but deleting them is the only sure fix.

---

## 10. Related Articles

- [RC-INFRA-01 — Self-Hosting a Private REDCap Instance for Development, Testing & Validation](RC-INFRA-01_Self-Hosting-a-Private-REDCap-Instance.md) — install and upgrade mechanics, PHP and database prerequisites
- [RC-INFRA-02 — Self-Hosting REDCap on a Synology NAS with Docker Compose](RC-INFRA-02_Self-Hosting-REDCap-on-Synology-Docker.md) — platform-specific deployment, including known-bad install versions
- [RC-API-44 — Export REDCap Version API](RC-API-44_Export-REDCap-Version.md) — retrieving the version programmatically
- [RC-CC-23 — Backup Options](RC-CC-23_Backup-Options.md) — what to secure before an upgrade
- [RC-PLUS-01 — REDCap+: Overview and Subscription](RC-PLUS-01_REDCap-Plus-Overview-and-Subscription.md) — features gated by subscription rather than by version
- [RC-CC-02 — Control Center: General System Configuration](RC-CC-02_Control-Center-General-Configuration.md) — system-level settings referenced when checking version and upgrade status
