# FornixDB for Claude

![FornixDB for Claude: memory that lasts, on your own computer](assets/banner.jpg)

Claude forgets everything when a session ends. [**FornixDB**](https://github.com/itdtllc/fornixdb)
gives it a memory that lasts, kept in a file on your own computer. This plugin teaches Claude how
to set FornixDB up with you and how to use it well.

FornixDB is free and open source (MIT), from ITDT LLC.

## What you can ask

- "Set up FornixDB on this computer."
- "Remember that we chose the blue design, and why."
- "What did we decide about the menu last week?"
- "Where did I leave off on the website?"
- "What's still open on the website, and what did the other session finish?"
- "Upgrade FornixDB."
- "Leave a note for my laptop." (needs your own server, see below)
- "Which of my sessions can transcribe audio, and is it running?"
- "Set up a coordinator for my sessions." Then, in the coordinator: "What needs me?"

## What's in it

One skill, **fornixdb**, with six short guides, and one agent description. Claude opens only the
guide it needs.

| Guide | What it covers |
|---|---|
| Install | Set up FornixDB, connect it to Claude Code, upgrade it, fix common problems |
| One computer | Save, find, correct and forget memories, and share a task list between sessions. This is all most people need. |
| Connected | Several computers, and notes between Claude chats and Claude Code sessions |
| Registry | A map of the AI sessions, models, programs and people your AIs can turn to: what each is for, its limits, whether it's up and how to start it |
| Coordinator setup | Set up, check, repair or remove a coordinator. For people who run three or more sessions |
| Coordinator | What the coordinator session does: suggests which session should do a job, and keeps one list of the questions that wait for you |

The plugin is instructions only. It has no scripts, no hooks and no server of its own.

**The coordinator** is one more Claude Code session that you start yourself. It reads the short
status notes your other sessions save, merges repeated questions, and shows you one list with the
exact words to type and where. It approves nothing: a yes to an action counts only where you
type it. You need it only if keeping track of several sessions has become work.

## Start

1. In Claude Code, add the plugin, then start a new session:

   ```
   /plugin install fornixdb --marketplace itdtllc/fornixdb-claude
   ```

   If your version doesn't accept that line, run these two:

   ```
   /plugin marketplace add itdtllc/fornixdb-claude
   /plugin install fornixdb@fornixdb-claude
   ```

2. Say "Set up FornixDB on this computer."
3. Claude shows you the install command from
   [FornixDB's own page](https://github.com/itdtllc/fornixdb#requirements) and runs it when you
   agree. It needs Python 3.10 or newer, on macOS, Windows or Linux.

Setup needs Claude Code, because a web or phone chat can't install software on your computer. A
chat can share the memory afterwards if you run your own FornixDB server.

## What setup changes

Claude asks before each of these:

- **Installs FornixDB**, in a folder of its own, with a small language model (about 30 MB, from
  Hugging Face) the first time it's used.
- **Connects it to Claude Code**, so Claude can save and find memories.
- **Adds two hooks, if you want them.** One saves a short summary when a session ends. The other
  delivers reminders, and syncs if you use a server.

Setting up the coordinator, only if you ask for it, adds three more things, each on your yes: a
folder for its lists, entries for your sessions in the registry (you admit them yourself), and a
small rules file in your Claude Code folder that asks each session to keep a status note. Your
`CLAUDE.md` and your permission settings are not touched. "Remove
the coordinator" takes them out again.

## Your data

Your memories stay in a file on your computer. They go to another computer only if you set up your
own server. ITDT LLC receives nothing. What Claude reads from the memory becomes part of your
conversation, like anything else you show it. See [PRIVACY.md](PRIVACY.md).

## More

- [FornixDB](https://github.com/itdtllc/fornixdb): the program, and its full documentation
- [Running your own server](https://github.com/itdtllc/fornixdb/blob/main/HOSTING.md)
- [What's new in this plugin](CHANGELOG.md)
- Questions: https://itdtllc.com/contact.html
