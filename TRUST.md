# Trust centre — Pranata and Pranata Bitbucket

**Publisher:** Maziazi Labs
**Applies to:** **Pranata** (the Atlassian site app for Jira and Confluence) and **Pranata Bitbucket** (the Atlassian app for Bitbucket Cloud)

> **What this page is.** It is the short answer to the questions a customer, a security reviewer or a Marketplace reviewer asks first: where does the code run, where does the data live, who else can see it, what does the app ask for, what happens when something is missing, how long the data lives, and how do I report a problem. The long answers are in the [Privacy Policy](PRIVACY.md), the [Terms of Service](TERMS.md) and the [Support page](SUPPORT.md); this page never says anything the three of them do not, apart from §8's first two non-claims.
>
> | Field | Value |
> |---|---|
> | Security contact (for a vulnerability report) | maziazidev@gmail.com |
> | Support contact | maziazidev@gmail.com |
> | Privacy contact | maziazidev@gmail.com |
> | Postal address | Maziazi Labs, Yogyakarta, Indonesia |
> | Support hours | Monday to Friday, 08:00–17:00 WIB (UTC+7) |
> | Response time for a support request (counted from the moment the request reaches us, in WIB) | 2 business days for a normal request; 1 business day for a severity-1 issue (the product is unusable) |
>
> The security and support contacts, the postal address, the hours and the response times above are the ones on the [Support page](SUPPORT.md); the privacy contact is §15 of the [Privacy Policy](PRIVACY.md). They are repeated here so that this page answers on its own.

---

## 1. Where the code runs

The detail is in §1, §9 and §10 of the [Privacy Policy](PRIVACY.md) and in §9 of the [Terms of Service](TERMS.md).

**Inside Atlassian Cloud.** Both apps are built on Atlassian Forge, which runs the app **on Atlassian's own infrastructure** (`Runs on Atlassian`). They declare **no external egress at all**: the platform itself checks that no request leaves Atlassian, and the apps are built so that a single line of code cannot talk to a host of ours. There is no other third-party service in the product either.

**Transport and storage are Atlassian's**: the app inherits the encryption, access control and audit of the Atlassian platform it runs on.

## 2. Where the data lives

The detail is in §1, §3, §5, §6, §9 and §12 of the [Privacy Policy](PRIVACY.md).

| What | Where |
|---|---|
| The runtime of both apps | Atlassian's infrastructure, inside your site's region |
| The key-value store (one per app) | Your Atlassian site |
| The database (one per app; the two are not shared) | Your Atlassian site |
| The AI model call | Atlassian's own platform interface (`@forge/llm`) — no model provider of ours is involved, and the content that is sent stays inside Atlassian. §6 of the Privacy Policy says what is sent to the model and what is not |
| A copy with us | **None** |

## 3. Who else can see the data

The detail is in §9 of the [Privacy Policy](PRIVACY.md) — the table below and the paragraphs under it come from it.

| Who | What they see | Why |
|---|---|---|
| **Atlassian** | Everything, because it hosts the runtime, the storage and the model | It is the platform the app runs on; Atlassian's own terms apply to it |
| **Your site administrators** | The scopes you granted, the data in your site's database, and the app's log entries | They administer the site the app is installed on |
| **The people who use the product** | The check, the reading guide, the radar, the brief and the panel | That is the product |
| **Us** | The data that is in your site, **only to the extent we can reach it** | We are the publisher, not the host |

The only way we can look at anything is if you, or your administrator, asks us to look at something specific in order to fix a problem — and that access is granted by you, for that purpose, in your site.

We do not sell, rent or trade the data, we do not use it for advertising, we do not use it to train any model of ours, and we do not share it with third parties for their own purposes — §9 of the [Privacy Policy](PRIVACY.md) says the same in its own words.

## 4. What the apps ask for

The detail is in §3 and §4 of the [Privacy Policy](PRIVACY.md) and in §2.2 of the [Terms of Service](TERMS.md).

**Least privilege: one kind of scope per app.** The platform does not let one app hold a pull request scope and a site scope at the same time, so the product is shipped as two apps — and each of them holds only what its own half needs:

| App | The scopes it holds | What it does not have |
|---|---|---|
| **Pranata Bitbucket** | `read:pullrequest:bitbucket`, `write:pullrequest:bitbucket`, `read:repository:bitbucket`, `storage:app` | Any Jira or Confluence scope — it reads no Jira and no Confluence data at all |
| **Pranata** | `read:jira-work`, `write:jira-work`, `read:page:confluence`, the two Teamwork Graph scopes `read:graph:issue:jira` and `read:graph:team:atlassian`, and `storage:app` | Any Bitbucket scope — it cannot read your pull requests |

The surfaces each app appears on are in §2.2 of the [Terms of Service](TERMS.md): for the pull request app, the check panel, the card, the decision dialog, the overlap radar, the stale-pull-request reminder, the custom merge check, the Atlassian Rovo agent and the MCP tools; for the site app, the Bug Trace panel and the PR Criteria Brief panel on a Jira issue, plus one read-only Atlassian MCP tool.

When the Teamwork Graph scopes are not granted, or when the graph is unavailable, the app **falls back to reading Jira directly** and **says so in its answer** — it never pretends the answer came from the graph.

## 5. How the product behaves when something is missing

The detail is in §6, §7 and §10 of the [Privacy Policy](PRIVACY.md) and in §6 and §7 of the [Terms of Service](TERMS.md).

- **An unavailable check reports `unknown`, never a pass**, and never invents a result.
- **The merge check reads one stored value and nothing else** — no model, no external call, no database — so the answer on the merge path is the same every time and cannot change because a network call failed.
- **A destructive action takes two clicks**: a Lead proposes, then confirms (§10 of the [Privacy Policy](PRIVACY.md)).
- **The assign of a bug in Jira is performed with the presser's own permissions** — §7 of the [Privacy Policy](PRIVACY.md) and §6.1 of the [Terms of Service](TERMS.md) both describe it as a write by the person who pressed the button, and §6.1 confirms a proposal only for the two actions of the decision dialog. §6.4 of the Terms asks for two steps for every action that changes something visible to other people; the Terms describe the assign two ways, and this page does not reconcile them.
- **Without an AI allowance, the AI part of the check reports `unknown` or `skipped`, with the reason** — the deterministic layer involves no model.

## 6. How long the data lives

The detail is in §8 of the [Privacy Policy](PRIVACY.md), and it is exact rather than reassuring. The cached AI answers and the cached reading guides expire after **7 days**, the "answer was cut off" marker after **1 hour**, the index of open pull requests after **30 days**, and the state, the files and the reminders of one pull request live until that pull request is merged or declined. §8 carries the retention table.

The database rows are the other way round — there is **no automatic expiry**: the apps do not delete these rows on their own. Two paths make them go: **uninstalling the app**, which removes its storage from the site, and **asking us**, if you want the rows gone but the app to stay — we delete the rows of a pull request, of a repository, or of the whole installation.

## 7. Reporting a vulnerability

The detail is in §1, §3 and §5 of the [Support page](SUPPORT.md), and in the contact table at the top of it — the table carries the security contact, §1 the response times, §3 what to include, and §5 what we promise for a security report.

**The security contact is the one in the table above** — please write to that address directly, and do not open a public issue for the report.

Tell us, as far as you can:

1. which app (**Pranata** or **Pranata Bitbucket**), and its version — the *Major version* on the app's page in the Atlassian developer console, and the version of the app in the *Manage apps* screen;
2. the site — the Atlassian site URL or the Bitbucket workspace URL — **do not send passwords, tokens or app passwords**; we do not need them and we will not accept them;
3. what you did, what you expected, what happened instead, and the impact you believe it has.

We will acknowledge the report, tell you what we believe about it, and keep you informed until it is closed; and we will ask for a reasonable window to ship a fix before you disclose it publicly.

The response times of §1 of the Support page are our commitment for a support request. A security report has no separate time of its own: §5 promises what is written above, and no clock.

## 8. What we do not claim

Three plain non-claims:

- **We have not been audited.** We hold no SOC 2 report, no ISO 27001 certificate and no penetration-test report, and we claim no certification we have not been audited for.
- **We have no bug-bounty programme.** There is no scope, no reward table and no legal safe harbour we could offer today. A report is still read and answered the way §7 describes.
- **We have no standing access to your site** (§9 of the [Privacy Policy](PRIVACY.md)).

## 9. The documents behind this page

| Document | What it is |
|---|---|
| [PRIVACY.md](PRIVACY.md) | What the apps read, what they store, how long it lives, who else sees it, and your rights |
| [TERMS.md](TERMS.md) | The licence, what each app does, availability and degradation, liability |
| [SUPPORT.md](SUPPORT.md) | Where to reach a human, and what the support commitment is |
