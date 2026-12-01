# What consent records do I need to keep under the DPDP Act, and can I keep them after a user withdraws consent?

> Canonical page: https://dpdp.mksdcommerce.com/answers/what-consent-records-do-i-need-to-keep-under-the-dpdp-act/
> Not legal advice. Educational compliance reference only; no lawyer-client relationship arises from its use and the author is not a lawyer. Verify statutory text against the Gazette of India and consult qualified Indian legal counsel before acting.

# What consent records do I need to keep under the DPDP Act, and can I keep them after a user withdraws consent?

The DPDP Act does not list the fields of a consent log, but where consent is your basis and is questioned in a proceeding, you must prove that a notice was given and that consent was given in line with the Act (s.6(10)). So log who consented, the notice version and language, each purpose, the action taken, the time, and any withdrawal. After a withdrawal, erase the data unless a law requires you to keep it (s.8(7)); on our untested reading, keep at least the consent record for a year (Rule 8(3)). None of this binds before **14 May 2027**.

## Why the record is the compliance artefact

s.6(10) says the Data Fiduciary "shall be obliged to prove that a notice was given by her to the Data Principal and consent was given by such Data Principal to the Data Fiduciary in accordance with the provisions of this Act and the rules made thereunder."

The Act has only two bases: consent, or a listed legitimate use (s.4(1)). If you cannot prove consent in a proceeding, it fails as your basis, and unless a s.7 use covers the processing you have none. A breach without its own Schedule entry falls under the residual item: a penalty that "may extend to" Rs 50 crore (Schedule item 7). That is a ceiling, and the Board can impose a penalty only if it finds the breach significant (s.33(1)).

## What to record, and the provision each field proves

| Field | What it proves |
|---|---|
| Notice version, with the exact text archived | A notice came with or before the request (s.5(1)), itemising the data and purpose and giving the withdrawal and complaint routes (Rule 3) |
| Language offered and language chosen | The English or Eighth Schedule language option (s.5(3), s.6(3)) |
| Each purpose consented to, separately | Consent was specific and limited to the data needed for that purpose (s.6(1)) |
| The action taken (box ticked, button tapped) and its timestamp | A "clear affirmative action" (s.6(1)), not a pre-ticked box or silence |
| A stable identifier for the person | Whose consent it was |
| Withdrawal: time, channel, and when processors were told to stop | Withdrawal was as easy as giving consent (s.6(4)) and processing stopped within a reasonable time, including at processors (s.6(6)) |
| For users from before commencement: when the catch-up notice went out | The notice owed under s.5(2) |

s.6(10) applies only where consent is the basis. Volunteered data can rest on s.7(a), which covers only "the specified purpose for which the Data Principal has voluntarily provided her personal data". Record what that purpose was, or you cannot show where it ends.

## After withdrawal: delete the data, keep the proof

On withdrawal you must stop processing within a reasonable time, and make your processors stop (s.6(6)). You must also erase the data, and have your processors erase it, "unless retention is necessary for compliance with any law for the time being in force" (s.8(7)).

From 14 May 2027, Rule 8(3) requires a Data Fiduciary to keep personal data, associated traffic data and other logs of the processing for at least one year from the date of that processing. Read literally, that floor also covers the personal data itself, which pulls against s.8(7); which wins is untested. On the narrower reading used here, at least the consent and withdrawal entries are logs of the processing and must be kept for a year. The Act sets no period for keeping proof of consent, and a stub that identifies a person is still personal data that s.8(7) tells you to erase. Keep the stub small: no documents, no answers, nothing beyond what proves the consent.

Rule 8(3) and Rule 3 come from the DPDP Rules, 2025: verify against the notified Gazette text before relying on them.

## A worked example

A loan-matching app asks small-business owners to upload bank statements. The consent screen, notice version 3, is shown in Hindi because the owner picked Hindi. It has two unticked boxes: "Share my statement summary with up to three lenders" and "Send me offers on WhatsApp". The owner ticks the first only. The app logs the application reference, a hash of the phone number, notice v3, language hi, purpose "lender matching" = yes, purpose "offers" = no, and the time of the tap.

Two months later the owner taps "Withdraw" on the same screen. The app stops matching, tells its document-storage vendor to delete the file, and logs the time of the withdrawal and the vendor's deletion confirmation. It deletes the statements and summary. The stub (reference, phone hash, notice version, language, choices, timestamps) is deleted one year after the last processing, unless another law, such as a lender's sectoral rules, requires longer (s.8(7)).

## What is not required

- **A particular format or tool.** Neither the Act nor the Rules prescribe a log schema.
- **A Consent Manager.** A person "may" use one (s.6(7)). On our reading, you do not have to integrate one.
- **A Data Protection Officer.** Only a notified Significant Data Fiduciary must appoint one (s.10(2)(a)). Everyone else lists a contact person in the consent request (s.6(3)).

Still open: there is no Board decision yet on what evidence satisfies s.6(10), or on how Rule 8(3) sits with erasure under s.8(7).

> Not legal advice. Verify statutory text against the Gazette of India and consult qualified
> Indian legal counsel before acting.
