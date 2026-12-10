# Pranata — legal documents

The public legal documents of **Pranata** and **Pranata Bitbucket**.

Pranata is **one product in two Atlassian Forge apps**:

| App | What it is | Where it runs |
|---|---|---|
| **Pranata** | The site app: the Bug Trace panel and the PR Criteria Brief panel on a Jira issue | Jira (and Confluence, for the pages the app reads) |
| **Pranata Bitbucket** | The pull request app: the check, the decision guide, the overlap radar, the merge gate, the Rovo agent and the MCP tools | Bitbucket Cloud |

The platform does not allow one app to hold a pull request scope and a site scope at the same time, so the product is shipped as two apps. **They are one product**: one vendor, one Atlassian account, one storage model, one privacy policy and one set of terms.

## The documents

| Document | What it is | Link to put in Atlassian |
|---|---|---|
| [PRIVACY.md](PRIVACY.md) | The Privacy Policy of both apps | *Privacy policy* field of the console, and the *Privacy and security* tab of the Marketplace listing |
| [TERMS.md](TERMS.md) | The Terms of Service / End User License Agreement of both apps | *Terms of service* field of the console, and the *End User License Agreement* field of the Marketplace listing |
| [SUPPORT.md](SUPPORT.md) | Where to reach a human, and what the support commitment is | *Customer support contact* field of the console, and *partner support information* of the Marketplace listing |
| [TRUST.md](TRUST.md) | The trust centre: where the code runs, where the data lives, who else sees it, what the apps ask for, what happens when something is missing, how long the data lives, and how to report a vulnerability | *Trust centre link* field of the vendor profile in the Marketplace console — the console writes it *Trust center link* — and the same field on the Marketplace listing |

The four URLs to paste, once the documents are on `main`:

```
https://github.com/maziazi-labs/pranata-policies/blob/main/PRIVACY.md
https://github.com/maziazi-labs/pranata-policies/blob/main/TERMS.md
https://github.com/maziazi-labs/pranata-policies/blob/main/SUPPORT.md
https://github.com/maziazi-labs/pranata-policies/blob/main/TRUST.md
```

The vendor details the console and the listing need are the same for both apps:

| Field | Value |
|---|---|
| Support contact | maziazidev@gmail.com |
| Postal address | Maziazi Labs, Yogyakarta, Indonesia |
| Support hours | Monday to Friday, 08:00–17:00 WIB (UTC+7) |
| Response time | 2 business days (1 business day for a severity-1 issue) |

## One set of documents, or two?

**One set, with one section per app.** The reasons are practical, not cosmetic:

1. **One vendor, one controller.** Maziazi Labs is the publisher of both apps, and the same person operates both. A customer who reads two different policies has to work out which one governs which half of the product — with one document, there is nothing to work out.
2. **The console takes one URL.** Each Marketplace listing asks for one privacy-policy URL and one terms URL. The same two URLs serve both listings, and they stay the same when the apps change.
3. **The data story is one story.** Both apps keep their data inside the customer's Atlassian site (Forge storage — key-value store and database) and neither sends data outside Atlassian. Splitting the documents would either repeat that three times or hide it.
4. **They drift otherwise.** Two documents that describe the same product are two documents that will disagree after the next release.

What the documents *do* keep apart is the part that genuinely differs: the Atlassian scopes each app holds, the surfaces each app appears on, and the personal data each app touches. Those are separate, clearly marked sections — so the document is one, and the facts are still per app.

## What changed when?

These documents live in a Git repository, so their history is public: every change is a commit, and every change says what it changed and why.

- The URLs above point at the `main` branch on purpose: **the links in the console never have to change**. A corrected or extended document is a new commit, and the link the customer was given keeps working.

## Contact

The vendor of both apps is **Maziazi Labs**. The support contact and the postal address are in [SUPPORT.md](SUPPORT.md); the privacy contact is in the [Privacy Policy](PRIVACY.md).

## The product itself

The source of the two apps is a private repository. Nothing in it is needed to read these documents, and nothing in it is published by these documents.
