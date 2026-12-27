---
question: Do I need separate consent to send hashed phone numbers and emails to Google Ads enhanced conversions under the DPDP Act?
date: 2026-12-27
asked: https://github.com/ekoindia/eps-platform/issues/159
---
Yes. On the natural reading of s.2(t), a hashed phone number or email is still personal data, and sending it to an ad platform is processing under s.2(x). The Act allows only consent or a use on the closed s.7 list (s.4(1)), and ad measurement is not on that list. So you need consent under s.6(1), asked for as its own choice, not folded into "by continuing you agree to our Privacy Policy". These duties are not enforceable before **14 May 2027**.

## Hashing does not take the data outside the Act

s.2(t) defines personal data as "any data about an individual who is identifiable by or in relation to such data". You hold the number the hash was made from, so in your hands it is plainly about an identifiable person. Enhanced conversions work by letting the platform match the hash to its own signed-in users, so on the natural reading she is identifiable there too. The Act has no exemption for hashed or pseudonymised data. This is untested. Hashing helps security (s.8(5)), not your lawful basis.

## Why no s.7 use fits

There is no legitimate-interests ground in the Act. The nearest s.7 use is s.7(a): data a person "voluntarily provided" for a "specified purpose". A user gives her mobile number to create an account. Matching her signup to an ad click is a different purpose, and both s.7(a) Illustrations involve something the person herself asked for.

Some will argue that naming ad measurement in the signup notice makes it the specified purpose (s.2(za)). That is untested and aggressive, so rely on consent.

## Why the bundled line fails

s.6(1) requires consent that is "free, specific, informed, unconditional and unambiguous with a clear affirmative action". A bundled line has three problems:

- **Not specific.** She cannot say yes to the account and no to ad sharing.
- **Read down.** s.6(1) limits consent to the data "necessary for such specified purpose". In its telemedicine Illustration a yes to two things is cut back to the one the service needs. A yes given to open an account risks the same.
- **Notice buried in a policy.** s.5(1) requires a notice with or before the request, stating the personal data, the purpose, how to withdraw and raise a grievance (s.13), and how to complain to the Board. Rule 3 adds that the notice must be understandable on its own and itemise the data. Verify Rule 3 against the notified Gazette text.

s.6(10) puts the burden on you to prove notice and consent. Log who ticked, when, and against which notice text.

## What to build

- **A separate, unticked box at signup.** Sign-up must work if she leaves it empty, and the upload job skips anyone who has not ticked.
- **Language.** Offer the notice and request in English or any Eighth Schedule language (s.5(3), s.6(3)).
- **Withdrawal.** s.6(4) says withdrawal must be as easy as giving consent. A settings toggle does that. "Email us to opt out" does not.

## When a user withdraws

Conversions already sent stay lawful (s.6(5)). After that, s.6(6) requires you to stop within a reasonable time and "cause its Data Processors to cease", and s.8(7) requires you to erase personal data and cause your Data Processor to erase what you made available to it, unless retention is necessary to comply with a law. The Act does not say what happens when the same number is still held for her account. The workable reading, untested: keep the account record, stop sending her hashes, and remove her from any customer-match list you uploaded.

## Is the ad platform your processor?

It depends on what the platform does with the data; start with its terms. If it handles the hashes only on your behalf, it is a Data Processor under s.2(k): you need a valid contract (s.8(2)) and stay responsible for what it does (s.8(1)). If it determines the purpose and means of what it does with the hashes, alone or with you, it is a Data Fiduciary under s.2(i). s.6(6) and s.8(7) reach only Data Processors, so write the stop-and-erase duty into the contract or use the product's settings. Either way, the purpose in your s.5(1) notice must cover the sharing. How the Board will read ad-platform terms is untested.

## Under-18 users

Anyone under 18 is a child (s.2(f)). s.9(3) bars "tracking or behavioural monitoring of children or targeted advertising directed at children". Consent does not cure it. Whether conversion matching counts as tracking is untested. s.9(3) has no knowledge threshold, so leave out any user your records or age check suggest is under 18.

## A worked example

A Pune fintech collects a mobile number and email on its lead form and wants enhanced conversions for leads.

- The form shows a short notice: "your mobile number and email, hashed, shared with Google to measure which ads led to sign-ups", with a withdrawal link, a grievance contact and the Board complaint route.
- An unticked box sits under it. Hashes go out only for leads who tick it, and stop when a lead turns the toggle off.
- Leads who signed up earlier under the bundled line are asked afresh. s.5(2) lets you keep processing, for what she consented to before commencement, until she withdraws, and requires a notice as soon as reasonably practicable. Whether a bundled line counts as that consent is untested.

A consent failure falls under Schedule item 7, with a ceiling of Rs 50 crore. A s.9 breach falls under Schedule item 3, ceiling Rs 200 crore. These are maximums, not predicted fines, imposed only if the Board finds the breach significant under s.33(1).

> Not legal advice. Verify statutory text against the Gazette of India and consult qualified
> Indian legal counsel before acting.
