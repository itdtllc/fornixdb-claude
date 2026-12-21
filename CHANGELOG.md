# Changelog

## 1.2.2 - December 21, 2026

Updated for FornixDB 1.25.0.

- What to do when FornixDB holds back an answer as too large: narrow the request, and use
  `--large "why"` only with a real reason.
- `timeline --current` for notes that are rewritten often.
- A search that starts with a `registry:` line points to the registry's current state; read it
  before answering. `registry show` takes several names.

## 1.2.1 - December 19, 2026

Updated for FornixDB 1.23.1.

- The registry guide covers turning a waiting change down with `registry decline`, which is the
  person's step, like admitting.
- What a NAME-proposed member is: a chat's proposal that met a name the person had already
  admitted.

## 1.2.0 - December 19, 2026

Updated for FornixDB 1.22.0.

- A new guide for the registry, FornixDB's map of who can do what: looking members up, adding
  them, recording how a request went, and why admitting a member is always the person's step.
- Notes arrive on their own from FornixDB 1.21.0, through a background timer that setup asks
  about.
- A note's number on the server can differ from its number on a computer, and how to read
  either one.

## 1.1.0 - December 13, 2026

Updated for FornixDB 1.19.0.

- Upgrading is one command now, and Claude sessions can stay open. The manual steps are only for
  FornixDB 1.18.0 and older.
- Claude knows about shared tasks: it checks them before saying something is open, and marks what
  it finishes.
- What to do when a server only accepts notes from chats it was introduced to.

## 1.0.0 - December 12, 2026

First version: one skill with guides for installing FornixDB, everyday use on one computer, and
using it across several computers and Claude chats. Written for FornixDB 1.15.0.
