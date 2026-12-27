# Everyday use on one computer

Use the FornixDB tools when they're connected. Otherwise the commands do the same.

| To | Tool | Command |
|---|---|---|
| Start a session | `startup_context` | `fornixdb brief` |
| Find by subject | `recall_memory` | `fornixdb recall "invoice template"` |
| Find by date | `recall_timeline` | `fornixdb timeline "last thursday"` |
| Read one in full | `show_memory` | `fornixdb show 42` |
| Save or update | `remember` | `fornixdb store --name invoice-template --topic billing --gist "..."` |
| Set a reminder | `remind_me` | `fornixdb remind "call the bank" --when "friday at 3pm"` |
| Retire one | `forget_memory` | |
| See what is open or done | `list_tasks` | `fornixdb task list` |
| Mark a step done | `update_task` | `fornixdb task done website 2` |

## Find

- **Look before you answer** anything that depends on earlier work: a decision, a preference,
  where something was left.
- From FornixDB 1.32.0 the timeline also takes a stretch of time: "between dec 28 and jan 3",
  "june to july", "last weekend". A date like 1/2/2026 is refused, because it could be two days.
- **Questions about when go to the timeline.** "What did we do last week?" needs
  `recall_timeline` with the person's own words. `recall_memory` can't answer it.
- **You know which project it is about:** name it, `fornixdb recall "invoice template" --project website`.
  Similar notes of other projects then stay out of the way. If nothing comes back, search again
  without it: the name may be spelled another way (`fornixdb projects` lists them).
- **Notes that are rewritten often:** `fornixdb timeline "last two weeks" --current` lists
  each one once, at its newest, instead of every earlier version (FornixDB 1.25.0 or newer).
- Results are one-line summaries. Read one in full only when you need the detail.
- **"not sent: the answer is ... characters"** means the answer was too large to hand to you
  whole (over 50,000 characters, from FornixDB 1.25.0). It isn't an error. Narrow the request
  the way the message says. Only if you really need all of it, run it again with
  `--large "why"` (with the tools, `show_memory`'s `large`), giving your actual reason. The
  person can see every such reason with `fornixdb errors --large-answers`.
- Keep one distinctive word from the subject in the search, such as a name or a project.
- **Nothing found is not the answer.** Say nothing was stored, then carry on with your other
  tools or what you know.

## Save

- Save what a later session would need: decisions and the reason, preferences, facts that took
  work to find, and where the work stopped.
- One idea per memory. Put the point in the first line, and the rest in the detail.
- Give it a short title, a topic or two, and the project's name.
- Don't save what the files already say, or anything secret.
- For a project in progress, keep one memory titled `<project>-resume-here` and update it.

How much to save without being asked is the person's choice, and `startup_context` states it:

```bash
fornixdb config capture_mode auto
```

`auto` saves what's useful, `suggest` offers first, and `explicit` saves only when asked.

## Correct

**Save again under the same title.** The new version replaces the old one, and the old one is
kept as history. Never save a second memory that contradicts the first.

```bash
fornixdb lineage invoice-template
```

This shows how a memory changed over time. If a search keeps returning the wrong memory, use
`mark_irrelevant` with the search words. It only affects searches like that one.

**Only a part changed?** When a new memory corrects one point of an older one and the rest still
holds, keep both and link them, new one first:

```bash
fornixdb link 855 812 --relation refines
```

From 1.32.0 FornixDB tells you when a new memory says "corrects #812" while #812 still counts as
current, and shows both commands: the one that replaces it and this one.

## Set a reminder

Say the time plainly: "in 90 minutes", "tomorrow at 9am", "friday at 3pm", "jan 15", or an exact
time such as "2027-01-15 09:00". From FornixDB 1.31.0 "today at 5pm", "5pm tomorrow" and "monday
morning" work too.

- **A weekday never means today.** On a Friday, "friday at 3pm" is a week away. If the person
  means today, say "today at 3pm" (before 1.31.0, give the exact time).
- **Give am or pm.** "Tomorrow at 9" is refused. When a way of saying the time is refused, nothing
  is stored: work out the time and give it exactly. Older versions refuse more, such as "in 1.5
  hours".
- Tell the person the date and time that came back, so a wrong one is noticed now.

## Forget

`forget_memory` takes a memory out of searches, and it can be recovered: `fornixdb restore 812`
brings back one that was forgotten or replaced by mistake (FornixDB 1.28.0 or newer). A link made
by mistake is taken back with `fornixdb unlink 812 640` (1.29.0 or newer); both memories stay. If the person wants
something erased for good, tell them forgetting doesn't do that, and point them to "Disk budget"
in FornixDB's README.

## Shared tasks

A task is one list of steps that every session reads and updates, so one session doesn't call
something open after another finished it. It needs FornixDB 1.18.0 or newer.

```bash
fornixdb task add website "fix the menu" "check it on a phone" --title "Website fixes"
fornixdb task done website 1 --note "tested in the browser"
fornixdb task list
```

- **Check `list_tasks` before you say something is open or done.**
- **Mark a step as soon as it's finished,** and say in the note how you know.
- Make a task for work that several sessions share or that lasts longer than one. Small jobs don't
  need one.

## Look after it

- **Tidy up.** When `startup_context` says consolidation is due, offer it. FornixDB suggests
  what to merge or shorten; the person agrees before you change anything.
- **Back up.** `fornixdb backup --to ~/fornixdb-backups` makes a safe copy, even while the memory
  is in use. A backup holds everything remembered, so keep it somewhere private.
- **Put a backup back** (FornixDB 1.32.0 or newer). `fornixdb backup --put-back FILE` makes that
  backup the memory again. Anything saved after the backup is then missing from it, so tell the
  person its date and ask first. The files that were there are moved aside, not deleted; have
  the person close their AI apps before. Never copy a backup over the memory by hand.
- **Import notes.** `fornixdb import-markdown notes.md` turns a Markdown file into memories, one
  per section.
