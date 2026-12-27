---
question: Do I need separate consent to send hashed phone numbers and emails to Google Ads enhanced conversions under the DPDP Act?
date: 2026-12-27
asked: https://github.com/ekoindia/eps-platform/issues/159
---
Yes. A hashed phone number or email is still personal data under s.2(t), and sending it to an ad platform is processing under s.2(x). The Act allows only consent or a use on the closed s.7 list (s.4(1)), and ad measurement is not on that list. So you need consent under s.6(1), asked for as its own choice, not folded into "by continuing you agree to our Privacy Policy". These duties are not enforceable before **14 May 2027**.

## Hashing does not take the data outside the Act

s.2(t) defines personal data as "any data about an individual who is identifiable by or in relation to such data". Enhanced conversions and customer-match uploads work only because the platform can match your hash to one of its own signed-in users. A value sent so that a person can be matched is data by which she is identifiable. The Act's text has no exemption for hashed or pseudonymised data. Hashing helps security (s.8(5)). It does not change the basis you need.

s.2(x) lists "sharing" and "disclosure by transmission" as processing, so the upload itself needs a basis.

## Why no s.7 use fits

There is no legitimate-interests ground in the Act. The nearest s.7 use is s.7(a): data a person "voluntarily provided" for a "specified purpose". A user who types her mobile number to create an account gave it for that purpose. Matching her signup to an ad click is a different one. That leaves consent.

## Why the bundled line fails

s.6(1) requires consent that is "free, specific, informed, unconditional and unambiguous with a clear affirmative action". A single "by continuing you agree" line has three problems:

- **Not specific.** One tap covers account creation and ad sharing. She cannot say yes to one and no to the other.
- **Not necessary.** s.6(1) limits consent to the data "necessary for such specified purpose". Its telemedicine Illustration reads a user's yes down to what the service needs. Sign-up does not need ad measurement.
- **Notice buried in a policy.** s.5(1) requires a notice with or before the request, stating the personal data, the purpose, how to withdraw, and how to complain to the Board. Rule 3 adds that the notice must be understandable on its own and itemise the data. Rule 3 comes from secondary sources here, so verify it against the notified Gazette text.

s.6(10) puts the burden on you to prove notice and consent. Keep a log of who ticked the box, when, and against which notice text.

## What to build

- **A separate, unticked box at signup.** For example: "Share my hashed mobile number and email with Google to measure our ads." Sign-up must work if she leaves it empty, and hashes go only for users who ticked.
- **Language.** Offer the notice and request in English or any Eighth Schedule language (s.5(3), s.6(3)).
- **Withdrawal.** s.6(4) says withdrawal must be as easy as giving consent. A toggle in account settings does that. An "email us to opt out" line does not.

## When a user withdraws

Conversions already sent stay lawful (s.6(5)). From then on, s.6(6) requires you to stop within a reasonable time and "cause its Data Processors to cease". s.8(7) then requires you to erase the data held for that purpose and have your processor erase what you gave it, unless a law requires you to keep it. In practice: stop sending her hashes, and remove her from any customer-match list you uploaded.

## Is the ad platform your processor?

It depends on its terms for the product you use. If it handles the hashes only on your behalf, it is a Data Processor under s.2(k): you need a valid contract (s.8(2)) and stay responsible for what it does (s.8(1)). If it decides its own purposes for the data, it is a Data Fiduciary under s.2(i). Either way, the purpose in your s.5(1) notice must cover the sharing. How the Board will read ad-platform terms is untested.

Servers abroad are not a problem under the Act itself: s.16(1) restricts transfers only to countries the Central Government notifies, and none has been notified. Stricter sectoral rules still apply if you are regulated (s.16(2)).

## Under-18 users

Anyone under 18 is a child (s.2(f)). s.9(3) bars "tracking or behavioural monitoring of children or targeted advertising directed at children". Consent does not cure it. Whether conversion matching counts as tracking is untested, so leave users you know are under 18 out of the upload.

## A worked example

A Pune fintech collects a mobile number and email on its lead form and wants enhanced conversions for leads.

- The form shows a short notice: "your mobile number and email, hashed, shared with Google to measure which ads led to sign-ups", with a withdrawal link and the Board complaint route.
- An unticked box sits under it. Hashes go out only for leads who tick it, and stop when a lead turns the toggle off.
- Leads who signed up earlier under the bundled line are asked afresh. s.5(2) lets processing based on consent given before commencement continue once you send a notice, but whether a bundled line counts as that consent is untested.

A consent failure falls under Schedule item 7, with a ceiling of Rs 50 crore. That is a maximum ("may extend to"), imposed only if the Board finds the breach significant under s.33(1).

> Not legal advice. Verify statutory text against the Gazette of India and consult qualified
> Indian legal counsel before acting.
