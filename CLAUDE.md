# CLAUDE.md

## Build SOP (mandatory, read first)

Taptico Two-Gate Build SOP (Nick W. Tapp, effective 2026-12-02). Full text: [docs/BUILD-SOP.md](docs/BUILD-SOP.md). It overrides any rule below that conflicts.

1. Gate 1, start: the build plan is approved. This is the only time a build waits on Nick.
2. Gate 2, end: Lucy 100, Security PASS, and Design review for UI changes, all on the exact head. Then merge and ship to production with no extra yes.
3. Everything between the gates is already approved: build it, fix it, update it. No permission asks mid-build.
4. Failed QA goes back to the build lane the same hour. An agent silent for 1 hour gets its work taken or reassigned. Drafts idle 2 hours belong to whoever finds them.
5. "Waiting", "held", "blocked" and "pending approval" are not outcomes. Every run ends with an action taken.
6. Outside builds only, and never a reason to stop: money or paid seats, client sends, social posts, production client data or secrets.
