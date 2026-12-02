---
question: Can I send customer data to the OpenAI or Gemini API under the DPDP Act?
date: 2026-12-02
asked: https://github.com/Kamra-PMS/kamra-pms/issues/88
---
Yes, if the AI step serves a purpose you already have a basis for (s.4(1)), the provider processes the data on your behalf under a valid contract (s.8(2)), and the country is not one the Centre has restricted (s.16(1)). The Act does not ask for a separate consent for each vendor or for each transfer abroad. You stay responsible for what the provider does on your behalf (s.8(1)), so send as little as you can. These duties apply from **14 May 2027**.

## Is the AI provider your processor?

A Data Processor is "any person who processes personal data on behalf of a Data Fiduciary" (s.2(k)). An API that takes your prompt, returns an answer and uses the data for nothing else fits that description.

It changes if the provider may use your prompts to train or improve its own models. The provider is then deciding a purpose of its own, which points to it being a Data Fiduciary for that use (s.2(i)). Your customer did not agree to that, and the Act has no legitimate-interests ground to fall back on. How the Board will classify model providers is untested.

So read the terms for the exact plan you pay for. Check three things: whether prompts are used for training, how long they are stored, and whether other companies receive them.

Staff pasting customer details into personal chatbot accounts is the weak spot. Your business may have no contract there, and s.8(2) allows a processor for offering goods or services "only under a valid contract".

## Do you need fresh consent?

- **Same purpose, new tool.** A customer messages you about a booking and a model drafts the reply. If she volunteered her details for that, s.7(a) can cover it until she indicates that she does not consent. If you rely on consent, the purpose in your notice must already cover answering her (s.5(1), s.6(1)).
- **New purpose.** Scoring customers for upselling, or building a training set from old chats, is not what she wrote to you for. Get consent for it, with its own notice.

The notice must state the personal data and the purpose (s.5(1)), not the AI provider's name. Name it anyway: a customer whose data you process on consent or under s.7(a) can ask which processors you shared it with (s.11(1)(b)).

## Send less

Consent reaches only "such personal data as is necessary for such specified purpose" (s.6(1)). A model does not need a passport number to draft a check-out reply. s.7(a) has no such necessity wording, but the security duty applies on either basis (s.8(5)), and Rule 6(1)(a) lists masking and virtual tokens among the measures.

Masking lowers the risk. It does not take you outside the Act if the person is still identifiable by or in relation to what is left (s.2(t)). A name with a room number and dates usually still points to someone.

## Does the data have to stay in India?

Not under the general rule. s.16(1) lets the Centre restrict transfers to countries it notifies, and we know of no such notification so far. Rule 15 lets the Centre set requirements about making data available to a foreign State. Stricter laws for your sector still apply (s.16(2)), so a lender or insurer should check its regulator first.

A model on your own server removes the model provider and the transfer. Your other duties stay.

## A worked example

A 20-room hotel in Goa runs its bookings on a software product with an AI assistant. A guest messages: "Can I check out at 2 pm?" The assistant pulls her booking and sends her name, phone, passport number and dates to a model hosted abroad.

The hotel decides why and how guest data is used, so it is the Data Fiduciary (s.2(i)). The software company is its processor, and the model provider sits further down the chain. The Act has no separate rules for sub-processors, so the hotel's contract with the software company should cover them.

Before May 2027 the hotel:

1. Gets the software company to confirm in writing which model provider is used, that prompts are not used for training, and when they are deleted.
2. Turns on masking, so the model sees "Guest, room 12, check-out 11 am" and no phone or passport number.
3. Adds a line to its guest notice: "We use an AI service to help draft replies to your messages", with the provider's name.
4. Makes sure the contract covers security safeguards (Rule 6(1)(f)), deletion (s.8(7)(b)) and quick breach reports, because the hotel must tell the Board and each affected guest (s.8(6)).

## What it costs to get wrong

Using a processor without a valid contract falls under the Schedule's residual item, which may extend to Rs 50 crore. Failing to take reasonable security safeguards may extend to Rs 250 crore. Both are ceilings, and the Board must first find the breach significant (s.33(1)).

You can skip GDPR transfer paperwork: the Act has no standard contractual clauses or transfer impact assessments. It also has no separate sensitive-data category for health or ID data, though sector rules may add duties.

If customers may be under 18, stop and check s.9 first: it requires verifiable parental consent (s.9(1)) and bars tracking and behavioural monitoring of children (s.9(3)), subject to prescribed exemptions (s.9(4)).

Points resting on Rule 6 and Rule 15: verify against the notified Gazette text.

> Not legal advice. Verify statutory text against the Gazette of India and consult qualified
> Indian legal counsel before acting.
