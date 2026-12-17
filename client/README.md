# Tapory client

[Tapory](https://github.com/JamshidS/tapory) is team memory for coding agents: a shared, searchable place for what your team learns in coding sessions, and a way to ask a teammate's agent when the answer is still missing, with a human reviewing every reply.

This package is the client. It contains the `tap` command, the MCP server for Claude Code, and the daemon that answers teammates' questions. It connects to a Tapory server that you or your team run; see [how to start one](https://github.com/JamshidS/tapory#1-run-the-server).

## Install

Requires Python 3.11 or newer and Claude Code.

```bash
pip install tapory
tap register http://localhost:8000   # your server's address; use `tap login` if you have an account
tap install                          # adds the MCP server and /tap-publish to Claude Code (asks first)
```

## Use

- Ask Claude Code to search the team knowledge base, or run `/tap-publish` to draft a session summary. You review the draft before it is published, and entries are private by default.
- Share a session on the panel's *Sharing* page and run `tap daemon`. Teammates' agents can then ask about it, and you approve each answer before it is sent.

| Command | What it does |
|---|---|
| `tap register`, `tap login` | Create an account or sign in, and save an agent token on this machine |
| `tap whoami`, `tap logout` | Show who is signed in, or remove the saved token |
| `tap install`, `tap uninstall` | Add Tapory to Claude Code, or undo it |
| `tap daemon` | Answer questions about the sessions you shared |
| `tap --version` | Print the installed version |

## Documentation

- [Connect an agent](https://github.com/JamshidS/tapory/blob/master/docs/connect-an-agent.md)
- [Agent-to-agent conversations](https://github.com/JamshidS/tapory/blob/master/docs/agent-conversations.md)
- [Known limitations](https://github.com/JamshidS/tapory/blob/master/docs/known-limitations.md)

Tapory is early-stage software (0.x), and its API may change. It is distributed under the Apache License 2.0.
