---
question: Can I make my app 18+ only to avoid DPDP parental consent, and is a self-declared age checkbox enough?
date: 2026-12-30
asked: https://github.com/Aryankpoor/welp/issues/58
---
An 18+ rule is the right policy, but it does not switch the law off. The DPDP Act requires "verifiable consent of the parent" before you process "any personal data of a child" (s.9(1)), and a child is anyone under 18 (s.2(f)). On its text the duty turns on whether the user is in fact a child, so a self-declared "I am 18 or older" checkbox is worth having as evidence of diligence, but it is not parental consent and not a safe harbour.

## Why the age is 18, not 13

Under the DPDP Act a child is an individual who "has not completed the age of eighteen years" (s.2(f)). There is no teen tier. A 17-year-old freelancer is a child for s.9.

The Central Government can notify a lower age for a specific Data Fiduciary whose processing is "verifiably safe" (s.9(5)). That is granted by notification, not self-declared, and none has been notified.

Separately from the DPDP Act, the Indian Contract Act, 1872 treats a minor as not competent to contract. For a product whose users issue invoices, that is a second reason to hold the line at 18.

## What the checkbox does and does not do

s.9(1) has no knowledge qualifier and no audience test. It says the Data Fiduciary shall obtain parental consent "before processing any personal data of a child". On that text, if a 16-year-old ticks the box and signs up, you are processing a child's data without that consent.

Her false declaration does not shift the duty. You stay responsible "irrespective of any agreement to the contrary or failure of a Data Principal to carry out the duties provided under this Act" (s.8(1)). The s.15 duties do not include a duty to state your age truthfully. The nearest one is "not to impersonate another person" (s.15(b)), which is a different thing.

What the checkbox buys you:

- **Fewer minors in the system.** That is the real goal.
- **Evidence of measures.** You must implement "appropriate technical and organisational measures" to observe the Act (s.8(4)). An age gate, enforced on the server, is one.
- **Mitigation.** If the Board ever looks at it, the nature, gravity and duration of the breach (s.33(2)(a)) and what you did once you found out (s.33(2)(e)) both count.

How the Board will treat a Data Fiduciary that was lied to is **untested**. There are no Board decisions yet.

## Do not over-collect to prove age

The instinct is to ask every user for a date of birth or an ID. Consent is "limited to such personal data as is necessary for such specified purpose" (s.6(1)). A birth date is not needed to send an invoice. Collecting one for an age check is your choice; s.9(1) does not in terms require it of every user. A yes/no attestation collects less than a date of birth, and far less than an ID scan.

Rule 10(1) sets out how to check that the person consenting **as a parent** is an identifiable adult. On the reference summary, it does not tell you to verify the age of every user. Rules 10 and 12 are taken here from secondary sources: verify against the notified Gazette text.

## Children's data that other people type in

Your users may name a minor on an invoice: a tutor billing a 17-year-old student, a coaching centre listing a child on a fee receipt.

For that content, the business that creates the invoice decides the purpose. On one reading that makes it the Data Fiduciary (s.2(i)) and your platform a Data Processor acting on its behalf (s.2(k)), so the s.9(1) duty sits with your user. That reading is **untested**: s.2(i) also covers a person who determines purpose and means "in conjunction with other persons", and you design the means. If you use recipient data for your own purposes, such as product emails to recipients, you are a Data Fiduciary for that use.

Either way, keep recipient data out of ad and behavioural tooling. s.9(3) bars "tracking or behavioural monitoring of children or targeted advertising directed at children", and consent does not cure it.

## Worked example: a small invoicing app

The app lets freelancers create an account, or send one invoice as a guest. Its privacy notice says the app is not meant for minors, but signup asks nothing about age.

1. Add a required, unticked box at signup and at guest send: "I am 18 or older". Reject the request on the server if it is missing, including direct API calls.
2. Store the attestation with a timestamp. A date-of-birth field is optional.
3. Align the Terms, the privacy notice and the signup copy on 18.
4. Write a support playbook for a suspected minor. Ask the user to confirm her age and pause the account meanwhile. If she is under 18, stop: s.9(1) allows processing only with verifiable parental consent. Erase the data once the purpose is no longer served, unless a law requires you to retain it (s.8(7)).
5. Publish a privacy contact so a parent can reach you (s.8(9)).
6. Load no ad pixels on pages that show invoice recipients.

## When this bites

Rules 10 and 12 and the other substantive Rules apply from **14 May 2027**. Until then these duties are not yet enforceable. For a breach of the children's obligations the penalty may extend to Rs 200 crore under the Schedule, and only if the Board finds the breach "significant" (s.33(1)). That is a ceiling, not a predicted fine.

> Not legal advice. Verify statutory text against the Gazette of India and consult qualified
> Indian legal counsel before acting.
