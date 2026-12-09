# VOOL skills

Skills for [VOOL](https://github.com/Parad0x-Labs/vool), written by the VOOL team. A skill is a page of written
instructions that teaches VOOL one kind of task, such as answering an email, planning a week or checking a
message for a scam. Skills hold text only: no programs, scripts or downloads.

Skills teach; plugins add tools. Need code or a service connection instead of written instructions? That is
a plugin, in its own repository: [Parad0x-Labs/vool-plugins](https://github.com/Parad0x-Labs/vool-plugins).
Plugins are planned for VOOL 0.8, not released yet.

A skill never changes VOOL's own settings, spending limits or approvals. Skills that use VOOL tools (email,
notes, files, the browser and others) still go through those tools' own settings and approvals.

**[Add a skill to your VOOL](#add-a-skill-to-your-vool) · [Skills (70)](#skills-70) ·
[Make a skill](#make-a-skill) · [Contributing](CONTRIBUTING.md) · [For coding agents](AGENTS.md)**

## Add a skill to your VOOL

There are two ways. The first needs an Eyebrow key; the second needs nothing extra.

### From Skills & Plugins

1. In the VOOL sidebar, open **Home > Skills & Plugins**. **Browse** lists VOOL's own skills first. These
   are the text-only skills below, in the version that came with your VOOL.
2. Open a skill. Before anything is installed, VOOL sends the skill's text to Eyebrow, a separate scanning
   service, for one scan. Add your Eyebrow key in **Settings > API Keys** first. Without it, VOOL says
   *Add your Eyebrow key in Settings → API Keys first.* Each scan uses your Eyebrow allowance.
3. Press **Scan with Eyebrow**. **Run local check** is a free check on your own computer. It can run
   beside the scan, but it does not replace it.
4. Read the report, then press **Accept and enable**.

To see this repository as it is today, paste `https://github.com/Parad0x-Labs/vool-skills` into the search
box (*Search skills, plugins or paste a GitHub repository…*) and press Enter. Open a skill, press **Check
compatibility**, then **Download and scan**.

Each skill folder here also holds the skill's pictures (`assets/icon.png` and `assets/banner.png`). VOOL's
GitHub check counts those as extra files, so for a skill from this repository it shows *This skill includes
supporting files or scripts.* Until VOOL's check accepts the pictures, add these skills from **Browse** or as a
zip, below.

Planned for VOOL 0.8, not released yet: skills from GitHub are checked on your device, with no key needed,
and a scanner plugin can add a second check.

Skills that use VOOL tools (the ones with a tool in the **Uses** column) can't be added from GitHub: VOOL
shows *This skill declares a host-specific tool list that needs a VOOL mapping.* VOOL lists them in the
**Skill Codex** tab ([Skills and plugins](https://github.com/Parad0x-Labs/vool/blob/main/docs/guides/skills-and-plugins.md)),
or add them as a zip, below.

### As a zip, in chat

This works for every skill here, with or without tools, and needs no key.

1. Download the skill's two files, `SKILL.md` and `LICENSE`, into a folder named after the skill, for
   example `inbox-triage/`.
2. Zip that folder (`zip -r inbox-triage.zip inbox-triage`). The zip may hold only `SKILL.md`, a `LICENSE`
   and a `README.md` or `README.txt`. VOOL refuses any other file.
3. In a VOOL chat, attach the zip and say `import this skill`. VOOL shows you the skill first. It is not on
   yet.
4. Say `turn it on` and click **Allow once**. VOOL replies *Added the skill "Inbox triage". It is on from
   your next message.*

More on this in [Make your own skill](https://github.com/Parad0x-Labs/vool/blob/main/docs/guides/make-your-own-skill.md)
(in VOOL 0.8 and later), steps 8 and 9.

## Skills (71)

51 skills are text only. 20 use VOOL tools; the **Uses** column names them.

### Writing

| Skill | What it does | Uses |
|---|---|---|
| [Blog post builder](skills/blog-post-builder/SKILL.md) | Turn your points and notes into a structured blog post: outline first, then a full draft in your voice. | Text only |
| [Cover letter writer](skills/cover-letter-writer/SKILL.md) | Write a short cover letter from your CV and the job post, in your own voice. | Text only |
| [CV tailor](skills/cv-tailor/SKILL.md) | Match your CV to a job post: what to highlight, what to reword and what is missing. | Text only |
| [Email reply](skills/email-reply/SKILL.md) | Draft a clear, polite reply to an email or customer message you paste, in the tone you choose. | Text only |
| [Inbox triage](skills/inbox-triage/SKILL.md) | Sort recent emails by what needs you, and prepare reply drafts for you to check. Sends nothing. | Email |
| [Newsletter writer](skills/newsletter-writer/SKILL.md) | Turn this week's updates into a short, readable newsletter issue with a clear subject line. | Text only |
| [Proofread](skills/proofread-plain/SKILL.md) | Fix spelling, grammar and unclear sentences in your text and list what changed. | Text only |
| [Social post drafts](skills/social-post-drafts/SKILL.md) | Turn your idea or update into three short post drafts of different lengths. | Text only |
| [Translate, keep the tone](skills/translate-keep-tone/SKILL.md) | Translate your text into another language while keeping its tone and meaning. | Text only |

### Productivity

| Skill | What it does | Uses |
|---|---|---|
| [Meeting agenda](skills/meeting-agenda/SKILL.md) | Build a timed meeting agenda from your goal, attendees and topics. | Text only |
| [Notes digest](skills/notes-digest/SKILL.md) | Pull together your recent notes into a weekly digest of decisions, open loops and ideas. | Notes |
| [Notes to actions](skills/notes-to-actions/SKILL.md) | Turn messy notes into a short summary and a clear list of next steps. | Text only |
| [Weekly plan](skills/weekly-plan/SKILL.md) | Turn your tasks and fixed commitments into a realistic plan for the week, or for today. | Text only; Calendar and Reminders if on |

### Research & learning

| Skill | What it does | Uses |
|---|---|---|
| [Claim check](skills/claim-check/SKILL.md) | Break a claim or article you paste into checkable statements and what evidence would settle each. | Text only |
| [Plain explainer](skills/plain-explainer/SKILL.md) | Explain a hard text you paste in plain words, with key terms and a one-line takeaway. | Text only |
| [Research brief](skills/research-brief/SKILL.md) | Research a question across sources, cite each one and save a short brief you can come back to. | Web search, Notes |
| [Study flashcards](skills/study-flashcards/SKILL.md) | Make flashcards and a self-test from your study notes, or a study pack from a chapter you paste. | Text only |

### Coding

| Skill | What it does | Uses |
|---|---|---|
| [Bug report writer](skills/bug-report-writer/SKILL.md) | Turn a problem description and error output into a clear, reproducible bug report. | Text only |
| [Build log reader](skills/build-log-reader/SKILL.md) | Read a build or deploy log you paste and explain where and why it failed. | Text only |
| [README writer](skills/readme-writer/SKILL.md) | Draft a README for your project from its purpose, setup steps and usage you describe. | Text only |
| [SQL explainer](skills/sql-explainer/SKILL.md) | Explain what a SQL query does, step by step, and point out likely mistakes. | Text only |

### Business

| Skill | What it does | Uses |
|---|---|---|
| [Contract summary](skills/contract-summary/SKILL.md) | Summarize a contract or agreement you paste in plain words and flag points to ask about. | Text only |
| [Follow-up planner](skills/follow-up-planner/SKILL.md) | Turn your call or meeting notes into next steps and a polite follow-up sequence. | Text only |
| [Job post writer](skills/job-post-writer/SKILL.md) | Write a fair, clear job post from the role details you give. | Text only |
| [Outreach writer](skills/outreach-writer/SKILL.md) | Write a short, personal first message to a prospect from your offer and what you know about them. | Text only |
| [PDF document review](skills/pdf-document-review/SKILL.md) | Read a PDF you name and give a plain summary, key dates and amounts, and questions to ask. | PDF reading |
| [Social media manager](skills/social-manager/SKILL.md) | Learns your product, studies accounts you admire, then plans, drafts and tracks your daily posts. You post; it never does. | Notes, X trends |

### Money & crypto

| Skill | What it does | Uses |
|---|---|---|
| [Budget from spending](skills/budget-from-spending/SKILL.md) | Sort the spending you paste into categories and suggest a simple monthly budget. | Text only |
| [Invoice writer](skills/invoice-writer/SKILL.md) | Write a clear invoice from your work details, with totals checked line by line. | Text only |
| [Price data reader](skills/price-data-reader/SKILL.md) | Describe what the price figures you paste show, without predictions or advice. | Text only |
| [Locker Free](skills/kalshi-polymarket-locker/SKILL.md) | Look up a Kalshi or Polymarket market and see what an order would really cost after fees. Read-only, no account. | Web search |
| [Receipt organizer](skills/receipt-organizer/SKILL.md) | Turn receipts you paste into a tidy, dated list with totals by category. | Text only |
| [Tax notes organizer](skills/tax-notes-organizer/SKILL.md) | Organize your income and expense notes into a tidy list to bring to a tax professional. | Text only |
| [Transaction explainer](skills/transaction-explainer/SKILL.md) | Explain in plain words what a crypto transaction or wallet message you paste means. | Text only |
| [Wallet explainer](skills/wallet-explainer/SKILL.md) | Explain your VOOL wallet's balance, limits and pending payments in plain words. Read-only. | Wallet (read-only), Chain data |

### Data & analysis

| Skill | What it does | Uses |
|---|---|---|
| [Chart picker](skills/chart-picker/SKILL.md) | Suggest the clearest chart for your data and question, and how to label it. | Text only |
| [CSV insights](skills/csv-insights/SKILL.md) | Read a CSV file you name and report totals, trends and oddities with the exact numbers checked. | Your files, Sandbox |
| [Data cleanup plan](skills/data-cleanup-plan/SKILL.md) | Look at sample rows you paste and list the cleanup steps your data needs. | Text only |
| [Formula helper](skills/formula-helper/SKILL.md) | Write or explain a spreadsheet formula for what you describe, with a worked check. | Text only |
| [Report outline](skills/report-outline/SKILL.md) | Turn your findings and numbers into a short report outline with key points first. | Text only |

### Creative

| Skill | What it does | Uses |
|---|---|---|
| [Brand kit ideas](skills/brand-kit-ideas/SKILL.md) | Get name, colour, type and mood ideas for your brand or project from a short brief. | Text only |
| [Creative series](skills/creative-series/SKILL.md) | Keeps a character, look and story consistent across a series of images and videos you make. | Saved sets, Images, Video |
| [Image prompt builder](skills/image-prompt-builder/SKILL.md) | Turn your idea into a detailed image prompt, and make the picture when you say go. | Text only; Images if on |
| [Short video script](skills/short-video-script/SKILL.md) | Write a short video script with scenes, narration and on-screen text from your idea. | Text only |
| [Slide design plan](skills/slide-design-plan/SKILL.md) | Plan a clear slide deck: one message per slide, layout, visuals and speaker notes. | Text only |
| [Song lyrics starter](skills/song-lyrics-starter/SKILL.md) | Help you write original song lyrics from your theme, mood and structure. | Text only |

### Personal & home

| Skill | What it does | Uses |
|---|---|---|
| [Bill explainer](skills/bill-explainer/SKILL.md) | Explain a bill or statement you paste, line by line, and flag charges worth asking about. | Text only |
| [Buying checklist](skills/buying-checklist/SKILL.md) | Work out what matters for a purchase and compare the options you are considering. | Text only |
| [Chore rota](skills/chore-rota/SKILL.md) | Share household chores fairly across the people and days you list. | Text only |
| [Contacts tidy-up](skills/contacts-tidy/SKILL.md) | Find duplicate or messy contacts and prepare clean-up changes for you to approve. | Contacts |
| [Formal request letter](skills/formal-request-letter/SKILL.md) | Write a clear, polite letter to a landlord, insurer, school or service asking for what you need. | Text only |
| [Gentle workout plan](skills/gentle-workout-plan/SKILL.md) | Build a simple weekly exercise plan that fits your time, space and starting level. | Notes |
| [Habit builder](skills/habit-builder/SKILL.md) | Set up one small habit with a realistic plan and weekly check-ins you can come back to. | Notes |
| [Meal plan from pantry](skills/meal-plan-from-pantry/SKILL.md) | Plan simple meals from the food you already have, plus a short shopping list. | Text only |
| [Return and refund helper](skills/return-refund-helper/SKILL.md) | Prepare a return or refund request from your order details, with the right tone and facts. | Text only |
| [Trip packing list](skills/trip-packing-list/SKILL.md) | Make a packing list for your trip from where, how long, weather and plans you give. | Text only |

### Automation

| Skill | What it does | Uses |
|---|---|---|
| [Command explainer](skills/command-explainer/SKILL.md) | Explain what a terminal command you paste would do, and warn about risky parts. | Text only |
| [Disk space advisor](skills/disk-space-advisor/SKILL.md) | Find what is filling your disk and suggest what is safe to clear. Deletes nothing. | Your files |
| [Downloads tidy-up](skills/downloads-tidy/SKILL.md) | Sort a messy folder into a clear structure, moving files only after you say yes to the plan. | Your files |
| [Email to calendar](skills/email-to-calendar/SKILL.md) | Find dates and times in an email and prepare calendar events for you to approve. | Email, Calendar |
| [Folder tidy plan](skills/folder-tidy-plan/SKILL.md) | Suggest a folder structure and naming rules from a file list you paste. Moves nothing. | Text only |
| [Meeting follow-up](skills/meeting-follow-up/SKILL.md) | Turn a saved meeting note into a follow-up email draft for you to check. Sends nothing. | Notes, Email |
| [Price compare](skills/price-compare/SKILL.md) | Open the product pages you give and compare total prices, shipping and returns. Never buys. | Browser |

### Privacy & security

| Skill | What it does | Uses |
|---|---|---|
| [Account safety plan](skills/account-safety-plan/SKILL.md) | Make a simple plan to secure your important accounts: sign-in checks, recovery and backups. | Text only |
| [Hacked account steps](skills/hacked-account-steps/SKILL.md) | Calm, ordered steps to take back control after an account or password leak. | Text only |
| [PDF share check](skills/pdf-share-check/SKILL.md) | Check a PDF for personal details you may not want to send, before you share it. | PDF reading |
| [Phishing email check](skills/phishing-email-check/SKILL.md) | Check an email in your inbox for phishing signs without clicking anything. | Email |
| [Privacy checkup](skills/privacy-checkup/SKILL.md) | Walk through the privacy settings that matter on your phone and computer, step by step, at your pace. | Text only |
| [Redact before sharing](skills/redact-before-sharing/SKILL.md) | Remove names, numbers, addresses and other personal details from text before you share it. | Text only |
| [Scam check](skills/scam-check/SKILL.md) | Paste a message, offer or call script and get the warning signs and what to do next. | Text only |
| [What VOOL knows](skills/what-vool-knows/SKILL.md) | See what VOOL remembers about you, in plain words, and how to remove anything you want gone. | What VOOL remembers |

## Make a skill

You don't need this repository to make a skill for yourself. In a VOOL chat, say *make me a skill that ...*
and VOOL writes it with you: see
[Make your own skill](https://github.com/Parad0x-Labs/vool/blob/main/docs/guides/make-your-own-skill.md)
(in VOOL 0.8 and later).

For developers and coding agents who write `SKILL.md` files directly, VOOL's SDK does the work. From a VOOL
source checkout, in a folder of your own:

```sh
export VOOL_SRC=/full/path/to/vool
PYTHONPATH="$VOOL_SRC" python -m tools.community_skills new meeting-actions --name meeting-actions --author "Your Name"
```

This writes `meeting-actions/SKILL.md` and `meeting-actions/LICENSE`, and `meeting-actions.metadata.json`
beside the folder. Replace every line that says REPLACE with your own description, trigger phrases and
steps. Then check that VOOL picks the skill for the asks you mean, and leaves it alone otherwise:

```sh
PYTHONPATH="$VOOL_SRC" python -m tools.community_skills try meeting-actions \
  --pick "here are my meeting notes, what are the action items?" \
  --pick "turn these meeting notes into a to-do list" \
  --pick "list the action items from these notes" \
  --not-pick "write a poem about autumn" \
  --not-pick "tidy up my notes on Roman history"
```

`try` runs in a throwaway profile it makes and removes itself, never your real VOOL. It prints `ok` or
`FAIL` for each ask and ends with `"status":"passed"` when every ask behaved. `new`, `try`, `zip` and `call`
are in VOOL 0.8 and later; `init`, `lint`, `pack`, `check` and `submission-link` are in VOOL today.

Read next:

- [Build and test a skill](https://github.com/Parad0x-Labs/vool/blob/main/docs/guides/build-and-test-a-skill.md)
  (in VOOL 0.8 and later): the `SKILL.md` format, how picking works, installing and testing in your own VOOL.
- [Skill tools and limits](https://github.com/Parad0x-Labs/vool/blob/main/docs/guides/skill-tools-and-limits.md)
  (in VOOL 0.8 and later): which tools a skill may name, what Manual and Auto mode ask for, and every
  refusal a skill can run into.
- [CONTRIBUTING.md](CONTRIBUTING.md): every step from a new skill to a pull request here.
- [AGENTS.md](AGENTS.md): the short version for a coding agent.

## What is in this repository

- `skills/<name>/SKILL.md`: the skill's instructions, with its `LICENSE` beside it.
- `skills/<name>/assets/`: the skill's icon (512×512) and banner (1500×500). The VOOL team adds these when
  it packs a skill; a skill you send holds only `SKILL.md` and `LICENSE`.
- `packages/<name>.vool.json`: the same skill packed for the Skill Codex, VOOL's shared skill library, with
  its pictures. These files are exact bytes; don't reformat them.
- `index.json`: the list above as data, with each package's checksum and pictures.

Who writes what, and how to send a skill, is in [CONTRIBUTING.md](CONTRIBUTING.md#what-a-skill-looks-like).

## Licence

MIT. See [LICENSE](LICENSE). Each skill carries its own MIT `LICENSE` file.
