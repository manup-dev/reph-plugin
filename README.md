# reph for Claude

![reph](assets/icon.png)

[reph](https://reph.dev) is a real-time collaborative markdown editor for
teams: live co-editing, comments, suggestions, version history and
workspaces. This plugin connects Claude to your reph documents and teaches it
reph's workflows, so it works in your docs the way a careful colleague would:
it reads and searches what you can open, answers questions with citations,
drafts new docs, and proposes changes as **suggestions a person accepts or
rejects**, then waits for that review, like a pull request for documents.

## What's inside

- **The reph connector** (remote MCP server at https://api.reph.dev/mcp):
  35 tools to list, search, read, create, suggest, comment, lint, add
  charts and diagrams, ask your docs, draft a book, write a "What shipped"
  newsletter issue and request review. You sign in to reph and choose
  the access level (read, suggest or edit) the first time you connect.
- **Nine skills** that tell Claude when and how to use those tools:
  - `draft-and-review`: write or change a doc, draft a book chapter by
    chapter, or turn what a GitHub repository shipped into a "What shipped"
    newsletter issue; request review, wait for the reviewer and act on their
    feedback.
  - `render-check`: lint a doc so every chart, mermaid block, canvas, link and
    image renders; draw charts from numbers (reading the format with
    `get_chart_grammar`) and add Excalidraw diagrams.
  - `answer-from-docs`: answer a question from your workspace with citations.
  - `rewrite-for-audience`: retarget a doc or passage for executives,
    engineers, customers, new hires, the board or a reader you describe, as a
    suggestion.
  - `published-article-insights`: how published articles perform and how
    ready a page is to be quoted by AI answer engines.
  - `draft-screens`: draw UI screens, wireframes or a user flow as a Screens
    block, reading the format with `get_screens_grammar`.
  - `edit-my-selection`: act on the text the person has open and selected (or
    their cursor) in reph right now, without them pasting it in.
  - `build-from-spec`: build a feature from a product spec in reph, one numbered
    requirement at a time, and record what shipped back in the doc.
  - `check-the-release`: compare real numbers per version with the target the
    spec set, and draft the results and options for a decision.

## Install

**claude.ai, Claude Desktop and Cowork:** add reph from the directory
(Customize, then Plugins), or upload this folder as a zip under Customize,
Plugins, Add, Upload plugin. Then open the plugin's Connectors tab, connect
reph and sign in.

**Claude Code:** run `/plugin marketplace add manup-dev/reph-plugin`, then
`/plugin install reph@reph`.

The first reph tool call opens a browser to sign in. `/mcp` shows the connection state.

You need a reph account (free at https://reph.dev).

## Use it

- "Draft an RFC for moving our queue to Postgres in reph and ask Priya to
  review it."
- "What do our runbooks say about rolling back a deploy?"
- "Rewrite the Q3 plan for the board."
- "Check the onboarding doc renders, and add a diagram of the signup flow."
- "Add a bar chart of signups by month to the Q3 plan, from the table in it."
- "Build R1 to R3 from the shift swap spec in reph."
- "Did shift swaps hit the target? Here are the weekly numbers for 4.1 and 4.2."
- "Write this week's What shipped issue for acme/app in reph."

## Data

The plugin itself contains only instructions and the connector address; it
runs no code on your machine. Claude sends the requests you trigger (for
example "read this document" or "suggest this edit", with the text involved)
to reph at api.reph.dev, signed with a personal access token that you can
revoke at any time under Profile, API tokens. reph receives those requests,
not your conversation. Claude can open only what your reph account can open,
can never accept its own suggestions, and with a suggest-level connection
every change waits for a person. `ask_docs` and `rewrite_for_audience` use
reph's AI on reph's servers, paid for by your account's AI allowance or your
workspace's AI key. Nothing is sent anywhere else.

Privacy: https://reph.dev/legal#privacy. Terms: https://reph.dev/legal#terms.
Security: https://reph.dev/trust. Support: https://reph.dev/legal#support.
