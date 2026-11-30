---
question: Do I need to build a user data export feature for DPDP portability?
date: 2026-11-30
asked: https://github.com/manikantanandam/apoorva-skip/issues/241
---
No. The DPDP Act has no right to data portability, so nothing in it requires a "download all my data" button or a machine-readable export. What a user can ask for is narrower: "a summary of personal data which is being processed" and of your processing activities, plus the identities of everyone you shared her data with (s.11(1)). That duty applies from **14 May 2027**. An export is a product choice, and it does not by itself satisfy s.11.

## Where the idea comes from

Portability is a GDPR right (Article 20). Teams that copy a GDPR checklist carry it into their India backlog. The DPDP Act gives an individual four rights only: access to information (s.11), correction and erasure (s.12), grievance redressal (s.13) and nomination (s.14). None of them is a right to receive a copy of the data in a reusable format or to have it sent to another service.

## What s.11 asks for instead

A person can ask the Data Fiduciary "to whom she has previously given consent", including where she volunteered data under s.7(a), for three things (s.11(1)):

- a summary of her personal data being processed and of the processing activities (s.11(1)(a));
- "the identities of all other Data Fiduciaries and Data Processors with whom the personal data has been shared", with a description of what was shared (s.11(1)(b));
- any other information the Rules prescribe (s.11(1)(c)).

A summary is not a copy. A page that says "we hold your name, email, phone number, workout logs and payment history; we use them to run your account, bill you and send reminders" meets clause (a). A zip of raw JSON is more than clause (a) asks, and it leaves clause (b) unanswered, because most exports contain no vendor list. The one exception to clause (b) is sharing with an agency authorised by law that asked in writing for an investigation (s.11(2)).

Rule 14(1) adds the mechanics: publish on your website or app how a person makes a rights request and which identifier, such as a username, she must give. Verify against the notified Gazette text.

## What to build

Spend the export sprint on the things the Act does require:

- **A request channel.** A form or email address published in the app, with the identifier you need (Rule 14(1)).
- **A summary view.** Categories of data held and what each is used for (s.11(1)(a)).
- **A recipient list.** Every processor and other Data Fiduciary that receives user data, and what each gets (s.11(1)(b)). You need the same list for your vendor contracts under s.8(2).
- **Edit and delete.** Correct, complete and update on request (s.12(2)); erase on request unless you still need the data for the specified purpose or a law requires you to keep it (s.12(3)).
- **Grievance handling.** A working mechanism (s.8(10), s.13(1)) with a published response period, which Rule 14(3) caps at ninety days.
- **Nomination.** A way to name someone who can act on the user's death or incapacity (s.14(1)).

## A worked example

A Bengaluru habit-tracking app has 40,000 users in India and an open ticket: "data export, required for DPDP portability". The team planned a background job that builds a zip of every table.

Under the Act, the ticket changes. The settings screen gets a "Your data" page listing what is held and why, and a "Who we share with" section naming the cloud host, the email sender, the analytics tool and the payment gateway, with the data each receives. That covers s.11(1)(a) and (b). Profile fields are editable (s.12(2)). "Delete account" erases the data, except invoices the company must keep under tax law (s.12(3)). The privacy page names a contact (s.8(9)) and a grievance response period (Rule 14(3)).

The team may still ship the zip. Users like it, and Apple and Google have their own account rules. If they do, the download needs the same care as any other access path: reasonable security safeguards apply to it (s.8(5)), so ask for re-authentication before releasing a full copy of an account.

## What is still open

Whether a bare list of data categories is enough of a "summary" is untested; there are no Board decisions yet. No extra items have been prescribed under s.11(1)(c) in the Rules as we read them. The Centre may notify startups to whom s.11 does not apply at all (s.17(3)); no such notification has issued.

Ignoring access requests falls under the residual Schedule entry, where a penalty may extend to Rs 50 crore, and only if the Board finds the breach significant (s.33(1)). If you also serve users in the EU, GDPR portability still applies to them under that law.

> Not legal advice. Verify statutory text against the Gazette of India and consult qualified
> Indian legal counsel before acting.
