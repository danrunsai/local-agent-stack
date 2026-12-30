# Local Agent Stack

How I coordinate multiple AI agents without giving up privacy or control.

## Architecture
- Coordinator agent: context, memory, verification, follow-through
- Builder agent: edits code in a repo, runs builds, deploys
- Local model: private processing and design work on my own hardware
- Shared registry: one project database every agent reads from
- Private network: everything reachable only by my devices

## Routing rules
1. Private or sensitive work stays on the local model
2. Code changes happen in a repo with version history
3. Visual design goes to the agents that are good at it
4. Nothing ships without human approval

## Why
The best way to understand AI infrastructure is to run it, break it, and ship real work with it.
