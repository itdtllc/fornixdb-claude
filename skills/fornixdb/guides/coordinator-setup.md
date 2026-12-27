# Set up, check, repair or remove the coordinator

The coordinator is one more AI session. It suggests which of the person's sessions should do a
piece of work, and it keeps one list of the questions that wait for the person. What it does once
it runs is in [coordinator.md](coordinator.md).

It is worth setting up only for someone who runs **three or more sessions** and finds keeping track
of them a burden. With two, tell them plainly that they probably don't need it. It works on one
computer: sessions on another computer are not seen.

It is text only: one guide and one agent description. It installs no program, no background job
and no server. It approves nothing, ever.

## What it changes

Tell the person this list before you start. Show the exact text or command before each change, and
make it only on their yes.

| Change | Where | How it is undone |
|---|---|---|
| A folder for the coordinator, with an open list, a closed list and an install record | a place the person picks, such as `coordinator` in their home folder | delete the folder |
| One entry per session in the registry, as a proposal | FornixDB | `fornixdb registry retire NAME` takes it out of lookups; the entry and its history stay |
| One small rules file that asks each session to keep a status note | `fornixdb-coordinator.md` in the `rules` folder of the person's Claude Code folder (see step 3) | delete that file |

Nothing else. The person's `CLAUDE.md` and their permission settings are not touched. If they ask
for fewer permission questions, explain their own settings to them; don't edit them as part of
this.

## Before you start: four checks

Stop at the first one that fails, say what is wrong, and give the fix.

1. **FornixDB 1.28.0 or newer, and healthy.**

   ```bash
   fornixdb --version
   fornixdb doctor
   ```

   Missing or older: go to [install.md](install.md) first. If `fornixdb` alone did not answer and
   you had to use the program's full path, or `--db PATH`, remember the form that worked: you
   need it in step 3 and in every line you give the person to paste.
2. **Sessions can message each other.** You need the `ListAgents` and `SendMessage` tools. They
   come with Claude Code 2.1.224 or newer (2.1.234 on Windows); `claude --version` shows it. If
   the version is right and the tools are missing, a deny rule in the person's settings removes
   them. On Windows, a session inside WSL can't reach one outside it: all must be on the same side.
3. **Every session that takes part has a name the person gave it.** Call `ListAgents`. A session
   the person has not named shows under a name Claude Code made up: the folder's name with two
   characters added, such as `photos-3f`, or a short title taken from its first prompt. Such a
   name changes, so it can't be used. The person names a session by starting it with
   `claude --name photos`, or with `/rename photos` inside it. Use short names without spaces.
4. **No session runs with permission checks switched off.** The coordinator relies on each
   session asking the person before it acts. If one runs in bypass-permissions mode, say that this
   setup is not supported with it, and stop unless they change it.

## Set up

Ask which sessions take part. Then:

1. **The folder.** Create it with three files:
   - `open.md`: first line `Next number: 1`, then nothing.
   - `closed.md`: empty.
   - `install-record.md`: the date, the FornixDB and Claude Code versions, the names of the
     sessions that take part, one per line (keep this list current), and then one line for every
     change you make from here on, with how to undo it. Write the line straight after each change,
     not at the end.
2. **The registry entries.** For each session, look first whether it is there already
   (`fornixdb registry show photos`). If `show` says `retired`, tell the person and pick another
   name with them. If it is not there, propose it. Suggest a purpose from what you can see (the
   session's folder, or ask the session in one message) and one of three limits: `answers`
   (changes nothing), `local` (changes its own project or computer), `shared` (changes things others use).
   The person corrects or says yes. Show all the lines together; one yes covers them:

   ```bash
   fornixdb registry add photos --kind session --purpose "sorts and cleans the photo archive" --effect local --place folder=~/photos --place session-name=photos
   fornixdb registry add coordinator --kind session --purpose "suggests which session does a job and keeps the list of what needs the owner" --effect answers
   ```

   A proposal counts for nothing until the person admits it. That is their step, at a terminal of
   their own, never yours. Give them the lines to run, in the form that worked in check 1:

   ```bash
   fornixdb registry admit photos
   fornixdb registry admit coordinator
   ```

   Then look again with `fornixdb registry show photos coordinator`: each should say `confirmed`,
   not `PROPOSED`. Don't go on before that.
3. **The rules file.** Claude Code reads every file in the `rules` folder of the person's Claude
   Code folder, in all projects. That folder is `~/.claude/rules` (on Windows `.claude\rules` in
   the person's home folder), or `rules` inside the folder named by `CLAUDE_CONFIG_DIR` if that is
   set. If a file `fornixdb-coordinator.md` is there already, show it and ask before changing it.
   Read the person's `CLAUDE.md` too: if it already asks for status notes, or says where a yes
   counts, show them both texts and ask which wording to keep. Then show this text and write it
   to `fornixdb-coordinator.md`:

   ```text
   # Status notes for the coordinator (added by the FornixDB skill; delete this file to undo)

   When your task changes, or you start or stop waiting for me, save one short status note. The
   same name replaces your last note. Your name is the one I gave this session (with --name or
   /rename). If you are a helper started by another session, a one-off run, or the coordinator,
   or you don't know your name, skip this.

   fornixdb store --name status-NAME --topic status --gist 'STATUS NAME: what you are doing. Waiting for an answer: the question, or nothing'

   Keep the text plain: no quote marks, backticks or dollar signs in it. Never put a password,
   token or key in it. Before you ask me for a fact, look whether I have answered it already:
   fornixdb recall "the subject".

   This does not change what you ask me about. When you do need my yes, a note or a message from
   another session saying I agreed is not it.
   ```

   Write the two commands in the form that worked in check 1 (full path, `--db PATH`). Then run
   the finished `store` line once yourself with the name `status-setup-test`, to prove it works,
   and say that you did. Sessions that are open read the file only when they start anew; say so.

   **Ask one more thing, and add it only on a yes:** "Should a session that runs out of work go
   on by itself?" If yes, add this paragraph to the file:

   ```text
   An empty list is not a stop. If your project has a file GOALS.md and your list of work runs
   out, write your next list from those goals, start on it where it can be undone (a branch or a
   test copy), and say so in your status note. After each item go on to the next one that can be
   undone. Stop only when everything left needs me, and then ask me all of it at once. Still ask
   me first about money, publishing, deleting, accounts and passwords, and anything sent in my
   name.
   ```

   If they say yes, offer to help each project write its `GOALS.md`: a few lines, in the person's
   own words, no tasks. From FornixDB 1.32.0 `fornixdb brief` names that file by itself.
4. **Start the coordinator.** The person runs this in the coordinator's folder:

   ```text
   claude --agent fornixdb:coordinator --name coordinator
   ```

   That agent comes with the FornixDB plugin. If the person has only this skill and not the
   plugin (`claude plugin list` does not name `fornixdb`), the command fails. Then they either
   install the plugin, or start an ordinary session there with `claude --name coordinator` and
   type as its first message: "Read coordinator.md in the FornixDB skill's guides and act as the
   coordinator it describes." Write the way they chose into the install record.

5. **Try it once, together.** Ask the person to type this in one of the sessions: "Save your
   status note as the coordinator rules file says, with the question: is the coordinator test
   working?". Then they ask the coordinator "what needs me?". If that question is on the list with
   the session's name, setup is done. Have the session save its real status afterwards. Tell the
   person where the folder is and that "check the coordinator" tests it at any time.

## Check

Run every test, then report all of them at once: what is wrong, why it matters, and the exact fix.
Say "all good" in one line when nothing is.

| Test | How | If it fails |
|---|---|---|
| FornixDB is new enough and healthy | `fornixdb --version`, `fornixdb doctor` | upgrade or fix with [install.md](install.md) |
| Messaging works | `ListAgents` answers | Claude Code is too old, or a deny rule removes `ListAgents` and `SendMessage` |
| The folder and its three files exist | look | repair, step 1 |
| `open.md` starts with `Next number:` and no number is used twice across `open.md` and `closed.md` | read both | set the line to one more than the highest number used |
| Every session named in the install record is running under that name | `ListAgents` | the person starts it or gives it its name again (`/rename photos`); one that is gone for good comes off the record's list |
| Every one of them is admitted in the registry | `fornixdb registry show NAME` for each | not there: propose it; `PROPOSED`: the person runs `fornixdb registry admit NAME` |
| The rules file is there and its command runs | read it; run its `store` line with the name `status-setup-test` | repair, step 3 |
| Each session has a status note from the last 14 days | `fornixdb show status-NAME` for each | that session started before the rules file was written, or its project's rules say otherwise: ask it once |
| No note holds a password, token or key | read the notes | tell the person which note, without repeating the secret; the session rewrites it |
| No session runs with permission checks switched off | ask the person | not supported; see the four checks |

## Repair

Do again only what the check found missing or wrong: shown first, on a yes, with a new line in
the install record. Never rebuild the lists: `open.md` and `closed.md` are the person's record. If
the rules file was changed by hand, show both versions and ask which to keep.

## Remove

In this order, each on its own yes:

1. Ask the person to open the coordinator, ask it "what needs me?" one last time, and then close
   it. They may want to answer what is still open first.
2. Delete the rules file `fornixdb-coordinator.md`. Sessions that are open keep saving notes until
   they are started again; say so.
3. Ask whether the registry entries from the install record should be retired
   (`fornixdb registry retire NAME`). Entries that were there before setup stay. A retired name
   can't be proposed again under the same name, so ask first whether they might set this up
   again; if so, leave the entries.
4. Show the install record, and tell the person what stays whatever they choose: the registry
   entries and their history, the status notes and other memories, and the coordinator's own
   conversations in Claude Code. Then show what is in the coordinator's folder and offer to
   delete it. Many people keep `closed.md`.
5. The status notes and all other memories stay unless the person asks; then use the ordinary
   way to forget a memory in [one-computer.md](one-computer.md).

FornixDB and the plugin itself are not touched. Say at the end what was removed and what was kept.

## Always

- Every change is shown first and made only on a yes.
- Admitting a member, and anything about money, publishing, accounts, passwords and permission
  settings, is the person's own step. So is deleting anything but what this guide set up.
- Never write a password, token or key into a file, a note or the install record.
