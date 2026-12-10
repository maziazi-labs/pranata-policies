# Terms of Service — Pranata and Pranata Bitbucket

**Version:** 1.0
**Effective date:** 10 December 2026
**Publisher:** Maziazi Labs ("we", "us", "the publisher")
**Products covered:** **Pranata** (the Atlassian site app for Jira and Confluence) and **Pranata Bitbucket** (the Atlassian app for Bitbucket Cloud) — together, "Pranata", "the apps", "the product"

> **Vendor details**
>
> | Field | Value |
> |---|---|
> | Legal entity | Maziazi Labs |
> | Governing law | The laws of the Republic of Indonesia |
> | Courts / arbitration | The courts of Yogyakarta, Indonesia |
> | Support contact | maziazidev@gmail.com |
> | Postal address | Maziazi Labs, Yogyakarta, Indonesia |

---

## 1. These terms, in one paragraph

These terms are the agreement between **Maziazi Labs** (the publisher) and the **Atlassian customer** (the organisation or person that installs the apps) for the use of the **Pranata** apps. Installing the app, or keeping it installed after these terms were published, is acceptance of them. They sit alongside — and never replace — Atlassian's own terms: the Atlassian Cloud terms, the Atlassian Marketplace Partner Agreement if you bought through the Marketplace, and the terms of the AI features your site uses.

---

## 2. What Pranata is, and what it is not

**2.1 What it is.** Pranata is a **context-aware pull request clearance and post-merge ownership tool** for Atlassian products. It reads a pull request and the ticket it belongs to, tells the reviewer what the change is against, helps a Lead decide, watches for overlapping work, and leaves an ownership trail after a merge.

**2.2 One product, two apps.** Atlassian's platform does not allow one app to hold both a pull request scope and a site scope, so the product ships as two apps:

- **Pranata Bitbucket** — the check panel, the card, the decision dialog, the overlap radar, the stale-pull-request reminder, the custom merge check, the Atlassian Rovo agent and the MCP tools, in Bitbucket Cloud.
- **Pranata** — the Bug Trace panel and the PR Criteria Brief panel on a Jira issue, plus one read-only Atlassian MCP tool.

The two apps **share no data and no storage**, and they communicate only through **a piece of text a person copies**: the brief envelope that the site app compiles and a person pastes into the pull request description.

**2.3 Installing one app gives you that app's half.** If you install only one of the two, you get the surfaces of that one, and the parts that need the other half will report that the context is not available. Neither half is a substitute for the other.

**2.4 What it is not.** Pranata is a **decision aid, not a decision**. It does not merge pull requests, it does not approve them without a person confirming, and it does not decide that a change is correct. The judgement is yours and your team's.

---

## 3. Licence

**3.1 The licence we grant.** Subject to these terms and to your Atlassian agreement, we grant the Atlassian customer a **non-exclusive, non-transferable, revocable, worldwide licence** to install and use the apps, and to permit its own users to use them, in the number of installations and under the plan that the Atlassian customer holds.

**3.2 The licence you grant us.** You keep every right you already had in your content. You grant us only the narrow, temporary permission that is technically necessary to run the apps: to read the data described in the Privacy Policy, to store the records it describes, and to write back the three actions you or your users press a button for. We claim no ownership of your content, your pull requests, your tickets, your comments, your diffs or your code.

**3.3 No redistribution.** You may not resell, sublicense, rent, host or make the apps available to third parties as a service, and you may not reverse-engineer the apps except to the extent that a law allows it notwithstanding this clause.

**3.4 The licence ends** when the apps are uninstalled from your site, or when you stop paying for the Atlassian plan that covers them. Uninstalling ends the licence and, as described in the Privacy Policy, removes the app's stored data from your site.

---

## 4. Your responsibilities

**4.1 You are responsible for your content.** You may only paste into a pull request, a ticket or a page material you have the right to put there, and you are responsible for what the apps read and write in your site.

**4.2 You are responsible for the licences of your content.** If you paste code, a design document or a specification into a pull request description, you confirm that your organisation is allowed to do so and that the AI features of your Atlassian site are permitted to process it.

**4.3 You choose what to review.** The apps work on the pull requests you point them at. You decide which repositories and pull requests the apps act on, and you can turn the apps off per repository or per site at any time.

**4.4 You keep your own judgement.** You are responsible for the decisions your team makes with the help of the apps, and for reviewing the output before you act on it. A check that reports `unknown`, `skipped` or `degraded` is telling you that it did not know — it is never a pass, and it never replaces your review.

**4.5 You keep your Atlassian plan.** Some features depend on the plan of the site that installed the app. In particular, **Bitbucket custom merge checks require a Premium plan**; on a workspace without it, Bitbucket itself refuses to add the check and the merge gate cannot run. The apps say so instead of pretending.

---

## 5. The AI features

**5.1 They are part of Atlassian, not part of us.** The AI layer of Pranata calls the model **through Atlassian's own platform interface**. There is no model provider of ours, no key of ours, and no endpoint of ours: the request is made from Atlassian's runtime, to the model Atlassian serves, and the terms that govern that processing are **Atlassian's AI terms**.

**5.2 They cost the site's allowance, and they may be unavailable.** The AI layer spends the AI allowance of the Atlassian site. When the allowance is exhausted, when AI features are not enabled for the site, when the model is unavailable or when the answer does not arrive complete, Pranata **reports `unknown` or `skipped` with the reason**. It never presents a guess as a finding, and it never lets an unavailable check read as a pass.

**5.3 The output is an input to your judgement, not a verdict.** The output of the AI layer can be wrong, can be incomplete, and can miss a real problem. It is **not professional advice** — not legal advice, not security advice, not a compliance sign-off. Your team remains responsible for what it merges.

**5.4 Text written by other people is treated as data.** Ticket criteria, comments, written decisions and the diff itself are fenced and declared to the model as data rather than instructions, so that a comment cannot instruct the app. This reduces prompt-injection risk; it does not eliminate it. Read the answer before you act on it — which is exactly what the product is built to make easy.

---

## 6. What the apps do to your content

**6.1 The three writes.** The apps write to your data in exactly three ways, and each one happens only after a person presses a button and, for the two actions of the decision dialog, confirms a proposal:

| Action | Where |
|---|---|
| Approve a pull request | The "Approve & split the rest" action, confirmed by a Lead |
| Comment on a pull request | The "Send back with fix plan" action, confirmed by a Lead; also the notes of the overlap radar and the stale-pull-request reminder |
| Assign a Jira issue to a person | The button in the Bug Trace panel — performed **with the permissions of the person who pressed it** |

**6.2 Nothing else is written.** The apps never merge anything, never approve anything on their own, never write to Jira without a button, and never change a ticket's fields other than its assignee.

**6.3 The merge check only reads.** The custom merge check reads one stored value and nothing else — no model, no external call, no database. The answer on the merge path is therefore the same every time and cannot change because a network call failed.

**6.4 Two clicks for anything state-changing.** Every action that changes something visible to other people takes two steps: a proposal, then a confirmation. The apps do not have a one-click path that mutates shared state.

---

## 7. Availability and degradation

**7.1 We do not promise uptime.** Pranata is provided on Atlassian's platform, and its availability depends on that platform, on Atlassian's AI features, and on your site's configuration. We do not offer a service level agreement for the apps themselves.

**7.2 Degradation is reported, never hidden.** When a dependency is missing, disabled or failing — no AI allowance, no Teamwork Graph consent, an unreadable index, an unreachable model — the affected answer says what is missing and what it did not do. The product's rules are explicit about it:

- an unavailable check reports `unknown`; it never reports a pass;
- a skipped step says `skipped`, with the reason;
- a panel that cannot find its data says so, rather than showing an empty result that looks like an answer.

**7.3 Known limits of the current version.** Two are worth knowing before you rely on the product:

- **The bug-attribution ranking does not close across the two apps.** The site app writes the blame history into its own database, and the pull request app reads a different database, so the weight the site app records does not yet reach the pull request app's ranking. The trail is still written; the loop back into the ranking is not closed today.
- **The pull request app cannot read Jira by itself.** The ticket context it reviews against is the brief a person pastes into the pull request description.

We will tell you in the product when these change.

---

## 8. Confidentiality

**8.1 Our duty.** We will protect the data we hold on your behalf with the same care we use for our own, and we will not disclose it except as these terms allow, as the Privacy Policy describes, or as a law requires.

**8.2 Your duty.** The brief envelope, the criteria, the decisions and the diff are your content and may be confidential. You decide whether to paste them into a pull request, and you are responsible for that decision under §4.2.

---

## 9. Third-party services

The apps depend on **Atlassian**: its runtime, its storage, its APIs, its AI features and, where you use it, its Marketplace. Your use of those services is governed by Atlassian's own terms, which these terms do not modify. There is no other third-party service in the product: the apps have no analytics, no advertising, no external API of ours and no external API of anyone's.

---

## 10. Warranties and disclaimers

**10.1 Provided as is.** To the fullest extent permitted by law, the apps are provided **as is**, and we disclaim all implied warranties, including merchantability, fitness for a particular purpose, non-infringement and any warranty that the apps will be uninterrupted or error-free.

**10.2 No guarantee of correctness.** The apps read and summarise your content. We do not warrant that the reading guide, the check, the overlap radar, the brief or the attribution is correct, complete, or free of false positives or false negatives. **A bug that the apps do not find is a bug the apps did not find** — your own review remains the control that matters.

**10.3 No guarantee of availability of third-party features.** The AI layer depends on Atlassian's AI features and on your site's allowance for them.

---

## 11. Limitation of liability

**11.1 The cap.** To the fullest extent permitted by law, our total liability arising out of or relating to the apps — for any claim, and in the aggregate — is limited to **the amount you paid us for the apps in the twelve months before the event giving rise to the claim**. The apps are provided at no charge, so that amount is normally zero.

**11.2 What is excluded.** We are not liable for indirect, incidental, special, consequential or punitive damages, for lost profits, revenue, data or goodwill, or for the loss of a merge opportunity — **including a merge that was allowed because a check reported `unknown`, or blocked because it reported a failure**.

**11.3 The claims that are not excluded.** Nothing in these terms excludes our liability for death or personal injury caused by negligence, for fraud or fraudulent misrepresentation, or for anything else that cannot lawfully be excluded. Some jurisdictions do not allow certain limitations, and where the limitation is not permitted, it applies to the greatest extent the law allows.

**11.4 No liability for the merging decision.** To the fullest extent permitted by law, we are not liable for the consequences of a merge decision made by your team, whether the apps were consulted or not.

---

## 12. Indemnities

**12.1 Our promise to you.** We will defend you against a third-party claim that the apps, as published by us and used as permitted, infringe that third party's intellectual property rights, and we will pay the damages finally awarded or agreed in settlement — **provided** that you notify us promptly, let us control the defence, do not settle without our consent, and provide reasonable cooperation. If such a claim is likely to occur, we may modify or replace the affected app; if neither is commercially reasonable, we may terminate your licence and refund the fees you paid for the affected app in the preceding twelve months.

**12.2 Your promise to us.** You will indemnify us against a third-party claim arising from your content, from your use of the apps in breach of these terms or of the Atlassian terms, or from your misuse of the AI features, to the extent permitted by law.

---

## 13. Intellectual property

**13.1 Ours.** The apps, their names, their logos and their icons, and the software behind them, belong to Maziazi Labs and its licensors. The names **Pranata** and **Pranata Bitbucket** are ours; Atlassian, Jira, Confluence, Bitbucket, Rovo and Teamwork Graph are the names of their respective owners, and we claim no right in them.

**13.2 Yours.** Your content, your code, your tickets, your pull requests and your data remain yours. We do not claim ownership of them and we do not use them for our own purposes beyond operating the apps.

**13.3 Feedback.** If you send us a suggestion about the apps, you give us the non-exclusive right to use it without restriction or payment. We will not, however, use your confidential information as a suggestion without your permission.

---

## 14. Suspension and termination

**14.1 For cause.** We may suspend or terminate the licence if you use the apps unlawfully, if you breach these terms or the Atlassian terms in a way that endangers other customers, or if we are required to by law.

**14.2 For convenience.** We may stop offering the apps. We will give reasonable notice before we do, and the apps will keep working for the licence period that follows.

**14.3 Effect.** On termination, the licence ends and the apps must be uninstalled. Uninstalling removes the app's stored data from your site, as described in §3.4 and in the Privacy Policy.

---

## 15. Changes to these terms

- We may update these terms. The **version** and the **effective date** at the top of this document tell you which one you are reading.
- If a change is material, we will tell the people who use the product, and the notice will appear **before** the change takes effect.
- Every version of these terms is kept in a public Git repository: `https://github.com/maziazi-labs/pranata-policies/commits/main/TERMS.md`.
- Your continued use of the apps after a change takes effect is acceptance of the changed terms. If you do not accept them, uninstall the apps.

---

## 16. General

**16.1 Governing law.** These terms are governed by the laws of the Republic of Indonesia, without regard to its conflict-of-law rules.

**16.2 Disputes.** The courts of Yogyakarta, Indonesia have exclusive jurisdiction over any dispute arising out of these terms. **If you are a consumer, this does not take away rights you have under the mandatory law of your country of residence** — you may bring proceedings in the courts there.

**16.3 Notices.** Notices to us go to the support address in [SUPPORT.md](SUPPORT.md). Notices to you are given through the Atlassian console, the app's own surfaces, or the email address of your Atlassian account administrator.

**16.4 Entire agreement.** These terms, together with the Privacy Policy, are the entire agreement between us about the apps, and they replace anything said earlier about them.

**16.5 Severability.** If a clause is found unenforceable, the rest of these terms still applies.

**16.6 No waiver.** A failure to enforce a clause is not a waiver of it.

**16.7 Assignment.** We may assign these terms to a successor of the business; you may not assign them without our written consent.

**16.8 Third parties.** No one other than you and us has any right to enforce these terms.

---

## 17. Contact

| | |
|---|---|
| Publisher | Maziazi Labs |
| Support | maziazidev@gmail.com |
| Postal address | Maziazi Labs, Yogyakarta, Indonesia |

Read the [Privacy Policy](PRIVACY.md) as well: it says what the apps read, what they store, and how long they keep it.
