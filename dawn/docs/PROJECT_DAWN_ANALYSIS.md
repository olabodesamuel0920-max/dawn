# Project Dawn (`Dawn - Writer - Finance`) — Complete Analysis

Source Loom Recording: <https://www.loom.com/share/abe7f2e9485b48d88c2f58b154cf14d8>
- **Title:** `Solomon - 26 November 2026`
- **Creator:** `Samuel Olabode`
- **Upload Timestamp:** `2026-11-26T12:27:16.816Z`
- **Duration:** `24:09` (`PT1448.581S`)
- **Audio / Transcript:** None (`This video does not have any audio, so a transcript cannot be generated.`)
- **Linked Session on Loom Page:** `Solomon` → `https://remotedesktop.google.com/access/session/a6affc06-85bd-47ee-720c-047f4dae0ebb`

---

## 1. Offer & Onboarding Status (`work.mercor.com`)

Observed on `work.mercor.com/offer/v2/job_AAABoNWes3lc7uDZ_KpGTLka` (`2:38 – 3:43`):

- **Role:** `Dawn - Writer - Finance` (`Hourly Contract`, received ~8 hours prior to recording)
- **Recipient shown in Onboarding Document (`3:21`):** *Welcome to Project Dawn, Solomon Ampofo!*
- **Terms (`2:38`):**
  - **Start date:** `November 26, 2026`
  - **Pay:** `$95.00 / hour`
  - **Location:** `Fully remote`
  - **Payout cadence:** `Weekly`
  - **Weekly cap:** **`0.1 hours`** *(important to verify before logging extended work—often indicates an initial onboarding/trial cap until first approval)*
- **Verification & Integrations (`2:38` & `3:43`):**
  - **Identity verified** (completed)
  - **Background check passed** (completed)
  - **Okta:** `Active` — `Google Workspace` (`Provisioned`), `Slack` (`Provisioned`)
  - **Insightful:** `Active` (*Time tracking & productivity*)
  - **Payments:** `Connected` (*Weekly payouts via Stripe*, with `Reset` button)
- **Signed Documents (`3:43`):**
  - `Mercor Terms of Work` (`Previously signed on 10/20/2026`)
  - `CIIAA` (`Previously signed on 10/20/2026`)
- **Support Contact (`3:21`):** `support@mercor.com`

Screenshots:
- [12_offer_page_top_rate_cap_2m38s.png](../screenshots/12_offer_page_top_rate_cap_2m38s.png)
- [13_offer_page_onboarding_doc_3m21s.png](../screenshots/13_offer_page_onboarding_doc_3m21s.png)
- [14_offer_page_integrations_docs_3m43s.png](../screenshots/14_offer_page_integrations_docs_3m43s.png)

---

## 2. Project Dawn Setup Guide (`0:11 – 2:22` Embedded Video)

The embedded `Project Dawn Setup Guide, Tools Overview` (`2:10`) outlines the exact purpose and tool stack:

### What You Do on Dawn (`0:11`, `0:38`)
- **Objective:** `Train a frontier AI model` by performing `Real-world work in your field` (Finance).
- **Format:** Experts *"in different fields use MacBooks to complete complex, real-world work"* *"while narrating what you're doing, where you're doing it, and why."*
- In this recording, the user connects from Windows via Chrome Remote Desktop (`Solomon`) to a **macOS** machine for work.

### The 4 Core Tools
1. **Okta (`c-mercor.okta.com`) — `0:54`, `1:09`, `1:15`, `1:48`**
   - Mercor's single sign-on (SSO) hub.
   - **Critical Sign-In Rule (`1:09`):** *"Make sure to use your personal email, not your `@mercor.expert` address."* (Same login email as `work.mercor.com`.)
   - **Okta `My Apps` tiles (`1:15`):** `Slack Enterprise`, `Google Workspace Mail`, `Google Workspace Drive`, `Google Workspace Calendar`, `Studio`, `Google Workspace Sites`.
   - **Provisioning Note (`1:48`):** *"If a tool isn't showing up or you can't access it yet, give it a little time and refresh your page."*

2. **Studio (`M Studio`) — `1:24`, `2:03`**
   - *"This is where you'll develop task ideas, submit your work, and receive feedback from reviewers."*
   - **Left Sidebar Navigation:**
     - `Project Guide`
     - `Announcements`
     - `Dashboards`
     - `Available to claim`
     - `My tasks`
     - `Weekly Leaderboard`
     - `Tasks`
     - `Worlds`
     - *(Inside a task: `History` log showing status transitions)*
   - **5-Step Task Workflow (`2:03`, e.g., `Task grpg6b0f` / `Idea Draft`):**
     1. `Welcome to Project Dawn!` — *"We're so excited to have you on board! You've been selected to join Project Dawn as an expert in your field. Here in Studio, you'll plan your task idea, prepare for your recording doing real expert work on your Mac, and submit it for review."*
     2. `Dawn Basics`
     3. `Create your idea`
     4. `Set up your tech`
     5. `Before you record`
   - **Right Sidebar:** `REVIEW FEEDBACK`, `AUDIT FEEDBACK`, and `Reviewer comments`.

3. **Slack — `1:31`**
   - Core Project Dawn channels shown:
     - `#project-dawn-announcements`
     - `#project-dawn-general`
     - `#project-dawn-help`

4. **Insightful (`Workpuls`) — `1:40`**
   - *"Insightful is the app you'll use to track your working time on Dawn."*

Screenshots:
- [01_dawn_setup_what_youll_do_0m11s.png](../screenshots/01_dawn_setup_what_youll_do_0m11s.png)
- [04_dawn_setup_okta_personal_email_rule_1m09s.png](../screenshots/04_dawn_setup_okta_personal_email_rule_1m09s.png)
- [05_dawn_setup_okta_my_apps_1m15s.png](../screenshots/05_dawn_setup_okta_my_apps_1m15s.png)
- [06_dawn_setup_studio_overview_1m24s.png](../screenshots/06_dawn_setup_studio_overview_1m24s.png)
- [07_dawn_setup_slack_channels_1m31s.png](../screenshots/07_dawn_setup_slack_channels_1m31s.png)
- [08_dawn_setup_insightful_timer_1m40s.png](../screenshots/08_dawn_setup_insightful_timer_1m40s.png)
- [10_dawn_setup_ready_5_steps_2m03s.png](../screenshots/10_dawn_setup_ready_5_steps_2m03s.png)

---

## 3. Mercor Docs — Key Operational Rules Reviewed (`4:00 – 24:09`)

### Okta Access (`4:00 – 11:02`)
- **URL:** `talent.docs.mercor.com/how-to/okta-access` (plus live setup on `mercor.okta.com` at `7:50–9:55`, landing on `mercor.okta.com/app/UserHome`).
- **Username = Email:** Personal email tied to `work.mercor.com`.
- **SSO Scope:** Slack, RL Studio, and Google Workspace (`@mercor.expert` email, Drive, Calendar); Insightful SSO also authenticates via Okta.
- **Passkey / Chrome:** Recommends Google Chrome with Sync enabled for saving FIDO2 passkeys; **do not use a VPN** during setup.

### Insightful Time Tracking (`14:38 – 15:09`)
- **URL:** `talent.docs.mercor.com/how-to/use-insightful`
- **Download:** App is named **`Workpuls`** (`https://app.insightful.io/#/token/download`) — do not wait for an invite email.
- **Two-Login Gotcha (`14:52`):**
  - In the **Insightful (`Workpuls`) desktop app:** Click **Continue with SSO** and enter your **`@mercor.expert`** email.
  - In the **Okta browser login popup:** Enter your **personal email** and **Okta password** (entering `@mercor.expert` here rejects your login).
- **Contract Review Note (`14:58`):** If a contract is still in review, Insightful stays disabled and turns on automatically once review finishes.

### Project Onboarding & Payments (`11:44 – 12:08`, `18:45 – 19:35`)
- **URLs:** `talent.docs.mercor.com/how-to/work-trial` and `talent.docs.mercor.com/working/project-onboarding`
- **Offer Acceptance:** Signing the Offer Letter unlocks remaining checklist documents (`Worker Agreement / Terms of Work`, `CIIAA`, `tax form`); you must tick the profile-confirmation checkbox before signing.
- **Stripe / Wise Rules (`19:35`):**
  - Initial payout through **Stripe** is subject to a **mandatory 7-day hold period**; bank deposit takes **3–7 business days** after Stripe confirmation.
  - Use the **identical legal name** across your Offer, Stripe/Wise, and bank account.
  - Wise is the fallback only when Stripe is unavailable in a country.

### RL Studio (`20:03 – 21:32`)
- **URL:** `talent.docs.mercor.com/working/rl-studio-rls`
- **Account Identity Check (`20:03`):**
  - Check your avatar/name in the **bottom-left** of Studio.
  - If the wrong email is active: Avatar → `Manage account` → `Email Addresses` → ensure `@mercor.expert` is set as **Primary** (otherwise projects may not appear even when provisioned).
- **Worlds (`20:21`):**
  - A *world* is a workspace scoped by Domain (e.g., Biology, Finance, Engineering), Task type, and Review structure.
  - Always select the correct world under `Tasks` **before** claiming or creating a task.
- **Create-Based Projects & Task Gate (`21:07`):**
  - Create a new task → Fill in required fields → Submit for review.
  - **Critical Rule:** *"Until your initial assignment receives approval, proceed exclusively with **one task at a time** unless directed otherwise by your project lead."*
  - Track feedback under `Tasks` or `My Tasks` (via `Dashboards`) filtered by `Approved` / `Rejected` / `In Review`.

### Background Checks, AI & Data Usage, Taxes (`22:31 – 24:00`)
- **Background Checks (`23:13`):** Certn takes ~5–7 business days (Zinc varies by country); a cleared background check stays valid for **5 years** across projects.
- **AI & Data Usage (`22:31 – 22:43`):** Uploaded/generated data and account data are used for job matching, interviews, payouts, compliance, and communication; human reviewers may assess interview/matching performance for model improvement (not hiring decisions).
- **Tax Overview (`23:50 – 24:00`):** US citizens/residents complete **W-9** (Form 1099-NEC via Stripe if earnings exceed `$600`); non-US contractors complete **W-8BEN** (no US tax form issued; report locally).

### LLM Usage Policy (`23:33 – 23:40`)
- **URL:** `talent.docs.mercor.com/policies/llm-usage`
- **Allowed (`23:33`):**
  - Checking grammar and diction.
  - Subtly refining phrasing and tone **provided the fundamental ideas and structure remain your own**.
  - *Warning:* *"Please refrain from requesting LLMs to entirely rewrite your responses, as this frequently yields generic and monotonous content that may be readily identified as artificial."*
- **Prohibited (`23:35`):**
  - Assessing or evaluating the quality of model-generated responses.
  - Providing justifications or explanations for writing purposes (*"The objective is to assess your own reasoning, rather than an artificial intelligence's interpretation of it."*).
  - Predicting code behavior or runtime results.
  - *Warning:* *"Submissions that are evidently produced by artificial intelligence will be identified and flagged accordingly."*
- **Final Reminder:** *"Preserve your authentic voice, be original, and employ AI solely for assistance—not as a replacement."*

---

## 4. Full Timestamp Map (`0:00 – 24:09`)

| Timestamp | Topic / Page Shown Inside Recording |
|---|---|
| `0:06 – 2:27` | Embedded video: *Project Dawn Setup Guide, Tools Overview* (`What you'll do on Dawn`, `Okta`, `Studio`, `Slack`, `Insightful`) |
| `2:33 – 3:44` | `work.mercor.com` offer page: *Dawn - Writer - Finance* (`$95.00/hr`, `0.1h` cap, integrations & signed docs) |
| `4:00 – 7:11` | Mercor Docs: *Okta Access* (`Overview`, `How it works`, `VPN` & `FIDO2 Passkey` notes) |
| `7:50 – 9:55` | Live `mercor.okta.com` setup → `mercor.okta.com/app/UserHome` (*My Apps Dashboard*) |
| `10:19 – 11:02` | Mercor Docs: *Okta Access* (`Resetting Password and MFA`) |
| `11:44 – 12:08` | Mercor Docs: *Accept Work Trials* (`Work trial acceptance process`, `Payment setup & timeline`) |
| `12:39 – 14:06` | Mercor Docs: *Apply for a Job*, *Create Your Account*, *Take Assessments* |
| `14:38 – 15:09` | Mercor Docs: *Use Insightful* (SSO two-login rule, contract-review note, FAQs) |
| `15:12 – 15:43` | Mercor Docs: *Use Island* |
| `16:27 – 17:45` | Mercor Docs: *Use Mercor Academy* & *Project Offboarding* |
| `18:17 – 19:35` | Mercor Docs: *Project Onboarding* (`Offer page overview`, `Offer acceptance process`, `Payment method`) |
| `20:03 – 21:32` | Mercor Docs: *RL Studio (RLS)* (`Email identity check`, `Worlds`, `Create-based projects`, `Approved tasks`) |
| `22:20 – 22:44` | Mercor Docs: *AI & Data Usage* |
| `23:13 – 23:16` | Mercor Docs: *Background Check* |
| `23:29 – 23:40` | Mercor Docs: *LLM Usage Policy* (`What you can do`, `What you cannot do`, `Final Reminder`) |
| `23:44 – 24:09` | Mercor Docs: *Taxes / Tax Overview* (W-9 vs W-8BEN) & Loom end screen |
