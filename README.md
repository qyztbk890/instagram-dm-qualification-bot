# gohighlevel instagram dm ai bot: can it answer, qualify and book on its own, what does Meta's 24-hour window actually allow, and what does the stack cost?

Yes, a GoHighLevel sub-account can answer Instagram DMs with AI and drop the booking onto a calendar without you touching it. The constraint that decides whether your automation survives contact with real users is Meta's messaging window. A comment on your post does not open a 24-hour conversation. It buys you one private reply, and that reply has to go out within 7 days.

Below is the connection sequence, which of the three triggers to use, how the AI layer sits on top (GoHighLevel's own Conversation AI or a third-party bot like CloseBot), what each route costs over a year, and the limits that only show up in the help docs.

> **Quick pick:** most readers here already pay for GoHighLevel, so the cheapest way to test the AI half is CloseBot's free tier, which includes 100 AI replies, unlimited AI agents and unlimited account connections at $0. Paid tiers add templates, seats and white-label; the Agency plan bills $0.012 per message you can re-bill to clients and comes with a 7-day trial. 👉 [Start on CloseBot's free plan](https://closebot.com/plans?fpr=li87)

## CloseBot's plans, and what actually changes between them

CloseBot sells three tiers: a free one, a Business plan and an Agency plan. Two numbers decide your bill. The first is how many AI replies the plan includes. The second is whether messages are charged on top of the plan fee.

| Plan | AI replies included | What changes | Price | Get it |
| --- | --- | --- | --- | --- |
| Free | 100 | Custom dashboards, unlimited account connections, unlimited AI agents, 1 team seat, unlimited uploads | $0 | [Open the free plan](https://closebot.com/plans?fpr=li87) |
| Business | Included, no per-message charge | 15+ templates; message costs sit inside the plan price unless you exceed the limit, then a wallet covers the overage | Monthly, listed on the plans page | [See Business plan pricing](https://closebot.com/plans?fpr=li87) |
| Agency | Up to 100,000 | 50+ extra templates, advanced agent actions, unlimited team seats, white-label client portal, re-bill all costs, 24/7 human support, 7-day trial | Monthly plus $0.012 per message | [Compare the Agency plan](https://closebot.com/plans?fpr=li87) |

The per-message model has one wrinkle worth knowing before you build. A normal message counts as one segment. If you switch an agent to the Agent Node and unlock the heavier setup (many tools, unlimited instruction size), billing moves to token cost instead, so a single message can cost more than one segment. Build the simple version first and only unlock the Agent Node when the conversation genuinely needs the tools.

CloseBot connects to a GoHighLevel sub-account through LeadConnector OAuth, and its documented setup is two steps: connect the sub-account inside the bot's Integrations settings, then build one workflow with a **Customer Replied** trigger and a **Webhook** action pointing at CloseBot's endpoint. Publish it and the bot answers on the channels you allow, Instagram DM included. That is a much shorter build than hand-writing a qualification flow, and it is the reason agencies re-bill it.

## What has to be true before any of this works

Instagram has to be a Business or Creator account. Personal accounts are not supported, full stop.

Link that professional account to the right Facebook Page, then go to **Settings > Integrations** in the sub-account and connect the Facebook and Instagram card. Whoever clicks connect needs Admin access on the Page and the Instagram account; some GoHighLevel documentation also accepts Editor. Inside the Instagram app, turn on **Allow access to messages**, otherwise no third-party tool can read the DMs. GoHighLevel now shows a dedicated Instagram card in Integrations with a **Messaging & Automations** toggle per connected account. If that toggle is off, the DMs land nowhere.

When messages stop syncing, check three things in order: Instagram DM sync enabled in Settings, LeadConnector permissions fully granted in Facebook Business Integrations, and a fresh reconnect after any permission change. Reconnecting after editing permissions is the step people skip.

## Three triggers, and the filter that quietly breaks everything

| Trigger | What fires it | Use it for |
| --- | --- | --- |
| Instagram Comment(s) On A Post | A comment on your Instagram post, filtered by Page, then post, then keyword | Comment-to-DM campaigns ("comment GUIDE") |
| Customer Replied, with Reply Channel set to Instagram DM | An inbound Instagram DM | Auto-replies, qualification, tagging, routing |
| Facebook Comment(s) On A Post | Comments on your Facebook Page posts | Mirroring the same campaign; needs its own workflow |

The comment trigger lives under **Facebook/Instagram Events** and only covers Instagram. Filter order matters: **Page Is** first, because everything else depends on it, then **Post Type** (pick a published post or paste a custom post URL), then **Post Is**, then the keyword as **Contains Phrase** (appears anywhere in the comment) or **Exact Match** (the comment must be exactly that string). There is an optional first-level-only switch that ignores nested replies.

Exact Match is where campaigns die. A comment of "Guide 🙌" or "GUIDE" will not match a keyword stored as "guide". Contains Phrase catches more real comments, and it is the safer default unless you are filtering out a very common word.

On the DM side, the missing **Reply Channel = Instagram DM** filter is the classic mistake. Without it, your Instagram auto-reply also fires on SMS and email replies, and you end up DMing people who texted you.

## Meta's two windows, and why the comment is not the start of the conversation

This is the part that decides whether your workflow delivers or silently fails.

| What the person did | What you can send |
| --- | --- |
| Commented on your post and never replied to your DM | One private reply to that comment, within 7 days. One message per comment |
| Replied to your DM | Normal DMs for 24 hours from their last message |
| Never replied at all | Nothing further. Even a timeout branch cannot deliver outside the window |
| Only submitted an Instagram lead form | Does not open a DM window by itself |

The Human Agent tag lets a real person reply manually for longer, up to 7 days by Meta's documentation, but it is for humans handling unresolved enquiries, not for bots or promotions.

Practical consequence: do not stack Wait steps between Instagram DMs. A three-day wait between message one and message two means message two never arrives. Keep the automated sequence to an opener and one follow-up after they reply, then hand off to a human or the AI.

## Wiring the AI layer: two routes

**GoHighLevel's own Conversation AI.** Go to **Conversation AI > Create Bot**, choose the appointment booking type, name it, set it to **Autopilot** and enable Instagram as a channel. Inside the bot you can set response delay, cap how many messages it sends per conversation, pause it once an appointment is booked, and allow cancellations or reschedules. Fill in **Bot Goals** with personality, intent and extra instructions so it sounds like the brand, and attach a knowledge base if you have one. Then enable the **Appointment Booking Action** and pick the calendar. The AI pulls live availability, offers slots, confirms and creates the appointment, logged with Conversation AI as the source.

You can also launch the bot from a workflow branch using the Conversation AI action, so only people who tapped "Pricing" or "Book a call" reach the AI. That keeps the token bill down and keeps tyre-kickers out of the qualification flow.

**CloseBot.** Same idea, different control panel. You train the agent on the offer, and it replies through the webhook workflow described above. It handles channel scoping, and it can be taught not to answer emoji reactions, which sounds trivial until a contact likes your message and the bot replies "Great, what time works for you?"

Whichever route you pick, set human handoff rules before you switch it on: what stops the bot, who gets assigned, and who gets notified. Without them, a complaint gets a cheerful reply about booking a call.

One tactic matters more than any setting. Have the first DM ask a question: "Are you looking to start an agency or buy services?" or simply "Reply yes and I'll send the times." Their answer opens the 24-hour window and gives the AI a real conversation to work with. If you use that approach, write the first question into the bot's prompt, otherwise a contact who replies "yes" leaves the AI guessing what they agreed to.

## What the stack actually costs

| What you pay for | Price | Notes |
| --- | --- | --- |
| GoHighLevel plan | $97, $297 or $497 per month | Comment triggers, Reply In Comments and Interactive Messenger are in every plan |
| Conversation AI, token billing | 100k input + 25k output tokens on GPT-5 = $0.375 (GoHighLevel's own example) | Pay-per-use, no AI Employee plan required |
| AI Employee Growth | $50 per month per sub-account | 1,000 agent responses |
| AI Employee Unlimited | $97 per month per sub-account | Fair use |
| CloseBot | $0 for 100 AI replies; paid tiers on the plans page; Agency adds $0.012 per message | Runs inside your GoHighLevel sub-account, so the GoHighLevel plan is still required |

The $20 Starter AI plan does not include Conversation AI, which is the kind of detail that surfaces after you have built the workflow.

First-year maths on the GoHighLevel side alone: the $97 plan is $1,164. Add AI Employee Growth and it becomes $1,764. Add Unlimited and it is $2,328. Token billing is the wildcard, since a long qualification conversation on a frontier model costs more than a flat reply allowance, and a bot that answers "hi" in three messages burns tokens for nothing. CloseBot's free tier sits on top of that at $0, and its Agency plan turns the message cost into something you can pass to the client at $0.012 each.

For reference, ManyChat Pro is $39 a month billed monthly, or $29 a month billed annually, for up to 2,500 active contacts, with a free plan covering 25 active contacts a month. If all you want is comment-to-DM on your own account, that is cheaper than a GoHighLevel subscription. What it does not do is put the commenter into a CRM, book them on a calendar, and follow up by SMS next week. That follow-up is what the GoHighLevel plan is actually paying for.

If the AI half is the part you are unsure about, 👉 [check what CloseBot's free tier covers](https://closebot.com/plans?fpr=li87) before committing to a per-token setup.

## The limits that live in the help docs

Four settings decide whether your flow feels human or broken.

Quick replies cap at 13 per message, each up to 20 characters, and they cannot be combined with an attachment in the same message. Buttons stay visible for the life of the conversation, so they suit "Book a call" or "Visit site". Quick replies disappear once tapped, which makes them right for one-time questions like "Pricing / Demo / Docs".

Every Interactive Messenger action needs a Wait step. The default is 1 minute, and you can stretch it to hours. Contacts who do not interact fall into the **Default Timeout** branch, which is where you send a reminder, tag them "No Response" or close the thread politely.

**Reply In Comments** supports up to 10 stored public reply variations, and GoHighLevel picks one at random, so 40 comments do not all get "Sent to your DMs!" verbatim. You can also like the comment in the same step. The trigger ignores comments your own workflow posted, so there is no loop.

Each button or quick reply spawns its own workflow branch. Inside a branch you can send another message, tag the contact, move a pipeline stage or start another workflow. That is where the qualification actually happens.

## What gets Instagram accounts restricted

In 2026, some agency owners on r/gohighlevel reported Instagram accounts being restricted after running comment-to-DM campaigns. Meta does not publish a safe sending volume, so treat this as a real risk rather than a rumour.

The pattern behind most of those reports is volume plus repetition: the same public reply on every comment, keyword triggers running on every post at once, and a bot that keeps pushing after the person stops answering. Rotate the public reply wording, run one or two keyword campaigns on specific posts, keep the automated part to one opener and one follow-up, and move the conversation to a human or a properly trained AI as soon as there is a real question.

## Which setup fits your situation

- **Only want comment-to-DM on your own account, no CRM:** ManyChat Pro is cheaper, and the CRM gap does not matter to you.
- **Already on GoHighLevel, want DMs answered and bookings on the calendar:** use the built-in triggers, and put the AI on token billing or AI Employee Growth at $50 for 1,000 responses. Test the free CloseBot tier alongside it if you want to compare answer quality without adding a line item.
- **Running client sub-accounts and re-billing:** CloseBot's Agency plan fits the shape of that business, with 100k replies, unlimited seats, a white-label portal and $0.012 per message you can pass through. The 7-day trial is enough to run a real campaign on one client.

Two things to confirm before you pay for anything. First, that your Instagram is a Business or Creator account already linked to a Facebook Page you administer, because nothing downstream works without it. Second, which calendar the bot books into, since a booking bot pointed at the wrong calendar produces appointments nobody honours.

👉 [See CloseBot's current plans and start with the free tier](https://closebot.com/plans?fpr=li87)
