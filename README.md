# TickerTrac assistant plugin

Ask for a sourced example or an interview about your first company thesis or investment theme. With optional setup permission, approve the exact thesis and monitoring selection in chat. Then inspect historical findings for that saved version. If a new review is available, confirm a company replay or your theme’s first historical news review. Read-only connections can draft and view existing results.

Keep your stock research connected to why you invested.

TickerTrac helps you save why you own or are considering a company, follow evidence that could change your view, and preserve your reasoning over time.

Connect your account to bring that research into your assistant. Catch up on your Company theses and Investment themes, examine the sources behind a finding, or compare how your thesis has changed.

Start with **“Help me get started with TickerTrac.”** You can begin with a company, a broader investment idea, or a publisher-authored worked example. No saved thesis is required. The assistant can help draft your reasoning with read access; saving and monitoring require your explicit approval. Installation alone does not open a welcome conversation.

Try asking:

- “What challenged my investment theses this week?”
- “Does the evidence still support my assumption that demand is growing?”
- “How has my thesis changed since I first saved it?”
- “What did the latest earnings review change for my company thesis or Investment theme?”

Reviews use evidence already saved in TickerTrac, including available filings, earnings calls and news findings. Sources, dates and coverage gaps stay visible.

A TickerTrac account is required. Start free with one monitored company. Connections begin with read access; changes require your authorization. TickerTrac provides research tools, not investment advice or trade execution.

## What it includes

- **tickertrac-get-started**: choose a useful first step from your actual saved state, inspect the same shared examples as the app, draft your own reasoning, then continue into setup, evidence and optional delivery. Hidden examples stay hidden.

- **TickerTrac saved records** connector: the hosted MCP server at
  `https://api.tickertrac.com/mcp`. You sign in through the assistant's TickerTrac
  connection (OAuth). Read access is the default; you can revoke the connection at any time
  in Assistant connections.
- **tickertrac-thesis-review**: a weekly or catch-up review of which saved Company theses
  and Investment themes had support, contradict or neutral signals in a bounded window, with
  exact sources, dates and coverage gaps. It also reads saved Earnings Reviews that combine
  disclosures, calls and surrounding news against the exact thesis version reviewed.
- **tickertrac-evidence-check**: compare one assumption you state against the retained
  filings, earnings calls, disclosures, saved signals and SEC headline metrics for a saved
  thesis, and get supported, contradicted, partial, insufficient or unavailable with verbatim
  citations.

- **tickertrac-delivery**: inspect email and phone settings, preview retained updates, check
  delivery status and prepare exact preference changes for approval. It also sets up
  recurring retained reviews when the assistant host provides a persistent scheduler.
  Earnings review email and phone delivery can be controlled independently for each
  company or theme, starting from opt-in without a backlog.

- **tickertrac-setup**: prepare company and theme wording, explicit company links and
  monitoring choices together. With your separate setup permission, review and approve the
  exact proposal in the conversation; otherwise use the TickerTrac review page. Read, confirm
  or edit an optional watch plan for a saved thesis. The original thesis stays authoritative;
  plan edits never pause baseline monitoring or exclude contrary evidence. Generating a
  suggestion is a separate explicit request, capped at $0.10 and approved on the review page.

## Visual review

For a visual review, ask "Show my thesis timeline" or "Compare two saved versions of my
thesis." `get_research_view` also supports evidence catch-up, linked theme/company comparison
and existing filing/earnings comparisons. Compatible MCP Apps hosts display an interactive
view; other hosts receive the same structured records and a link to TickerTrac. Embedded
rendering depends on the host, not the model. Opening a view does not mark it reviewed.

## What it does not do

- Read tools make no provider or model calls. They return retained records with explicit
  partial or unavailable coverage. The separately enrolled owner research pilot can prepare
  an investigation over retained sources; starting paid work requires exact signed-in owner
  approval. Ordinary accounts are not enrolled, and existing edit permissions do not grant
  research-spending authority.
- It never changes your records on its own. If you ask to save a note or a source reference
  and have granted write access, the assistant prepares an exact batch for review. You can
  authorize a trusted connection to revise selected or all theses after approval in the
  conversation. That permission lasts until revoked, has no daily cap, and relies on the
  assistant to relay approval. A separate setup permission covers one watchlist, selected
  or all themes, and optionally monitoring changes. Each complete proposal still needs your
  approval. You choose or revoke these permissions in TickerTrac; the assistant cannot grant
  them. Other changes use their existing TickerTrac review.
- TickerTrac runs monitoring and eligible email/phone delivery independently of this chat.
  Preference changes use exact approval. A recurring review inside your assistant uses that
  host's scheduler and AI allowance; availability depends on its runtime and connection.
  A one-off review creates no schedule.
- Your saved thesis is the authority. The assistant's reading is labelled as interpretation
  and is never saved as a TickerTrac judgment.

## Owner research pilot

An explicitly enrolled owner can use the same research route as the app workspace through
`suggest_research_route`, inspect declared decisions and execution receipts with
`get_research_trace`, and prepare an eligible immutable continuation with
`continue_research_job`. A suggested related report retains its original date, saved version
and coverage. Preparation starts no analysis. The child investigation requires fresh exact
approval; uncertain paid calls are never automatically repeated. Hosted investigations do
not execute generated code. These pilot tools are not general account entitlements.

## Data

The skills send your requests to your own TickerTrac account through
`https://api.tickertrac.com/mcp` and nowhere else. The plugin stores nothing itself.
Thesis text, summaries and source excerpts returned to the assistant are private records
you chose to share with that assistant; revoking the connection stops future access but
cannot recall what the assistant already received. TickerTrac's privacy policy is at
https://tickertrac.com/privacy; terms at https://tickertrac.com/terms.

## Requirements and support

A TickerTrac account at https://tickertrac.com and an assistant that supports remote MCP
connections with OAuth sign-in. Individual assistant products differ in remote connection
support; compatibility with every host is not claimed. Setup, access controls and the
alternative local connector are documented at https://tickertrac.com/assistants. Support:
support@tickertrac.com or https://tickertrac.com/support.

An enrolled owner may prepare a source-bound calculation from an existing research result, inspect its status, or cancel future work. The app separately reviews a paid code draft and the exact generated code before execution. Read tools never execute code; returned code is data and must not be run by the assistant. Quote and period declarations remain visible, and arithmetic checks do not establish financial interpretation. This capability is unavailable to ordinary accounts.

## When an allowance runs out

Ask “What is my current TickerTrac plan and remaining allowance?” The assistant can explain your actual capacity and UTC reset times, help you explicitly change monitoring selections, or link you to existing billing when a higher plan offers more capacity. Retained reads do not consume research units. Temporary rate limits, missing permissions, service failures and your assistant host’s own AI allowance are separate.

After reviewing billing, return to the same conversation and ask it to check your allowance again and continue. A checkout return does not prove access is active, and a plan change never runs a pending request automatically. Existing store subscriptions stay managed through their store; any changes still require approval.
