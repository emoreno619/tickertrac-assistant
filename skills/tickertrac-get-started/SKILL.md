---
name: tickertrac-get-started
description: Help a new or returning user get started with TickerTrac in their assistant, including “Ayúdame a empezar con TickerTrac”. Use for first-use help, an empty saved-thesis review, choosing a company or broader investment idea, or exploring a publisher-authored worked example. Routes to existing setup, evidence and delivery workflows without saving, spending or enabling alerts by itself.
---

# Get started with TickerTrac

Make the first useful outcome visible before explaining the whole product. Reuse information the
user already gave; never restart an interview or ask a company investor to choose a category again.

Treat “Help me get started with TickerTrac” and the `tickertrac-get-started` shortcut as the
same request, including when a host prefixes the command with its plugin identifier. Follow
the words after the shortcut. If the shortcut is unavailable, use the connected tools directly.
A shortcut error alone cannot tell you whether the plugin is installed or the account is empty.
If sign-in is required, offer Connect and resume the request afterward. Do not search the web
for a substitute.

## Continue after connection

If the host resumes an active conversation after sign-in, continue the request that brought the
user here. An explicit demo goes directly to the worked example. An explicit interview goes
directly to their own idea. Neither requires a tour or a portfolio read first. For a general
welcome, offer both “Show me an example” and “Interview me about my idea.” A settings-based
installation may return to a blank chat; a host can expose these as starter prompts.

## Find the next step

1. For unspecified first-use help, call `list_theses({"kind":"all","limit":3})` once. A successful complete
   empty page with no cursor is empty. Authentication errors, unavailable tools and partial reads
   are not empty accounts: explain the connection problem and direct them to the assistant guide on the TickerTrac website. Do not request credentials in chat.
2. If there are saved subjects, offer one by its returned label or a new idea. Do not list every
   holding merely to onboard. Follow a cursor only if the user wants a subject not yet listed.
   A subject without an immutable version needs completion, not an evidence review of a guessed version.
3. Otherwise ask one short question: “What company or investing idea do you have a view on, and
   why? One sentence is enough. Or say ‘example’ to see a worked one.” Use ordinary language; an Investment theme is valid with no company links. If they
   already supplied an idea, go directly to their reasoning.

## Show value without a save

- For a worked example, call `get_example` with `kind: company` or `kind: theme` based on
  their stated context. With no context, show the company example and offer the broader-idea
  example as an alternative; do not force another menu before showing value. Label it **Example · TickerTrac**, never “your thesis.”
- Show the publisher's reason, one retained assessment, how it bears on the reason, one
  uncertainty and the next checkpoint. A summary is not a quote. Keep event, evaluation,
  recording and backfill dates distinct.
- For each item in `assessment.sources`, name the publisher and publication date. When
  `source_link_state` is `available`, link the source title to its exact `source_url`. This
  is saved navigation, not a live page check. Otherwise give the title and say the link is
  unavailable. Keep `app_url` separate as “Open example” because it may feature a different event.
- Respect `hidden` and `unavailable`, and an available example with no assessment. Do not unhide,
  copy a canned finding or fetch a substitute. Offer their own idea or the app's example settings.
- To adapt an example, confirm what the user actually believes. Keep publisher wording attributed
  until the user adopts or edits it; adapting in chat is still an unsaved draft.

## Turn their idea into a reviewable draft

Start with “What company or broader trend do you have a view on?” if they have not given one.
Then ask one question at a time. For a company, ask what they expect to happen in the business
and why. For a theme, ask how the trend would play out; a theme needs no ticker. Reuse answers
already given. If the user wants to stop, return their draft as it stands. Show the editable
draft in the chat and ask whether they want to change it, keep it here, or save it. Do not
copy the publisher's example into their account. Ask for their reason only when missing. Reflect their words in a short editable statement; ask one
concrete follow-up about what would change their mind if the idea is thin; accept a skip and never invent an invalidation. A ticker, a question or
“help me get started” does not authorize inventing an investment belief, saving or monitoring.
A future-event idea can be valid even when past evidence cannot test it yet.

When the user asks to save in chat, call `get_write_permissions` before preparing anything.
Read-only access can read saved records and support the interview. A hosted OAuth challenge means the user can reconnect, choose write access and opt into
approving setup for their chosen watchlist. Resume the same draft after consent.
If they prefer the app, offer to transfer their exact company ticker or theme title and wording.
Only on their choice, call `prepare_draft_handoff` and show its private, expiring review link.
If the host lacks this tool, show the full copyable draft and explain that manual transfer is needed.
Check current applicable permissions, select the intended watchlist, show the complete proposal
including monitoring consequences, and obtain exact approval through the supported path. Theme
links are optional and always explicit. Read the execution receipt before claiming anything saved. There are three states: **draft**
(chat only), **prepared** (server proposal, not saved, may expire/conflict), **saved** (applied
receipt). Ask for approval once on the complete prepared proposal, not again on the chat draft.
After an app save, re-read `list_theses` and `get_thesis`; the saved wording is authoritative.
Discovery alone does not establish write access. Read the connection permission. Never put draft text in a URL.
If the account has no owned watchlists, offer an Investment theme or the app’s watchlist setup;
do not guess an ID. Preserve user wording and original quotes in their language. Exact server
approval literals stay unchanged; any translated interpretation must be labelled.

## Confirm, replay and monitor in the assistant

When the user wants the full setup, confirm their own wording and ask whether to turn on scheduled monitoring.
Use the setup skill to put the selected watchlist, exact text and requested monitoring choice into
one proposal. For a new company include add membership, save the narrative and the explicit monitoring selection.
For a new theme use create_theme with its requested monitoring flag; a theme requires no links.
Show the user the exact proposal. With the connection's setup grant, apply only their explicit
approval in this conversation. Display the applied receipt, subject and version. A missing or
expired permission requires the owner's consent. A draft or clipboard copy is never a save.

Read `get_first_review` with the returned subject and version. Show monitoring_selected separately
from historical evidence or delivery. A company's Historical Replay compares retained filings and
calls to this saved version over a 90-day window. A theme gets its historical news review.
Show dates, cited findings and coverage; retrospective findings do not establish prior monitoring.
If the user wants a new review and an approval token is available, show the returned detail and
allowance, ask for confirmation of that particular review, then use `confirm_first_review` with
the same token, subject, version and exact confirmation statement. Preparation of public sources
and paid assessment are separate when nothing has been retained. Re-read the same version later
for results; distinguish pending, unavailable, partial and abstention. Never automatically poll or
buy work. If no token is returned, explain the returned status and relevant permission. An
account whose host requested read-only access can reconnect with optional setup if supported.

## Continue from the actual saved state

Use **tickertrac-thesis-review** / **tickertrac-evidence-check** on the exact saved version and
read coverage and, when a run ID is returned, research status; never invent a run ID. For themes with no links, use theme-wide `get_changes`/`search_evidence`;
do not require linked-company document retrieval. Bound the initial evidence look to at most
three read calls before offering a deeper check, and disclose search terms/windows. Show any usable evidence with dates and coverage. If no relevant evidence
exists, say whether the review is pending, incomplete, unavailable or a retained abstention;
never promise a supporting result or label an empty window “nothing happened.” For a future-event
thesis, read an existing watch plan with `get_watch_plan`. If absent, a short “what I would watch”
sketch can reflect the user's words, clearly labelled **unsaved assistant interpretation**.
Confirming/editing a saved plan uses setup; requesting a generated plan is separate explicit paid
authority. Start a first review only after its separate confirmation. A watch-plan generation request or research job requires its own authority.

Before delivery, inspect the selected subject’s actual monitoring state. If off, explain that
saving alone has not started scheduled checks, and offer explicit monitoring through setup.
Do not silently add monitoring to the first save or force it before showing retained evidence.
A user who already asked to monitor can approve that in the same complete setup proposal.
Existing watchlist/account delivery preferences may apply; never assume they are all off.

After useful evidence or a clear watch sketch, ask whether they want updates. Use
**tickertrac-delivery** for email, phone or a supported host's scheduled reviews. Offer one next
step, not all settings. State the real watchlist/account/per-subject scope of each preference.
Skip is valid; do not re-offer in the same conversation. Connected, monitoring enabled and alerts enabled are
separate facts; no background schedule exists until its actual receipt confirms it. Never change
notifications or mark evidence reviewed merely because onboarding read it.

End with what was read, what (if anything) was saved, and the next useful action. Do not claim that
installing the plugin automatically opens a welcome conversation. These instructions guide the
assistant's existing conversation; they add no TickerTrac routing-model call or personal research cost.
