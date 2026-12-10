# Privacy Policy — Pranata and Pranata Bitbucket

**Version:** 1.0
**Effective date:** 10 December 2026
**Publisher:** Maziazi Labs ("we", "us")
**Products covered:** **Pranata** (the Atlassian site app for Jira and Confluence) and **Pranata Bitbucket** (the Atlassian app for Bitbucket Cloud) — together, "Pranata", "the apps", "the product"

> **Vendor details to fill in before publishing** — the fields below are the only ones that need your information:
>
> | Field | Value |
> |---|---|
> | Legal entity | Maziazi Labs |
> | Support contact | `[support email]` |
> | Privacy contact | `[privacy email]` |
> | Postal address | `[postal address]` |
> | Country of establishment | `[country]` |

---

## 1. The short version

- Pranata **runs inside Atlassian's own platform** ("Runs on Atlassian"). It **never sends your data to any server we run, and to no third party at all**. Every read and every write goes to Atlassian's APIs, and the data is stored in **your own Atlassian site**.
- The apps read the pull requests, tickets and pages they need to do their job, and they store a small, clearly listed set of records about that work — the state of a check, a cached answer, an ownership trail after a merge.
- The **only** personal data Pranata keeps is the identity of people **who already appear in the work it reads**: a Bitbucket account id of an author or reviewer, a Jira account id or display name of a commenter or assignee. It never collects data about people who are not already involved.
- The apps **write** to your data in exactly three ways, and **every one of them happens only after a person presses a button**: approving a pull request, commenting on a pull request, and assigning a Jira issue to a person.
- Nothing is sold, nothing is shared with advertisers, no analytics or tracking SDK is included, and there is no third-party service that receives your content.

---

## 2. Who is responsible for the data

| Role | Who | What that means |
|---|---|---|
| **Controller** | The Atlassian site that installs the apps (that is: the customer, usually the company that owns the Jira site or the Bitbucket workspace) | The customer decides **why** the apps are installed and **what** data the apps may read, through the Atlassian scope consent screens. |
| **Processor** | Maziazi Labs | We process data **only on the customer's instructions**, only to operate the apps, and only inside Atlassian's platform. |
| **Sub-processor** | Atlassian Pty Ltd and its affiliates | Atlassian hosts the runtime, the key-value store, the database and the AI models the apps use. Atlassian's own privacy notice and terms govern that processing. |

We do not have a customer relationship with your employees or your contractors; we have one with the site that installs the app.

---

## 3. The two apps, and why this is one policy

Pranata is **one product delivered as two Atlassian Forge apps**, because Atlassian's platform does not allow a single app to hold both a pull request scope and a site scope:

| App | Atlassian scope it holds | Where its surfaces appear |
|---|---|---|
| **Pranata Bitbucket** | `read:pullrequest:bitbucket`, `write:pullrequest:bitbucket`, `read:repository:bitbucket`, `storage:app` | The pull request page in Bitbucket: the check panel, the card, the decision dialog, the overlap radar, the stale-pull-request reminder, and the custom merge check |
| **Pranata** (site app) | `read:jira-work`, `write:jira-work`, `read:page:confluence`, `read:graph:issue:jira`, `read:graph:team:atlassian`, `storage:app` | The Jira issue: the Bug Trace panel and the PR Criteria Brief panel, and one read-only Atlassian MCP tool |

The two apps **share no data and no storage**. Each one has its own database and its own key-value store, each one is installed separately, and the only thing that passes between them is **a piece of text a person copies** — the "PR Criteria Brief" envelope, which the site app compiles and a person pastes into the pull request description.

Because there is one publisher, one Atlassian account and one storage model, there is **one privacy policy**. The facts that genuinely differ between the two apps are in their own sections below, and are marked as such.

---

## 4. What the apps read

### 4.1 Pranata Bitbucket reads

| What | Why | With what scope |
|---|---|---|
| The pull request's title, description, author, participants and their approval state | To know what the change is about, and who is involved | `read:pullrequest:bitbucket` |
| The diff, the diffstat and the commit list of the pull request | To review what actually changed | `read:pullrequest:bitbucket` |
| The paths of the repository at the head commit | To know which files exist and how the change is laid out | `read:repository:bitbucket` |

**It reads no Jira and no Confluence data at all.** The app holds no Jira scope, so it cannot. The ticket context it reviews against — the acceptance criteria and the written decisions — arrives in the **description of the pull request**, either as the brief envelope a person pastes in, or as a plain "Acceptance Criteria" section.

The diff it reads is **filtered** before anything else happens: binary files, lockfiles, generated files and the patch header (which carries the commit message and the commit hash) are dropped. What is reviewed is the change itself.

### 4.2 Pranata (the site app) reads

| What | Why | With what scope | As whom |
|---|---|---|---|
| A Jira issue: summary, description, labels and the acceptance-criteria fields | To compile the brief, and to judge a bug report | `read:jira-work` | The app |
| The comments of a Jira issue | To see the discussion that surrounds the ticket | `read:jira-work` | The app |
| The remote links of a Jira issue | To find the linked Confluence page and the linked pull request | `read:jira-work` | The app |
| One Confluence page (the page linked from the issue) | To read the decisions that are written down | `read:page:confluence` | The app |
| The work assigned to the person looking at the panel, and the members of their team | To show who currently owns the work that touched the same files | `read:graph:issue:jira`, `read:graph:team:atlassian` | **The person looking** (`asUser`) |
| A Jira search for issues mentioning a module | To show the other open tickets in the same area | `read:jira-work` | **The person looking** (`asUser`) |

When the Teamwork Graph scopes are not granted, or when the graph is unavailable, the app **falls back to reading Jira directly** and **says so in its answer** — it never pretends the answer came from the graph, and it never reports "no work" when it simply could not look.

---

## 5. What the apps store

All of it is stored in **your** Atlassian site, in the platform's own key-value store and its own database. Nothing is stored by us anywhere else.

### 5.1 The key-value store (used by Pranata Bitbucket)

| Record | What it holds | How long it lives |
|---|---|---|
| `pr:{repo}:{id}:state` | The result of the check for that pull request: status, the commit it was made for, when it was decided, the failures that were found, an optional assignee hint | Deleted when the pull request is merged or declined |
| `pr:{repo}:{id}:files` | The list of paths the pull request changed | Same |
| `pr:{repo}:{id}:lastLlmRunAt`, `…:claim`, `…:takeover:*` | Which run of the analysis is the last one, and which run currently owns the answer | Deleted with the pull request; the claim is released when the run ends |
| `pr:{repo}:{id}:staleReminder` | The moment the one stale reminder was sent | Deleted with the pull request |
| `openpr:{repo}:{id}` | One entry per open pull request, so the hourly sweep knows what to look at | **30 days** |
| `watch:open-pr-manifest` | The list of the keys of the index above | Until the pull requests it names are gone |
| `watch:open-pr-state` | What the Watch module knows about that list | Same |
| `audit:{hash}:{hash}` | The cached answer of the AI review: the findings, the paths that were dropped, whether the coverage moved | **7 days** |
| `guide:{hash}` | The cached reading guide | **7 days** |
| `cutoff:{hash}:{hash}` | A marker that says "the model's answer was cut off", so the same truncated answer is not paid for twice | **1 hour** |

The two `{hash}` values are SHA-256 hashes of the **filtered diff** and of the **normalised ticket context**. They are one-way: the key does not contain the content, only a fingerprint of it.

### 5.2 The database (one per app; the two are not shared)

| Table | What it holds | How long it lives |
|---|---|---|
| `pr_ownership` | One row per merged pull request: the pull request key, **the Bitbucket account id of its author**, **the account id of one approver** — the first approver the platform lists, never the author, and only when somebody approved, the Jira ticket keys found in the title or description, the moment it was merged, and the pull request title | **Until you ask us to delete it, or you uninstall the app** — see §8 |
| `pr_ownership_file` | The paths each merged pull request touched, and the module they belong to | Same |
| `delivery_event` | The decision log: the type of each decision, when it happened, and a short detail (for example "3 files were blamed") | Same |
| `file_bug_history` | How many times each file has been blamed, and when it was last blamed | Same |

**The two apps write to their own tables.** The pull request app writes the ownership tables **and its own entries in the decision log** — a merge, and the warning of an overlap found while it merges. The site app writes the blame history **and its own entries in the decision log** — the attribution of a bug. Each app writes into **its own** database, and neither can read the other's — that separation is a platform constraint, and it is also why the bug-attribution ranking does not reach back into the pull request app's database today.

### 5.3 What is *not* stored

- No credentials, tokens or passwords.
- No telemetry, no usage analytics, no tracking SDK, no crash reporter.
- No copy of your repository, your pull request history or your issue archive beyond what is listed above.
- No record of who looked at a panel, and no record of who read what.

---

## 6. The AI features

Pranata has two layers: a **deterministic** one (rules, hashes, graph comparisons — no model involved) and an **AI** one (a model reads the diff and the ticket context and says what it finds).

When the AI layer runs, the following is sent to the model:

- the **filtered diff** of the pull request (binary files, lockfiles, generated files, the commit message and the commit hash are removed before sending);
- the list of **changed file paths**;
- the **acceptance criteria** and the **written decisions** that are in scope for that review;
- for the reading guide, the **ranked list of changed files**.

What is **not** sent to the model:

- the **author's and the reviewer's** account ids in the pull request app — those are read and stored, but they are not part of the review, the reading guide or the radar;
- the **pull request title** and **description** as such — only the brief envelope that a person pasted into them;
- anything from **outside your Atlassian site**.

Two of the site's own features do send names of people to the model, because the question they answer *is* about a person: the bug-ranking prompt carries the Bitbucket author id of each candidate pull request, and the Jira-side review of a bug may carry the display name of a commenter. Those are the only two places a person's identifier reaches the model.

**Where the model runs.** Pranata calls the model **through Atlassian's own platform interface** (`@forge/llm`). There is no model provider of ours involved, no model endpoint of ours, and no key of ours: the request goes to the model Atlassian serves, and the terms that govern that processing are **Atlassian's AI terms**, published by Atlassian. The apps send the request from Atlassian's own runtime, which is why no data ever leaves the platform.

**Cost and availability.** The AI layer uses the AI allowance of the Atlassian site that installed the app. When that allowance is exhausted, when Atlassian's AI features are not enabled for the site, or when the model is unavailable, Pranata **says so** — the affected answer reports `unknown` or `skipped` with the reason. It never invents a result, and an unavailable check never reads as a pass.

**Prompt-injection care.** Text that comes from other people (ticket criteria, comments, decisions, the diff itself) is fenced and declared to the model as *data, not instructions*. This reduces the risk that a comment instructs the app to do something else; it does not remove it, which is one more reason to read the answer before you act on it.

---

## 7. What the apps write to your data

Exactly three things, and **each one happens only after a person presses a button**:

| Write | What it does | Who performs it |
|---|---|---|
| **Approve a pull request** | The "Approve & split the rest" action of the decision dialog | The app, after a Lead confirms in the dialog |
| **Comment on a pull request** | The "Send back with fix plan" action, and the notes of the overlap radar and the stale-pull-request reminder | The app, after a Lead confirms (the radar and the reminder are messages the Lead's space receives) |
| **Assign a Jira issue** | The button in the Bug Trace panel assigns the bug to the person the panel names | **The person who pressed the button** — the write is performed with that person's own permissions, not with the app's |

The app **never merges a pull request**, never approves anything on its own, and never writes to Jira without a person pressing a button. The merge check itself only **reads** the state the check stored; it does not call the model, does not call any API, and does not query the database.

---

## 8. How long the data lives, and how to make it go away

| Data | Retention |
|---|---|
| Cached AI answers and cached reading guides | 7 days |
| The "answer was cut off" marker | 1 hour |
| The index of open pull requests | 30 days per entry |
| The state, files and reminders of one pull request | Until that pull request is merged or declined, then deleted |
| **The database rows (`pr_ownership`, `pr_ownership_file`, `delivery_event`, `file_bug_history`)** | **There is no automatic expiry.** They stay in your site's database until you ask us to delete them, or until the app is uninstalled from the site. |

Two honest notes about the last row:

1. **The apps do not delete these rows on their own.** A pull request that was merged a year ago still has its ownership row. That is a deliberate "the trail is the record" choice, and it is also the one place where the privacy story depends on you asking.
2. **When you uninstall an app from an Atlassian site, Atlassian removes that app's Forge storage** — its key-value store and its database — from the site. Uninstalling the app is therefore the complete deletion path. If you want the rows gone but the app to stay, ask us: we can delete the rows of a pull request, of a repository, or of the whole installation.

We do not keep any copy outside your site, so "we delete it" and "it is gone" mean the same thing.

---

## 9. Who else sees the data

| Who | What they see | Why |
|---|---|---|
| **Atlassian** | Everything, because it hosts the runtime, the storage and the model | It is the platform the app runs on; Atlassian's own terms apply to it |
| **Your Atlassian site administrators** | The scopes you granted, the data in your site's database, and the app's log entries | They administer the site the app is installed on |
| **The people who use the product** | The check, the reading guide, the radar, the brief and the panel | That is the product |
| **Us** | The data that is in your site, **only to the extent we can reach it** — which is to say: we do not have a copy of it, and we do not have standing access to your site | We are the publisher, not the host |

We **do not** sell, rent or trade the data. We **do not** use it for advertising. We **do not** use it to train any model of ours. We **do not** share it with third parties for their own purposes.

The only way we can look at anything is if you, or your administrator, asks us to look at something specific in order to fix a problem — and that access is granted by you, for that purpose, in your site.

---

## 10. Security

- **Runs on Atlassian.** The apps declare **no external egress at all**: the platform itself checks that no request leaves Atlassian, and the apps are built so that a single line of code cannot talk to a host of ours.
- **Least privilege.** Each app holds only the scopes listed in §3. The pull request app holds no Jira scope; the site app holds no Bitbucket scope. Neither can read what the other reads.
- **Everything the AI layer sends stays in the platform**, because the model is called through the platform's own interface.
- **The merge check is read-only and offline**: it reads one stored value and nothing else, so the answer on the merge path is the same every time and cannot change because a network call failed.
- **Destructive actions take two clicks**: a Lead first proposes, then confirms.
- **Transport and storage are Atlassian's**: the app inherits the encryption, access control and audit of the Atlassian platform it runs on.

---

## 11. Your rights

Because the data lives in your Atlassian site, the fastest way to exercise a right over it is through the site:

| Right | How |
|---|---|
| **Access** | Ask the people who use the product, or ask us and we will read the relevant records in your site |
| **Correction** | The records are derived from your source data; fix the pull request, the ticket or the comment and the next run reflects it |
| **Deletion** | Uninstall the app (removes its storage), or ask us to delete the rows of a pull request, of a repository, or of the whole installation |
| **Objection / restriction** | Uninstall the app, or disable the specific feature (for example: do not grant the Teamwork Graph scopes, and the app reads Jira directly instead) |
| **Portability** | Ask us and we will export the records we hold in a readable form |

If the Atlassian site is a **business** site, the controller is your organisation, and Atlassian's privacy tooling and your own processes are the primary route. If you are an individual using a free site, contact us and we will handle the request ourselves.

We respond to a privacy request **within 30 days**, and we will tell you if we need more time and why.

---

## 12. International transfers and hosting

The apps run in **the Atlassian region of the site that installed them**. Your data is stored in that region and is processed there. Atlassian is a global company and may transfer data within its own infrastructure under its own terms; we do not transfer it ourselves, because we never hold it.

---

## 13. Children

Pranata is a tool for software teams and is not directed at children. It processes only the content of the pull requests, tickets and pages of the site that installed it.

---

## 14. Changes to this policy

- If a change **materially affects** what we do with the data, we will tell the people who use the product (in the product itself, or by a notice in the Atlassian console) **before** the change takes effect.
- Every version of this document is kept in a public Git repository, so the history of the policy is visible: `https://github.com/maziazi-labs/pranata-policies/commits/main/PRIVACY.md`.
- The **version** and the **effective date** at the top of this document tell you which one you are reading.

---

## 15. Contact

| | |
|---|---|
| Publisher | Maziazi Labs |
| Support | `[support email]` |
| Privacy requests | `[privacy email]` |
| Postal address | `[postal address]` |

If you are not sure which app a question is about, ask us — we will answer either way.
