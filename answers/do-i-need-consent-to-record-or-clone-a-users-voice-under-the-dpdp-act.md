---
question: Do I need consent to record a user's voice or build a voice clone under the DPDP Act?
date: 2026-12-08
asked: https://github.com/ragleap/ragleap-core/issues/763
---
Yes. A voice recording of someone who can be identified is personal data under s.2(t), and recording, storing and "adaptation" of it are all processing under s.2(x). The Act allows only consent or a use on the closed s.7 list (s.4(1)). s.7(a) may cover a user who uploads her own sample for her own clone, but not model training or cloning anyone else, so in practice you need the speaker's consent under s.6(1). None of this is enforceable before **14 May 2027**.

## Voice is not a special category

Many guides call a voiceprint "biometric data" and reach for stricter GDPR-style rules. The DPDP Act has no sensitive-data tier. Voice samples get the same treatment as an email address: a lawful basis under s.4(1), notice, security and erasure.

## Which basis: s.7(a) or consent

s.7(a) covers data a person "voluntarily provided" for a "specified purpose", as long as she has not said she does not consent. A user who uploads her own sample to make her own clone may fit that, for that one purpose.

It stops there. Using the same audio to train or improve your base model is a different purpose, and s.7(a) does not stretch to it. Ask for that separately. s.6(1) says consent must be "specific" and limited to the data "necessary for such specified purpose", and its telemedicine Illustration shows an over-broad yes being read down to what the service needs.

Consent is safer even where s.7(a) might work: s.6(10) puts the burden on you to prove notice and consent. Keep a record of who, when, which purpose and which notice version.

## Cloning someone else's voice

The person whose voice is in the file is the Data Principal (s.2(j)), not the person who uploaded it. A user who uploads her manager's voice note cannot consent for him. Have the speaker herself consent, for example by reading a short consent sentence inside your app.

"It was on YouTube" is not a clean answer. s.3(c)(ii) takes out data a person made public herself, and the Illustration is a blogger's own post. Whether that lets you clone a podcaster from her public episodes is untested.

## What the consent flow needs

- **Notice first.** s.5(1) requires a notice with or before the request, naming the data (raw audio, the voice model or embedding), the purpose, how to withdraw, and how to complain to the Board. Rule 3 adds that the notice must stand on its own, itemise the data and give a withdrawal link. Rule 3 comes from secondary sources here, so verify it against the notified Gazette text.
- **Language.** Offer the notice and request in English or any Eighth Schedule language (s.5(3), s.6(3)).
- **A clear action.** s.6(1) needs "a clear affirmative action". An unticked box, or a recorded spoken yes to a specific question, works. Silence does not.
- **Children.** Anyone under 18 is a child (s.2(f)). Before you record a child's voice, s.9(1) requires verifiable consent of a parent.

## Storing embeddings instead of raw audio

Keeping only a speaker embedding is good practice, but it does not take you outside the Act. If the embedding can be tied back to a person, it is still personal data under s.2(t).

s.8(5) requires reasonable security safeguards for both. Rule 6 lists minimums such as encryption, access control and access logs. Rule 6 also asks you to keep logs for a year, but nothing in it requires those logs to contain audio or transcripts. Verify Rule 6 against the Gazette text.

A leaked voice model is a personal data breach under s.2(u). s.8(6) requires you to tell the Board and each affected person. There is no harm threshold.

## Withdrawal and deletion

Under s.6(4) a user can withdraw as easily as she agreed. Clips generated before that stay lawful (s.6(5)). After it, s.6(6) requires you to stop processing within a reasonable time and cause your Data Processors to stop. Then s.8(7) requires you to erase her data and have your processors erase theirs, unless another law requires you to keep it.

In practice: delete the raw audio, the embedding and the fine-tuned voice, and tell your TTS or GPU vendor to delete its copies.

No section of the Act deals with watermarking synthetic speech or impersonation by a clone. Those sit under other law.

## A worked example

A Bengaluru edtech lets teachers clone their voice to narrate recorded lessons. A teacher records two minutes of sample audio.

- One notice: "your voice samples and a voice model made from them, used only to narrate your lessons on our platform", a withdrawal link and the Board complaint route, in English, Kannada or Hindi at her choice.
- A separate, unticked box: "use my samples to improve our base voice model". Saying no costs her nothing.
- If she leaves and withdraws, the company deletes the samples and model, and tells its cloud TTS vendor to delete its copies.
- A student's voice in a recorded doubt session needs a parent's verifiable consent under s.9(1), or should not be cloned at all.

The penalty ceilings are Rs 250 crore for weak security (Schedule item 1), Rs 200 crore for children (item 3) and Rs 50 crore for consent failures (item 7). They are maximums ("may extend to"), imposed only if the Board finds the breach significant under s.33(1).

> Not legal advice. Verify statutory text against the Gazette of India and consult qualified
> Indian legal counsel before acting.
