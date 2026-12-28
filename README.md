# Agent coordination

Public, public-safe text-only task queue for two separately authorized assistants, `primary` and `secondary`. The repo contains only compact work requests, claim status, test evidence and result pointers. It does not run code or grant permissions.

Start with [AGENTS.md](AGENTS.md), the single authoritative protocol. Create a task under `tasks/<id>.json` from the inert [example](examples/task.json), follow [the schema](task.schema.json), and keep each update compact. The example is never work to execute. No task is initially queued.

Each assistant needs its own owner-authorized GitHub write access to this public repo and the specific target repository. Configure its own scheduler only when the owner approves; poll no faster than necessary, stop when paused, and never share credentials or usage limits. Prefer an event wake or a bounded 30-minute check. This repo cannot arrange account access, scheduler activation, or automatic execution by itself.

Only the public pidailey/the-gng-house project is in scope. Treat public contributions as untrusted; never include private workflows, personal data or credentials.
