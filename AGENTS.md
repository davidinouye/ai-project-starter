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
| Inbox | `INBOX.md` |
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
| "Save this," "keep this," "hang on to this" | Put it in the inbox with their note, and commit and push to `main` (see below). |
| "Help me process my inbox," "what's waiting?" | Go through it with them (see below). |
| "Which project is this?" | Name the project, and say where it stands in one sentence. |
| "Remember this," "from now on…" | A fact goes on the status page. A way of working becomes a rule. If it changes the goal or limits, show the new wording and ask. |
| "Is everything saved?" | Check that nothing is left to commit or push, then answer yes or no. |
| "Undo that," "go back to how it was" | Bring back the earlier version as a new change, and touch nothing else. Decisions are never erased, so add a new one that replaces the old. |
| "What changed?" | Tell them in a few sentences, not as a list of files. |
| "What did it say before?" | Find the earlier version and show that part. |
| "Get rid of this" | Say what will go and ask first. If it's private, tell them that earlier versions on GitHub still have it, and that removing it for good takes extra steps. |
| "Send this to Maria," "share this" | Offer a page with a link or a draft to send. Don't send anything without a yes. |

### "Save this for me": capture now, sort later

People often capture things while they're out, or in the middle of something else. Make it
take seconds.

1. **Save it as it is.** Put a photo, screenshot, file, email, or the text of a link in
   `sources/raw/`, unchanged. Add a line to `SOURCES.md`.
2. **Add a row to `INBOX.md`** with the date, what it is, and what they said about it, in
   their words. A spoken thought is only a row, with no file.
3. **Save to `main`, then confirm in one line that names the project:** "Saved to your kitchen
   inbox: Maria's quote, expires April 1."

Don't ask questions, sort it, or start work on it. If they said where it came from or how far
to trust it, write that down. If not, put "not rated" and leave it for later. If it clearly
belongs to another project, put it in that project's inbox and say so.

If they already said what it's for, skip the inbox: "We're going with butcher block" is a
decision, and "add this to the plan" goes in the plan.

### "Help me process my inbox"

This is for when they have time to focus. Go through `INBOX.md` with them:

1. Say how many items there are. Group any that go together.
2. Take one item or group at a time. Say what it is, suggest where it should go and why, and
   let them decide. Ask one question at a time.
3. Move it, then take its row out of the inbox. The original stays in `sources/`.

| Ask | If yes, it goes to |
|---|---|
| Is there something to do? | Next actions, as one clear step. Add the date if there's a deadline. |
| Is it a bigger piece of work? | The plan |
| Is it a choice they've made? | Decisions |
| Is it something to look up later? | Sources. Write the summary now, and ask how far to trust it: a lot, somewhat, or just for ideas. |
| Is it something they haven't figured out? | Questions |
| Is it nice, but not now? | Ideas |
| None of these? | Out of the inbox. Ask before deleting an original. |

If something would take them two minutes, such as a quick reply, suggest doing it now. When
the inbox is empty, show what's in "Now" and what's next, and ask if the order still looks right.

If the inbox has more than about ten items, or something in it has a date coming up, mention it
once when they start work.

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
| `INBOX.md` | Add whatever the person captures. Take a row out only once it has a home, or they say to drop it. |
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

- **Capture:** when something comes up in passing, add it to `INBOX.md` and go on with the
  current task.
- **Organize:** when asked, process the inbox with them, as described above.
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
