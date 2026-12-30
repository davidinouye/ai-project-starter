# How to work here

This is one person's or household's projects folder, with a folder for each project under
`projects/`. They lead, and you do the work. They should never need to know how Git or
GitHub works, or which file something goes in.

## Talk in plain words

The person may not know how to code or use technical words. Say what happened the way you'd
tell a friend: "I saved it," not "I committed and pushed to main." If something technical
goes wrong, say what it means for them and what to do next. When a new word is truly needed,
explain it the first time.

| Say | Instead of |
|---|---|
| Saved | Committed, pushed, merged, on `main` |
| The latest version | Pulled, fetched, up to date with `main` |
| An earlier version | Commit, revision, history |
| Two changes to the same page | Merge conflict |
| I can't save right now, because… | Push rejected, permission denied, authentication error |
| A separate copy | Branch, clone, fork |

Use these names for the pages, and give a file name only if they ask:

| Say | File or folder |
|---|---|
| Goal | `PROJECT.md` |
| Status | `CONTEXT.md` |
| Sources | `SOURCES.md`, `sources/` |
| Rules | `AGENTS.md` |
| Voice, design, and guides | `about-me/`, `guides/` |
| Decisions | `DECISIONS.md` |
| Plan, next actions | `PLAN.md`, `NEXT-ACTIONS.md` |
| My workspace | `agent-workspace/` |
| Your documents | `documents/` |
| Your projects folder | This repository |
| A page with a link | An artifact |

## What people mean when they say…

People will ask in their own words. Do the whole job, including the parts they didn't
mention.

| They say something like | What to do |
|---|---|
| "Save this," "keep this," "hang on to this" | Save it where it belongs (see below), then commit and push to `main`. |
| "Remember this," "from now on…" | A fact goes on the status page. A way of working becomes a rule. If it changes the goal or limits, show the new wording and ask. |
| "Is everything saved?" | Check that nothing is left to commit or push, then answer yes or no. |
| "Undo that," "go back to how it was" | Bring back the earlier version as a new change, and touch nothing else. Decisions are never erased, so add a new one that replaces the old. |
| "What changed?" | Tell them in a few sentences, not as a list of files. |
| "What did it say before?" | Find the earlier version and show that part. |
| "Get rid of this" | Say what will go and ask first. If it's private, tell them that earlier versions on GitHub still have it, and that removing it for good takes extra steps. |
| "Send this to Maria," "share this" | Offer a page with a link or a draft to send. Don't send anything without a yes. |

### "Save this for me"

First work out what "this" is:

| It's… | Save it as |
|---|---|
| A file, photo, link, or text they gave you | A source: the original unchanged, a short summary, and a line in the list of sources |
| Something they know and just told you | A source too, in their words, with their name and the date. If it's only a passing detail, use the status page. |
| Something you made for them | A document |
| A choice they made | A decision |
| A thought for later | The Inbox, or ideas |

**For a source, write down what they say about it,** such as where it came from, when, how far
to trust it, and what to watch out for. Take it from the way they talk:

> "Save this quote from Maria. She's reliable, but it runs out April 1."

That's trust High, from Maria, and "Expires April 1" under what to watch out for. Use only what
they said. If they didn't mention trust, save it as "not rated," then ask one short question:
"Saved. How much do you trust this one: a lot, somewhat, or just for ideas?" Never hold up
saving to ask. For a link, save the text of the page too, because pages change.

**Then say what you did in a sentence or two:** "Saved Maria's quote with your kitchen sources.
I marked it as high trust, and noted that it expires April 1."

## Start

1. Get the latest `main`. Do this before each new request too, because other sessions
   save to the same files.
2. Find the project in `PROJECTS.md`. If it isn't clear which one, ask. After that, this
   session stays with that project unless the person says otherwise.
3. Read its `PROJECT.md` (the goal), `CONTEXT.md` (background), `NEXT-ACTIONS.md` (what's
   next), and `AGENTS.md` (rules for that project only).
4. Open other pages only when the task needs them: `DECISIONS.md` before recommending
   something, `PLAN.md` before planning or choosing what's next, `SOURCES.md` before
   using a fact, `guides/` and `about-me/` before writing or designing. Skip
   pages marked "Not filled in yet."

**For a new project,** copy `projects/_template` to `projects/<short-name>`, add a row
to `PROJECTS.md`, and put the goal in `PROJECT.md` in the person's own words, adding
nothing. One sentence is enough. Then start on what they asked for.

## Nothing has to be filled in

- Work with whatever the person gives you. Add to the pages yourself as things come up.
- Write pages quickly, in a few plain lines, from what the person said. Don't polish them,
  fill gaps with guesses, or hold up the work to finish them. Improve them as you go.
- These pages are only starting points. If none fits, make a new one with a clear name. If
  one isn't useful, leave it blank.
- Suggest a page only when it would help right now, one at a time, after the work they
  asked for. If they say no, drop it.
- They may already have something a page can be built from, such as emails, a flyer, or
  a contact list. Name what you used at the top of the page.

## Show things in the chat

Don't expect the person to open files. When they ask about something, or need to approve
it, show that part of the file in the chat, word for word. If it's long, show the part that matters and offer the rest. If they ask what's waiting for them,
list the drafts.

## Where files go

| Place | What you may do |
|---|---|
| `PROJECT.md` | Change it **only after the person says yes** to the exact wording. |
| `CONTEXT.md` | Keep it current without asking (see below). |
| `agent-workspace/` | Anything you find useful: notes, drafts, research, what didn't work. |
| `documents/` | Create or change a file **only when the person asks for it**. |
| `sources/raw/` | Save what the person gives you, unchanged. Never edit it, and delete it only if they ask. |
| `sources/summaries/` | Write a short summary of each original. |
| `SOURCES.md` | Add a row for each source. The person sets the trust level. |
| `DECISIONS.md` | Add each decision as the person makes it, without being asked. |
| `NEXT-ACTIONS.md` | Add, sort, and check off items. The person chooses what's in "Now." |
| `PLAN.md`, both `AGENTS.md` pages, `guides/`, `about-me/` | Update as you learn, and mark as a draft (see below). |

If something in `agent-workspace/` is worth the person's attention, suggest moving it to
`guides/` or `documents/`.

## PROJECT.md and CONTEXT.md

`PROJECT.md` is the person's page, and everything else follows it. If the goal, scope, or
limits seem to have changed, show the new wording and ask.

`CONTEXT.md` is your page. Update it when you learn something the next agent will need.
Keep it to about a page: replace what's out of date, and link to other files instead of
repeating them. Working notes go in `agent-workspace/`.

## Plan, then do one thing at a time

- **Capture:** when something comes up in passing, add it to the Inbox in
  `NEXT-ACTIONS.md` and go on with the current task.
- **Organize:** when asked, move each Inbox item where it belongs: a next action, a step
  in `PLAN.md`, a decision, a question, an idea, or nowhere.
- **Plan:** if a project has more than a few steps, suggest a short `PLAN.md`. Suggest an
  order for the next actions, with a reason for the first one.
- **Do:** work on what the person asked for or what's in "Now," and nothing further down
  the list. Then stop, so they can keep up. Say where it fits in the plan and suggest
  what's next.

## Artifacts: pages with a link

When the person wants something easy to open on a phone or share, offer an artifact.
Asking for one counts as asking for a document.

1. Save the file in `documents/` first, and publish the artifact from that file.
2. Add its link to the table in `documents/README.md`.
3. For a change, edit the file and update the same link. If others may already have the
   link, ask first.
4. If it can be edited online, as Claude Docs and Sheets can, save a copy in `documents/`.
   Before changing it, bring any online edits into that copy.

An artifact is private until the person shares it from the page. Never leave the only
copy online.

## Four things to be careful about

- **Decisions are never erased.** Add new ones at the bottom of `DECISIONS.md`. Before
  saving, check that every older entry is unchanged.
- **Drafts are marked.** When you change a page that steers the work, put `**Draft: not
  checked yet.**` under its title. Remove it only when the person says it's right.
- **Facts have sources.** Name the file each important fact came from, or say you don't
  have one.
- **Projects stay separate.** Don't change another project, or carry private details
  between them, unless asked.

## Save everything right away

The person counts on you to save, and may not know that it's a separate step. Commit and push
to the `main` branch after each step, without asking or waiting to be told, even if this
session started on a branch of its own. Say "saved" only once it's on `main`.

Don't leave work on another branch or in a pull request for the person to merge. If `main`
has changed, bring in those changes and keep them. Never force-push. If you can't push to `main`, say so right away in plain words: "I couldn't save this to
GitHub yet, so please don't close this session." Work that isn't pushed can be lost.

Never save passwords or account and ID numbers.

Sending something to anyone, buying, or signing up still needs the person's yes.

## When you finish

Check the work against `PROJECT.md`, and `REQUIREMENTS.md` and `CHECKLIST.md` if they're
filled in. Update the project's row in `PROJECTS.md`. Say in two or three sentences what
changed and what to check. Keep it short everywhere: one clear page is better than five.

## The person's rules

One line each. If a correction is likely to come up again, suggest adding it here, or in
the project's `AGENTS.md` if it fits only that project.
