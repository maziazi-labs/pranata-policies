# Support — Pranata and Pranata Bitbucket

**Publisher:** Maziazi Labs
**Applies to:** **Pranata** (the Atlassian site app for Jira and Confluence) and **Pranata Bitbucket** (the Atlassian app for Bitbucket Cloud)

> **Contact details** — the support contact is what you paste into the console's *Customer support contact* field and into the Marketplace listing's *partner support information*, so it has to be an address you actually answer.
>
> | Field | Value |
> |---|---|
> | Support email | maziazidev@gmail.com |
> | Security contact (for a vulnerability report) | maziazidev@gmail.com |
> | Postal address | Maziazi Labs, Yogyakarta, Indonesia |
> | Response time for a normal request | 2 business days |
> | Response time for a severity-1 issue (the product is unusable) | 1 business day |
> | Support hours | Monday to Friday, 08:00–17:00 WIB (UTC+7) |

---

## 1. Where to write

| What kind of question | Where |
|---|---|
| How do I… (install, set up, read the check, use the brief) | The support email above |
| Something is broken or wrong | The support email above — tell us the app, the site, and what you expected |
| A privacy question, a request to delete data | The privacy contact in the [Privacy Policy](PRIVACY.md) |
| A security vulnerability | The security contact above — **please do not open a public issue** |
| A question about the terms | The support email above |
| A feature request | The support email above — we read all of them |

**We answer in English.** If you write in another language, we will answer in English unless one of us can do better.

**When we answer.** Our support hours are **Monday to Friday, 08:00–17:00 WIB (UTC+7)**. A request that arrives outside those hours is answered on the next working day. A normal request is answered **within 2 business days**; an issue in which the product cannot be used at all is answered **within 1 business day**. The response times are counted from the moment the request reaches us, in WIB.

---

## 2. What support covers

| Covered | Not covered |
|---|---|
| Installing and configuring the apps | The contents of your pull requests, your tickets or your code |
| How each surface behaves and what its answer means | Whether a change is correct to merge — that is your team's judgement |
| Why an answer said `unknown`, `skipped` or `degraded`, and what it needs to become complete | The AI allowance of your Atlassian site, or the availability of Atlassian's AI features |
| The custom merge check, including the Premium-plan requirement and how Bitbucket handles it | Bitbucket's own merge policies, branch rules and Premium plan terms |
| The Teamwork Graph scopes, the Jira read/write scopes, and what happens when they are declined | Jira, Confluence, Bitbucket or Atlassian support — those are Atlassian's |
| Bugs in the apps, and the two known limits described in §7.3 of the [Terms of Service](TERMS.md) | Third-party apps, scripts and integrations that touch the same data |
| Where your data lives and how to delete it | The contents of your Atlassian site as a whole |

---

## 3. What makes a request fast

Please include:

1. **Which app** — Pranata (the Jira site app) or Pranata Bitbucket.
2. **Your site** — the Atlassian site URL or the Bitbucket workspace URL. **Do not** send passwords, tokens or app passwords; we do not need them and we will not accept them.
3. **The app version** — the "Major version" shown on the app's page in the Atlassian developer console, and the version of the app in the *Manage apps* screen.
4. **What you did**, **what you expected**, and **what happened instead**. A screenshot of the panel is usually the fastest route to the answer.
5. **The time it happened**, in your time zone, if the answer appeared at a particular moment.

If the answer is a `reason` — the apps say things like `unknown: the AI allowance is exhausted` or `skipped: the index could not be read` — **quote that sentence**. It is the most useful line in the request.

---

## 4. How we work

1. You write. We acknowledge within the response time in the table at the top.
2. We look at the behaviour, not at your content. We will ask for a screenshot, a panel answer or a version number rather than for a copy of your pull request.
3. If it is a bug, we reproduce it against the recorded behaviour, fix it, and say what we changed and in which version.
4. If it is a limitation rather than a bug — the two known limits in the Terms, a missing scope, a plan that does not include Premium — we say that plainly and tell you what would have to change for it to work. We do not present a limitation as a fix.

---

## 5. Security reports

If you believe you have found a vulnerability in the apps:

- write to the security contact at the top of this page;
- describe the steps to reproduce it and the impact you believe it has;
- give us a reasonable window to ship a fix before you disclose it publicly.

We will acknowledge the report, tell you what we believe about it, and keep you informed until it is closed. We will not ask you for anything that would put a site at risk, and we will never ask you for a credential.

---

## 6. Where the product itself is documented

| Document | What it holds |
|---|---|
| [Privacy Policy](PRIVACY.md) | What is read, what is stored, for how long, and how to delete it |
| [Terms of Service](TERMS.md) | The agreement between you and Maziazi Labs about the use of the apps |
| The Atlassian console | The app's own pages: its scopes, its versions, its permissions and its logs |

The source code of the apps is not public. The public part of this project is this set of documents, and their history is public too.
