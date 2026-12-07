# Can I keep order and invoice records when a user deletes their account under the DPDP Act?

> Canonical page: https://dpdp.mksdcommerce.com/answers/can-i-keep-order-and-invoice-records-when-a-user-deletes-their-account/
> Not legal advice. Educational compliance reference only; no lawyer-client relationship arises from its use and the author is not a lawyer. Verify statutory text against the Gazette of India and consult qualified Indian legal counsel before acting.

# Can I keep order and invoice records when a user deletes their account under the DPDP Act?

Yes, for the records a law makes you keep, and only those. The erasure duty in s.8(7) applies "unless retention is necessary for compliance with any law", and the erasure right in s.12(3) has that carve-out too. So tax invoices and books of account stay for as long as tax or company law requires. The rest of the account still has to go.

## What account deletion triggers

A "Delete account" tap is best treated as two things at once, though the Act does not say so. Where consent is your basis, it withdraws that consent, which the user may do at any time under s.6(4). And it is a request for erasure under s.12(3), if deletion is one of the means you publish for rights requests.

Withdrawal means you must stop processing within a reasonable time and make your Data Processors stop, unless the processing is required or authorised under the Act, the Rules or another Indian law (s.6(6)). Then s.8(7)(a) requires you to erase the data, and s.8(7)(b) requires you to make your Processors erase their copies.

The Act's own example is a bank that must keep client identity records for ten years after an account closes: it "shall retain" them (s.8(7), Illustration II).

## What "necessary for compliance with any law" covers

The test is necessity (s.8(7)). Apply it record by record. Ask of each table: which law requires this, and for how long?

- **Tax invoices, order value, payment references, refund entries.** Tax and company law set retention periods for these. Ask your CA which apply and for how long. These stay.
- **The buyer name and address printed on an invoice.** Where invoice rules require them on the invoice, they stay with it. Ask your CA.
- **Login, profile photo, wishlist, browsing history, saved addresses, marketing preferences.** No tax or company law requires these. Today they go. From 14 May 2027, Rule 8(3) may hold them in a restricted archive for a year first (see below).

The exception lets you retain for compliance, not reuse. Mailing a deleted user a "we miss you" offer from the invoice table is new processing with no basis: the Act has only consent or the closed list in s.7 (s.4(1)), and no legitimate-interests ground.

## Refunds, chargebacks and disputes

A payment gateway's dispute window usually comes from its contract and card-network rules. Unless a law or a regulator's direction sets it, it does not fit the s.8(7) exception by itself. Two provisions help, and both are readings, untested before the Board.

First, s.12(3) also allows retention that is "necessary for the specified purpose". If the purpose was fulfilling a paid order, handling its refund is arguably part of that purpose. s.8(7) has no such wording: it requires erasure on withdrawal even if the purpose is still live, so this reading rests on the illustration below and on s.6(6). The Act's shopping illustration points the same way: after withdrawal, the seller "may not stop the processing for supply of the goods already ordered and paid for" (s.6(5), Illustration).

Second, s.17(1)(a) disapplies most of Chapter II, including s.8(7), where processing is "necessary for enforcing any legal right or claim". Contesting a live chargeback arguably fits that wording, since you are enforcing your claim to the payment. Keeping everything for years just in case does not. Even then, s.8(1) and s.8(5) still apply, so the retained records must be secured.

## Worked example: a course marketplace

A learner bought two courses through a payment gateway and now deletes her account. The orders table cascades on delete, so her order rows would vanish with her account. Keep the order rows and cut the link instead:

1. Delete the user row, profile, progress data and marketing consents. Tell the email tool and analytics vendor to erase her too (s.8(7)(b)).
2. Keep the order rows, invoice PDFs and gateway payment IDs. Set the user reference to null.
3. Record against each kept table the law relied on and the date it expires, then erase on that date.

Do not call the kept rows anonymous. An invoice with her name, or a payment ID the gateway can trace to her, is still data about an identifiable individual (s.2(t)). It is personal data you hold lawfully, so s.8(5) security and s.8(6) breach intimation still cover it.

## What to tell users, and when this bites

Say in your notice what survives deletion and why. The Act does not require that line (s.5(1) lists data, purpose, rights and the complaint route), but it heads off erasure complaints. Rule 14(1) will require you to publish how users make rights requests.

Rule 8(3) will separately require personal data, traffic data and logs of processing to be kept for at least one year from the processing. On our reading, untested, a Rule counts as "any law" for s.8(7), so the non-invoice data may then have to sit in a restricted archive for a year before erasure. Verify both Rules against the notified Gazette text, including the exact scope of Rule 8(3). They commence on **14 May 2027**.

Getting erasure wrong falls under Schedule item 7, with a penalty that may extend to Rs 50 crore. That is a ceiling, and applies only if the Board finds the breach significant (s.33(1)).

> Not legal advice. Verify statutory text against the Gazette of India and consult qualified
> Indian legal counsel before acting.
