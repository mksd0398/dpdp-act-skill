# Can I anonymise personal data instead of deleting it under the DPDP Act?

> Canonical page: https://dpdp.mksdcommerce.com/answers/can-i-anonymise-personal-data-instead-of-deleting-it-under-the-dpdp-act/
> Not legal advice. Educational compliance reference only; no lawyer-client relationship arises from its use and the author is not a lawyer. Verify statutory text against the Gazette of India and consult qualified Indian legal counsel before acting.

# Can I anonymise personal data instead of deleting it under the DPDP Act?

Yes, if the result truly identifies no one, but the Act gives you no anonymisation standard to hide behind. The DPDP Act only covers data about an individual "who is identifiable by or in relation to such data" (s.2(t)), so data that no longer identifies anyone falls outside it, and erasure under s.8(7) and s.12(3) has nothing left to bite on. The Act never mentions anonymisation, so whether your method is good enough is something you must be able to prove, not a safe harbour, and it is untested before the Board.

## What the Act actually asks for

Under s.8(7)(a) you must erase personal data, unless a law requires you to keep it, when the person withdraws consent, or as soon as it is reasonable to assume the specified purpose is no longer served, whichever is earlier. Under s.12(3) you must erase it when she asks, unless you still need it for the specified purpose or a law requires you to keep it.

The Act does not define "erase". It lists "erasure or destruction" as kinds of processing in s.2(x), next to "adaptation" and "restriction". So anonymising is not erasure by name. The argument that it satisfies the duty runs through s.2(t): once nobody is identifiable, what remains is not personal data at all. That is a reading, not a holding.

## Anonymised versus masked

The test in s.2(t) is identifiability "by or in relation to" the data. That wording is wide, and the Act does not say who must be able to do the identifying. The safe reading, untested, is that if you or anyone else can link a record back to a person, it is still personal data.

So these are **not** anonymisation:

- Replacing names with a hashed student ID while the ID table still exists.
- Masking phone numbers but keeping date of birth, course, batch and city together.
- Tokens that map back to the original record.

Rule 6(1)(a) lists encryption, obfuscation, masking and virtual tokens as security safeguards for personal data. The Rules treat them as ways of securing personal data, which implies the data is still inside the Act. Verify Rule 6 against the notified Gazette text before relying on its exact wording.

Real anonymisation means dropping direct identifiers, deleting any lookup key, and aggregating what is left so no row points to one person.

## Worked example: graduation offboarding

An ed-tech platform wants a nightly job that, when a student graduates, strips the student's personal data and keeps only cohort statistics: how many students in each batch completed, dropped out, or were placed.

1. **When does erasure fall due?** The specified purpose is whatever your notice said (s.2(za)). If it said "to deliver the course", graduation likely ends it and s.8(7)(a) starts running. If it also named alumni services, it has not ended.
2. **What survives the job?** A table of counts per batch is likely outside s.2(t). A per-student row with name removed but batch, branch, home town and placement company kept is likely still personal data, because a classmate could pick out the one student from Jhansi placed at a given firm.
3. **Small cells.** A batch of four where one dropped out identifies that student to everyone in the batch. Suppress or merge counts below a threshold you write down.
4. **Logs and the one-year floor.** Rule 8(3) requires you to keep personal data, traffic data and logs of the processing for at least one year from the date of processing, and Rule 6(1)(e) requires one year of logs and personal data for security work. A job that wipes everything at graduation may run into that floor. Verify both Rules against the notified Gazette text.
5. **Processors.** If student records also sit with a CRM, LMS or analytics vendor, s.8(7)(b) requires you to make them erase too. Anonymising your own copy does not cover theirs.

## The research route is separate

If the real aim is cohort analysis on data that still identifies people, look at s.17(2)(b) instead. It takes processing necessary for research, archiving or statistical purposes out of the Act, but only if the data is not used to take a decision specific to any student, and only if the prescribed standards are followed. Rule 16 points to the Second Schedule for those standards. It is not a shortcut around s.8(7).

## When this binds, and the exposure

The Rules on security safeguards, retention and erasure (Rules 6 and 8) and the research exemption (Rule 16) commence on **14 May 2027**. Build the job now; none of these Rules binds you before then.

Calling data anonymised when it is not leaves you holding personal data you were meant to erase. Failing s.8(7) falls under Schedule item 7, the residual item, with a penalty that may extend to Rs 50 crore. If that "anonymised" table later leaks and can be re-identified, the s.8(5) security duty, with a ceiling of Rs 250 crore, and the s.8(6) breach notice duty, with a ceiling of Rs 200 crore, come into play. All Schedule figures are ceilings, and the Board must first find the breach significant under s.33(1).

## What to write down

For each job, record which fields go, which are coarsened, the small-cell threshold, that the lookup key is destroyed, and when vendors were told to erase. Under s.8(1) the accountability is yours whatever the vendor or script did, and that note is your evidence.

> Not legal advice. Verify statutory text against the Gazette of India and consult qualified
> Indian legal counsel before acting.
