**SocratexAI** is my personal set of rules for working with AI coding agents.<br>
It runs on **Claude Code** and **Codex**.

It started as a multi-step pipeline.<br>
Today it's a small rule core instead:<br>
short rules, a work flow kept as data, and a few scripts and hooks.

What it does:

- shared rules and one reply style for both agents
- a work flow as an if-then table: clarify, plan, delegate, implement, check, review, commit
- model routing: cheap models search and type, the strongest ones plan and review
- a guard hook that blocks destructive commands and secret-file reads
- skills, plus a loop that turns my corrections into reviewed rule edits
- a ledger of every tool and method I weighed (142 so far: 85 adopted, 29 rejected, 28 open)

What it is not:

- not a framework and not a benchmark winner<br>
  (I have no measurements of its overall effect)
- most rules are text the model follows, not enforced code<br>
  (only the safety guard is enforced)
- young, one author, built around how I work

The human stays responsible for context, decisions and verification.

Open source, so you can take only the parts you need.
