# Install, connect, upgrade, fix

You need to be able to run commands on the person's computer. On Windows use `python` or `py`
where this guide says `python3`.

## 1. Look first

Run `python3 --version` (3.10 or newer is needed) and `fornixdb --version`. If FornixDB is
already there, go to step 3.

## 2. Install

The current install command is in FornixDB's own instructions:
https://github.com/itdtllc/fornixdb#requirements. Read it there, because it names the current
release. Show the person the command, and run it only when they say yes.

Use a virtual environment of its own, so nothing else on the computer is affected and it works
on systems that refuse packages outside one:

```bash
python3 -m venv ~/.fornixdb/venv
```

Install with that environment's Python: `~/.fornixdb/venv/bin/python`, or on Windows
`%USERPROFILE%\.fornixdb\venv\Scripts\python.exe`. The `fornixdb` and `fornixdb-mcp` programs
are then in the same folder. They aren't on the PATH, so use their full paths wherever this
skill says `fornixdb`.

## 3. Make the memory

```bash
fornixdb init
```

This makes `~/.fornixdb/fornix.db`. The first save or search also downloads a small language
model (about 30 MB, from Hugging Face) so searches can match by meaning. Nothing about the
person is sent. Without it, FornixDB still searches by word and date.

## 4. Connect Claude Code

Ask first. Use the full path to the program:

```bash
claude mcp add --scope user fornixdb -- ~/.fornixdb/venv/bin/fornixdb-mcp
```

`--scope user` makes it available in every project. The tools appear in the next session.

## 5. Offer the two automatic parts

Explain each one, and add it to the `hooks` in `~/.claude/settings.json` only if the person
agrees. Keep every hook that is already there.

- **Remember each session.** When a session ends, FornixDB saves a short summary of it.
- **Keep in step.** When a message is sent, FornixDB delivers reminders that are due and, if
  the person uses a server, syncs in the background. From 1.21.0 a computer that syncs also gets
  a system timer that syncs every ten minutes; `fornixdb configure` asks about it first.

```json
{
  "hooks": {
    "SessionEnd": [{ "hooks": [{ "type": "command", "timeout": 30,
      "command": "/FULL/PATH/python -m fornixdb.adapters.claude_code_session_end --db /FULL/PATH/fornix.db" }] }],
    "UserPromptSubmit": [{ "hooks": [{ "type": "command", "timeout": 15,
      "command": "/FULL/PATH/python -m fornixdb.adapters.claude_code_recall --db /FULL/PATH/fornix.db" }] }]
  }
}
```

Use the environment's Python and the store's real path. Put quotes around a path that has spaces.

## 6. Check it

```bash
fornixdb doctor
fornixdb store --name setup-test --topic setup --gist "FornixDB was set up on this computer"
fornixdb recall "set up on this computer"
```

`doctor` should report the store as ok, and both hooks if they were added. Then have the person
start a new session and ask "what do you remember about the setup?".

`fornixdb configure` walks through the settings. The defaults suit most people.

## Upgrade

Ask first, then run these with the Python FornixDB is installed in (step 2):

```bash
fornixdb --version
fornixdb upgrade --check
fornixdb upgrade
```

**From 1.19.0 on, that is all.** Claude sessions can stay open, on Windows too. The command backs
up the memories, installs the newest release, checks that it can open them, and puts the old
version back if anything fails. On Windows, run it as `python -m fornixdb upgrade`.

**Version 1.18.0 or older** doesn't have `fornixdb upgrade`. Follow the steps for it at
https://github.com/itdtllc/fornixdb#upgrading, one last time. On Windows a running
`fornixdb-mcp.exe` makes pip fail and can break the old version, so don't skip the step about it.

**Installed from a clone** (`pip install -e .`)? The same page says which version to check out
first.

Afterwards, open sessions keep the old version until they are restarted. Tell the person, and run
`fornixdb doctor`.

## Fix

| What they see | What to do |
|---|---|
| `fornixdb` not found | Use the full path (step 2). |
| "no FornixDB store at ..." | Run `fornixdb init`, or name the right file with `--db PATH`. |
| No FornixDB tools in Claude | Check `claude mcp list`, then start a new session. |
| Memories seem to be missing | Two stores may be in use. Compare the paths in `claude mcp list` and in the hooks. |
| An upgrade failed | Read its message: it says whether the old version is back. The backups are in `~/.fornixdb/upgrade-backups`. |
| Anything else | `fornixdb doctor`, then `fornixdb errors`. |

## Turn it off

`claude mcp remove fornixdb` disconnects it. Remove the two hooks from `settings.json` as well.
The memories stay in the file until the person deletes it.
