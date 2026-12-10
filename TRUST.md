# Trust centre — Pranata and Pranata Bitbucket

**Publisher:** Maziazi Labs
**Applies to:** **Pranata** (the Atlassian site app for Jira and Confluence) and **Pranata Bitbucket** (the Atlassian app for Bitbucket Cloud)

> **What this page is.** It is the short answer to the questions a customer, a security reviewer or a Marketplace reviewer asks first: where does the code run, where does the data live, who else can see it, what does the app ask for, and how do I report a problem. The long answers are in the [Privacy Policy](PRIVACY.md), the [Terms of Service](TERMS.md) and the [Support page](SUPPORT.md); this page never says anything the three of them do not, apart from the plain non-claims of §8.
>
> | Field | Value |
> |---|---|
> | Security contact (for a vulnerability report) | maziazidev@gmail.com |
> | Support contact | maziazidev@gmail.com |
> | Postal address | Maziazi Labs, Yogyakarta, Indonesia |
> | Support hours | Monday to Friday, 08:00–17:00 WIB (UTC+7) |
> | Response time | 2 business days (1 business day for a severity-1 issue) |
>
> The contact details and the response times above are the ones on the [Support page](SUPPORT.md); they are repeated here so that this page answers on its own.

---

## 1. Where the code runs

The detail is in §10 of the [Privacy Policy](PRIVACY.md).

**Inside Atlassian Cloud.** Both apps are built on Atlassian Forge, which runs the app **on Atlassian's own infrastructure** (`Runs on Atlassian`). They declare **no external egress at all**: the platform itself checks that no request leaves Atlassian, and the apps are written so that a single line of code cannot reach a host of ours. There is no server of ours to attack, no third-party service in the path, and no data in transit between us and you.

The storage is Atlassian's too — the key-value store and the database of the app are part of your own Atlassian site, and they inherit Atlassian's encryption, access control and audit.

## 2. Where the data lives

The detail is in §5, §6, §9 and §12 of the [Privacy Policy](PRIVACY.md).

| What | Where |
|---|---|
| The runtime of both apps | Atlassian's infrastructure, inside your site's region |
| The key-value store (the pull request app) | Your Atlassian site |
| The database (one per app; the two are not shared) | Your Atlassian site |
| The AI model call | The platform's own interface — the content that is sent stays inside Atlassian. §6 of the Privacy Policy says what is sent to the model and what is not |
| A copy with us | **None.** We keep no copy of your data |

## 3. Who else can see the data

The detail is in §9 of the [Privacy Policy](PRIVACY.md).

| Who | What they see | Why |
|---|---|---|
| **Atlassian** | Everything, because it hosts the runtime, the storage and the model | It is the platform the app runs on; Atlassian's own terms apply to it |
| **Your site administrators** | The scopes you granted, the data in your site's database, and the app's log entries | They administer the site the app is installed on |
| **The people who use the product** | The check, the reading guide, the radar, the brief and the panel | That is the product |
| **Us** | Only what you, or your administrator, ask us to look at, for that purpose | We are the publisher, not the host |

We do not sell, rent or trade the data. We do not use it for advertising, and we do not use it to train a model of ours.

## 4. What the apps ask for

The detail is in §3 and §4 of the [Privacy Policy](PRIVACY.md).

**Least privilege, one app at a time.** The platform does not let one app hold a pull request scope and a site scope at the same time, so the product is shipped as two apps — and each of them holds only what its own half needs:

| App | What it asks for | What it does not have |
|---|---|---|
| **Pranata Bitbucket** | Bitbucket scopes, the merge check, the Rovo agent and the MCP tools | Any Jira scope — it cannot read your Jira |
| **Pranata** | Jira and Confluence scopes, the Teamwork Graph scopes and the MCP tool | Any Bitbucket scope — it cannot read your pull requests |

The Teamwork Graph scopes (`read:graph:issue:jira`, `read:graph:team:atlassian`) are the two the site app holds on top of the Jira and Confluence ones. When they are not granted, or when the graph is unavailable, the app **falls back to reading Jira directly** and **says so in its answer** — it never pretends the answer came from the graph.

## 5. How the product behaves when something is missing

The detail is in §6 and §10 of the [Privacy Policy](PRIVACY.md) and §7 of the [Terms of Service](TERMS.md).

- **An unavailable check reports `unknown`, never a pass**, and never invents a result.
- **The merge check reads one stored value and nothing else** — no model, no outside call, no query — so the answer on the merge path is the same every time and cannot change because a network call failed.
- **A destructive action takes two clicks**: a Lead first proposes, then confirms.
- **Without an AI allowance, the AI part of the check reports `unknown` or `skipped`, with the reason** — the deterministic layer involves no model.

## 6. How long the data lives

The detail is in §8 of the [Privacy Policy](PRIVACY.md), and it is exact rather than reassuring: the rows of the apps **do not expire by themselves**, and a request to make them go away is answered by the privacy contact of §15 of that policy — the right itself is described in §11. The two apps keep their rows in **two separate databases** — one each — and neither can reach the other's.

## 7. Reporting a vulnerability

The detail is in §5 of the [Support page](SUPPORT.md).

**maziazidev@gmail.com** — please write to it directly, and do not open a public issue for it; it is the security contact of the support page.

Tell us, as far as you can:

1. which app (**Pranata** or **Pranata Bitbucket**), and its version;
2. the site URL and, if the problem is in a pull request, its number — **do not send passwords, tokens or app passwords**; we do not need them and we will not accept them;
3. what you did, what you expected, and what happened instead;
4. whether anyone else already knows, and whether the data is still there.

We answer a report **within 2 business days**, and a severity-1 issue — an issue in which the product cannot be used at all — **within 1 business day**, on the same terms as any other support request — the response times are the ones in the table at the top of [SUPPORT.md](SUPPORT.md). We will acknowledge the report, tell you what we believe about it, and keep you informed until it is closed; and we will ask for a reasonable window to ship a fix before you disclose it publicly.

## 8. What we do not claim

Honesty here is worth more than a badge:

- **We do not hold a SOC 2 report, an ISO 27001 certificate or a penetration-test report.** We are a small publisher and we do not claim certifications we have not been audited for. The controls that actually carry this product are Atlassian's, because the product runs inside Atlassian.
- **We have no bug-bounty programme.** There is no scope, no reward table and no legal safe harbour we could offer today. We read a good report as carefully as we would read a bounty report, and we will not threaten anyone who reports one.
- **We have no standing access to your site.** We export the records in your site in a readable form when you ask for them. The records themselves are derived from your own source data, so the correction of them happens in your site.

## 9. The documents behind this page

| Document | What it is |
|---|---|
| [PRIVACY.md](PRIVACY.md) | What the apps read, what they store, how long it lives, who else sees it, and your rights |
| [TERMS.md](TERMS.md) | The licence, what each app does, availability and degradation, liability |
| [SUPPORT.md](SUPPORT.md) | Where to reach a human, and what the support commitment is |
