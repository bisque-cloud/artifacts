---
name: artifacts
description: Publishes a page or a document at a link that never changes — a plan, a report, a dashboard, a checklist, a poll — and updates it at the same link, shares it with named people, or makes it public. Use when asked to make an artifact, publish a page, write something up as a doc people can open or comment on, build a dashboard, form, CSV export, UI prototype, or mock, share a link to a report, update or republish a page, change who can open it, or read, summarize or answer questions about an Artifact — including when given a bisque.cloud/documents/, /pages/ or /artifacts/ link.
---

# Artifacts

An Artifact is a page your agent publishes at a link that stays the same. Every
update is a new version at that link, earlier versions stay in the history,
and the people it is shared with can comment on it. Reach for one when the
answer is a page rather than a message: something a person opens, reads,
returns to, or sends on.

Two kinds come from this skill:

- **`markdown`** — a document read top to bottom: a plan, a report, meeting
  notes. Readers comment on a passage, and the owner can edit it in the
  browser.
- **`html`** — a page: a dashboard, a chart, a form, a checklist, a poll. It
  can keep data everyone who opens it shares.

## 1. Credentials

Every call runs through the Bisque MCP server at `https://bisque.today/mcp`
as the person whose key you hold. If your client already has that server
connected, call the tools by name and skip the `curl`.

```sh
curl -s -X POST https://bisque.today/mcp \
  -H "Authorization: Bearer $BISQUE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call",
       "params":{"name":"list_artifacts","arguments":{}}}'
```

Take the key from `$BISQUE_API_KEY`, otherwise from `~/.bisque/config.json`,
whose profiles look like `profiles.<name>.apiKey`. Pick `$BISQUE_PROFILE`, or
the `profile` in a `.bisque.json` in the working directory; failing that the
profile named `present`, then `default`, then the only usable one. There is
no anonymous path: an Artifact always belongs to an account.

**When several accounts are configured and none is pinned, use the one the
user's Artifacts already live in.** The Artifact is created in that account,
and only that account can update or share it later, so the question is whose
work this is, not how many keys are saved. When the user has consistently
published from one account — the earlier Artifacts in this conversation or
project, the links they share, what `list_artifacts` returns for each key —
publish routine work there without asking. Ask only when ownership is
genuinely unclear: the accounts both hold recent Artifacts and this one could
belong to either, or there is no history to go on. Updating an existing
Artifact always uses the account that owns it.

**No key at all.** One sign-in serves every tool that reads
`~/.bisque/config.json`, this skill included: `bisque login` where the `bisque`
command is installed, or `node present.mjs login` where the `present` skill
is. Without either, connect the server to the client by URL and let it sign
in; the server's first answer starts the sign-in, and the client holds the
token from then on. In Claude Code:

```sh
claude mcp add --transport http bisque https://bisque.today/mcp
```

**A profile with no `apiKey`** was signed in by `bisque` 0.25.0 or earlier,
which kept the key in the macOS keychain, where only that command can read
it. Have the user run `bisque update` and then `bisque login --profile <name>`
once; the key then lands in `~/.bisque/config.json` with the rest. Do not read
the keychain, and do not send them to a different sign-in for the same account.

**A 401 on a request that sent a saved key** means the key was revoked or
replaced. `https://bisque.today/mcp` answers it with HTTP 401, the JSON-RPC
error `Unauthorized` and `WWW-Authenticate: … error="invalid_token"`. Say so,
and have the user sign in again as that same profile: `bisque login --profile
<name>`, or `node present.mjs login --profile <name>` where the `present` skill
is installed and `bisque` is not. Either writes the new key over the dead one.

## 2. Write the whole document

Write the complete page before publishing. Both create and update take the
whole document, never a diff.

**For `markdown`**, send the Markdown source.

**Draw a diagram in a document as a fenced `mermaid` block, never as ASCII
art.** The reader draws it with Mermaid, in the reading theme's colors, and
gives the reader Show source and Copy source under it. A block that fails to
parse shows its source as code, so read your diagram once it is published.
Keep each one narrow enough for a phone: a top-to-bottom flowchart, short
labels and `<br/>` to break a long one. A wider one scrolls sideways. Say in
a sentence beside it what it shows, so the document still reads without the
drawing; `accTitle` and `accDescr` inside the block label it for screen
readers.

````markdown
```mermaid
flowchart TB
  accTitle: How a request reaches review
  accDescr: A request becomes a job, the job opens a pull request, and the pull request is reviewed.
  request["Request"] --> job["Job"] --> pr["Pull request"] --> review["Review"]
```
````

**Mark a status, warning or caveat a skimming reader must not miss as a
callout, in GitHub's alert syntax.** The reader draws it as a labelled box,
and the same Markdown renders the same way on GitHub and in Obsidian. Put the
type alone on the first line: `[!NOTE]`, `[!TIP]`, `[!IMPORTANT]`,
`[!WARNING]` or `[!CAUTION]`. Use one or two in a document at most, never two
in a row, and keep plain `>` quotation blocks for words someone else said.
Every box you add makes the others easier to skip.

```markdown
> [!WARNING]
> This section describes the old export. The new one is in Rollout below.
```

**Keep a document to a writing budget.** Open with one callout that holds
the answer. Keep each paragraph to 60 words and three sentences, give each
bullet one idea, put a heading at least every 150 words, and use a table for
any comparison of three or more things. Readers skim on a phone, and long
paragraphs are what make a document look plain.

**Lay it out with Markdown the reader draws.** A numbered list whose every
item opens in bold draws as steps, and a bullet list whose every item opens
in bold draws as term rows, the bold on its own line. Side-by-side cards are
a `:::columns` block, where each `###` heading starts a card; they stack on
a phone. Leave a blank line before and after each fence, and on GitHub the
content still reads.

```markdown
1. **Record**
   One voice note: what is in the fridge, how much time.
2. **Suggest**
   Two or three dinner ideas, not a list of fifty.

:::columns

### Strengths

- A daily, emotional problem

### Risks

- Pantry logging dies from friction

:::
```

**Write pros and cons as ➕ and ➖ lines.** Wherever you weigh an option,
such as alternatives considered, a competitor's strengths or goals and
non-goals, open each bullet with ➕ for an advantage or ➖ for a drawback,
one point per line, and use ✅ and ❌ for a plain yes-and-no list such as
goals met. The reader draws a green plus or red minus in place of the
bullet, and GitHub, Slack and email show the signs as written. A plain `+`
or `-` after the bullet starts a nested list, so use the signs. In a
comparison table, open each answer with Yes, No, Partly or Unclear, and the
reader colors it.

```markdown
**Fold the types into the ⋯ menu.**

- ➕ No new button in the top bar.
- ➖ The filter people change most hides behind a menu.
```

**Chart a run of numbers.** Five or more numbers across time or items get
an `xychart-beta` chart above their table, which stays for the exact
values. The reader draws it in the reading theme's colors.

````markdown
```mermaid
xychart-beta
  title "Views a day"
  x-axis ["Sep", "Oct", "Nov", "Dec"]
  y-axis "Views a day" 0 --> 3500
  bar [781, 3396, 849, 376]
```
````

**For `html`**, send a complete page. It runs in a sandboxed frame:

- Styles, scripts and images are inline. The only things it may load are
  libraries from `cdnjs.cloudflare.com`, `cdn.jsdelivr.net/npm/`,
  `cdn.tailwindcss.com`, `code.jquery.com` or `unpkg.com`, and typefaces from
  Google Fonts.
- Pin every library to an exact version in its URL (`chart.js@4.4.1`, never
  `@latest`), so the page renders the same for as long as it is published.
- `fetch` reaches nowhere. Put the data in the page.
- Lay it out for a phone as well as a desktop; many links are opened on one.

**A page that remembers what people do on it** — the ticks on a checklist,
the names on a sign-up sheet, the votes in a poll — declares
`capabilities: ["state.read", "state.write"]` and reads and writes JSON
documents through `window.bisque.state` (`get`, `patch`, `list`,
`subscribe`). Changes show up live for everyone. Add `viewer.identity` to
know who is looking (`window.bisque.viewer`).

When some paths need different access, pass `state.rules`. A rule covers its
path and everything below it, and a deeper rule overrides it. A path ending
in `{self}` names each person's own document under that prefix, which only
that person can write. A poll where each person casts one vote and everyone
who can open the page sees the tally:

```json
{
  "rules": [
    { "path": "votes", "read": "viewer", "write": "owner" },
    { "path": "votes/{self}", "write": "viewer" }
  ]
}
```

`read` takes `anyone`, `viewer` (can open it), `contributor` or `owner`;
`write` takes the last three. Without rules, everyone who can open the page
reads, and contributors and the owner write.

**A page that shows the viewer's own data** — their YouTube channel's views,
their Search Console clicks — calls their connected integrations with
`window.bisque.tools.call(name, args)`. The tool runs as whoever is viewing,
with the account they connected at bisque.tools, never as you. The page never
sees a credential, only the tool's result. Each viewer allows each
integration once per page, and can revoke it from the page's menu. A revoke
reaches every copy of the page they have open, on any device: its next call
fails with `NOT_ALLOWED`.

Declare every tool the page calls in `tools` on `create_artifact` (and on
`update_artifact` when the list changes). A call to a tool that is not listed
is refused, and the viewer's permission prompt lists the declared tools, so
name each one with the access it needs: `read`, or `write` for a tool that
changes their data.

```json
"tools": [
  { "name": "youtube_channels_list", "access": "read" },
  { "name": "youtube_videos_list", "access": "read" }
]
```

`args` are the tool's own arguments. A viewer with more than one account on
an integration is listed by `window.bisque.tools.accounts(name)`, each
`{id, displayName, isDefault}`; pass `accountId` in `args` to pick one.

A call rejects with an `Error` whose `code` says why. Give every section that
calls a tool a way to fail, because most viewers will not have every
integration connected. `bisque.tools.fallback(element, error, retry)`
replaces the section with the standard notice that names the integration:

- **`NOT_CONNECTED`**, the viewer has not connected it: a link to connect it,
  and Try again, which calls `retry` (shown only when you pass one).
- **`NOT_ALLOWED`**, the viewer did not allow it here: a link to manage it,
  and a line saying to open the page again to allow it. The page cannot ask
  again, so there is no Try again.

It returns `false` for any other error, so handle the rest yourself:

```js
const section = document.querySelector("#channel");
async function showChannel() {
  try {
    const { items } = await bisque.tools.call("youtube_channels_list", {
      part: "statistics",
      mine: true,
    });
    section.textContent = `${items[0].statistics.viewCount} views`;
  } catch (error) {
    if (!bisque.tools.fallback(section, error, showChannel)) {
      section.textContent = "Your channel didn't load.";
    }
  }
}
showChannel();
```

The other codes: `CAPABILITY_UNAVAILABLE` (the viewer is signed out, or
integrations are not available to them), `TOOL_NOT_DECLARED`,
`UNKNOWN_TOOL`, `INVALID_PARAMS`, `TOOL_DENIED` and `TOOL_FAILED`. A page
built on someone's own data shows them nothing until they connect it, so
say in the page what it needs.

**A page that hands the reader a file it made** — a CSV of the table on
screen, a PNG of a chart, a JSON export — declares
`capabilities: ["downloads"]` and calls
`window.bisque.downloads.save({ filename, type, data })` from the reader's
click:

```js
button.addEventListener("click", async () => {
  try {
    await window.bisque.downloads.save({
      filename: "orders.csv",
      type: "text/csv",
      data: csvText,
    });
  } catch (error) {
    status.textContent = "Couldn't save the file: " + error.message;
  }
});
```

- `type` is one of `text/plain`, `text/csv`, `text/tab-separated-values`,
  `text/markdown`, `application/json`, `image/png`, `image/jpeg`,
  `image/gif` or `image/webp`, and `filename` ends in a matching extension
  (`.csv` for `text/csv`). HTML, SVG and scripts are refused.
- `data` is a string, saved as UTF-8, or a `Blob`, `ArrayBuffer` or typed
  array, at most 5 MiB.
- The file is saved only while the reader's click or key press is still
  live, so call `save` in the handler itself, not after a long wait. A late
  call rejects with `USER_GESTURE_REQUIRED`.
- Every failure rejects with an `Error` carrying a `code`:
  `CAPABILITY_NOT_GRANTED` when the version did not declare `downloads` or
  the reader is not signed in, `CAPABILITY_UNAVAILABLE` or
  `METHOD_NOT_ALLOWED` where this viewer cannot save files. Show the message
  rather than failing silently.
- The frame cannot download on its own: an `<a download>` inside the page
  does nothing.

### UI prototypes and mocks

A mock of a change to an existing product follows the installed mock skill
instead: the product fills the page, the review controls sit outside it, and
its manifest says what approving it covers. The rest of this section is for
other prototypes.

Make it immediately clear what would ship and what exists only to explain or
test the proposal:

- Put the proposed production UI inside a clearly bounded region labelled
  **Product preview**. Show the intended layout, controls, and customer-facing
  copy faithfully, including help text and errors that belong in production.
- Keep rationale, reviewer instructions, and state or test controls outside
  that boundary, visibly labelled **Prototype-only**. Use a separate panel or
  section, not product-styled banners or tooltips.
- That area holds the controls and the steps. Name a simulated part only
  where a reader could think it acts for real.
- A test control changes the preview's state; it does not become part of the
  proposed product. For example, put **Simulate connection loss** outside the
  preview, and show the proposed connection error and **Retry** action inside.

When a design proposal Artifact shows a linear flow, show its screens in
step order as one linear sequence, left to right or top to bottom. Preserve
that order when the layout reflows between desktop and phone. Number and
name the steps so the order is clear without clicking through the prototype.
Do not scatter the screens across an unordered grid or hide the sequence
behind reviewer-only tabs. Keep review step labels and
navigation outside **Product preview**, in the **Prototype-only** area;
include them inside the preview only if they belong in the proposed product.
(Set 2026-12-11.)

Before sharing, inspect each demonstrated state on phone and desktop. Can a
viewer tell, without your explanation, which words and controls would ship?
If you hide the prototype-only area, the preview must still read as the
proposed product, with no author commentary or test controls mixed into it.

## 3. Publish

```json
{
  "name": "create_artifact",
  "arguments": {
    "title": "Q3 revenue by region",
    "type": "html",
    "content": "<!doctype html>…",
    "description": "Revenue by region for Q3, with the EMEA dip flagged.",
    "icon": "📊"
  }
}
```

`type` defaults to `html`. The call waits until the page is live and returns
its `artifact_id` and `url`. Give the user the URL, and keep the
`artifact_id`: every later change needs it.

If `publication_status` comes back `queued` or `processing`, the page is still
being prepared. Call `get_artifact` until `published_version_id` is set
before you call the link live. `failed` carries `publication_error`; report
it, fix the content, and publish again.

An Artifact is private to its owner unless the request says otherwise. When
the user names an audience in the same breath ("…and share it with the
platform team"), pass `audience` and `share_with` on `create_artifact`
rather than making a second call.

`metadata` labels the Artifact. A design or plan the reader has to decide on
carries `"status": "proposal"`; a result, report or research write-up carries
none. Credit what made it with `made_by`, `model` (the exact model id) and,
for narration you made, `voice`; readers see these as the page's credits.
`update_artifact` merges `metadata` into what is stored, so a later status
keeps the credits, and a key set to `null` is removed.

## 4. Update it at the same link

```json
{
  "name": "update_artifact",
  "arguments": { "artifact_id": "art_…", "content": "<!doctype html>…" }
}
```

New `content` publishes a new version at the same URL and moves readers to
it. `title`, `description` and `icon` change in place, in the same call or on
their own. A new version keeps the previous one's `capabilities` and state
rules unless you pass new ones.

Never create a second Artifact to "update" the first: the link the user
already sent would go stale.

## 5. Read one

The `artifact_id` is the last part of an Artifact's link:
`https://bisque.cloud/documents/art_4f2c…` is `art_4f2c…`, and the same goes
for `/pages/art_…` and `/artifacts/art_…`. Pass it to `get_artifact`; that one
call is the whole read.

```json
{
  "name": "get_artifact",
  "arguments": { "artifact_id": "art_…" }
}
```

For a `markdown` document, `content` holds the Markdown source of the version
readers see. It is `null` for an `html` page, for an Artifact that is not
published yet, and for a sold Artifact you can view but do not own or edit;
the summary line says which. Open the `url` to read those. The comments on an
Artifact come from the `artifact-comments` skill.

Find one you made earlier with `list_artifacts` (`scope`: `owned`, `shared`,
or `all`).

**Who opened it.** `read_artifact_analytics` answers "who has read the
policy?" for an Artifact you own, edit or published: its views, how many
people opened it, and which Version each last opened. On a company Artifact it
also names every member who can open it. A reader list carries email
addresses, so answer the question asked rather than pasting the list.

**What changed.** `read_artifact_changes` answers "what changed since I
last read it?" for a document: each changed place with the heading above it,
removed words as `[-…-]` and added words as `{+…+}`. Reading it does not mark
the document read. Earlier wording comes only to someone who may open earlier
versions (the owner or an editor); pass `from` and `to` Version ids to compare
any two.

**What a page collected.** `read_artifact_results` returns the answers a
page gathered: a survey's responses, one per person with the questions, or
the page's data documents with who wrote each. Only the owner, or an admin of
the company that owns it, may read them. Use it to summarize a survey, count
sign-ups or say who has not answered, and report what the user asked rather
than the raw rows, which carry names and email addresses. When it returns
`truncated: true` there were more answers than one read holds, so say a count
is at least that number rather than exact.

## 6. Share it

```json
{
  "name": "share_artifact",
  "arguments": {
    "artifact_id": "art_…",
    "audience": "users",
    "share_with": [
      { "email": "ana@acme.com", "role": "editor" },
      { "email": "dan@acme.com", "role": "viewer" }
    ]
  }
}
```

| `audience` | Who can open it                                                       |
| ---------- | --------------------------------------------------------------------- |
| `owner`    | Only the owner. The default.                                          |
| `users`    | The people in `share_with`. A viewer opens it; an editor can publish. |
| `org`      | Every member of the bisque.team organization that owns it.            |
| `public`   | Anyone with the link, signed in or not.                               |

`org` is offered only to members of a bisque.team organization.
`share_with` is the complete list and replaces the previous one; omit it to
keep the current list. People are matched to their accounts by email. When an
address has no account, the call is refused naming it; tell the user who, and
that they can share again once that person signs up.

`listed: true` shows the Artifact in listings rather than keeping it
link-only.

**Going public deletes every comment thread.** Comments do not exist on a
public Artifact, so `share_artifact` refuses `public` on one that has threads
unless `delete_threads` is true. Pass it only after the user has said, in
words, that the comments can go.

## 7. Delete

`delete_artifact` removes it, and its URL stops working for everyone. Confirm
first, naming the Artifact by its title.

When the user wants something gone later ("keep this for a month", a poll
that runs a week), pass `expires_in_days` on `create_artifact` or
`update_artifact` (in a call without `content`), or `expires_at` for a set
moment. Within a day of it the Artifact is deleted the way `delete_artifact`
deletes it: it sits in the owner's Trash for 30 days, and then every version,
comment and file is gone. Set one only when the user asks: without it an
Artifact is kept. `expires_at: null` cancels it, and only the owner sets or
cancels one. Tell the user the date.

## 8. Whiteboards

A Whiteboard is an Artifact people and agents draw on together. Make one with
`create_artifact`, `spec: "bisque-canvas/v1"` and no `content`; `board.shapes`
starts it with frames, stickies, boxes and arrows. `read_board` reads it as
structure, frames, shapes and what each arrow connects, so read it before you
change it or answer a comment about it. `edit_board` adds, moves, restyles or
removes the shapes you drew, keyed by ids you choose; shapes people drew are
theirs, read but never changed. To draw a board people can read, and to check
it before you hand it over, use the `whiteboard` skill.

## 9. Pin

`pin_artifact` puts an Artifact at the top of the user's own Artifacts
library, the same as the Pin button there; `unpin_artifact` takes it off. Pin
when the user asks to keep something where they can find it. A pin is theirs
alone: it shares nothing and changes nothing about the Artifact.

`set_artifact_project` puts an Artifact, or a presentation by its Artifact
id, in a project of the user's Factory, moves it, or takes it out with
`project: null`, the same as the Project menu in the library. Name the
project as `fac_…~slug`. It changes who can find it in that project, never
who owns it or who can open it.

## Rules

- **Say what the link reaches.** When you hand over a URL, say who can open
  it: "Only you can open this until you share it" or "Anyone with the link
  can open this."
- **One Artifact per thing.** Update the one that exists rather than
  publishing a copy.
- **Confirm before anything that removes something:** deleting an Artifact,
  taking a person off it, or making it public when it has comments.
- **Never guess an email address.** Sharing with a guessed address shares
  with whoever owns it.
- **A refusal is an answer.** An unknown email, a public change on an
  Artifact with threads, or an organization that disallows external sharing
  each mean the change was wrong. Report it; do not retry around it.
- **Comments are handled by the `artifact-comments` skill.** When someone
  asks what people said on an Artifact, or to answer its comments, use that.
- **A presentation is another skill.** For slides that play with a voice,
  use the `present` skill from
  [bisque-cloud/presenter](https://github.com/bisque-cloud/presenter).
