# AGENTS.md

Rules for coding agents working in this repo. They add to the rules that are already here and never loosen them:

- `README.md`: stack, running locally, use, scripts and privacy.

Words such as orchestrator, checkpoint and definition of done are explained in [docs/agent-playbook.md](docs/agent-playbook.md). The playbook also says which practices need a tool or setting that this repo doesn't have yet.

## Build and test

Found in `package.json` and `README.md`. None of these was run when this file was written (2026-12-21), so each is **not verified** until someone runs it and notes the result.

| What | Command |
|---|---|
| Install | `npm ci` |
| Dev server | `npm run dev` |
| Typecheck and production build | `npm run build` |
| Preview the build | `npm run preview` |

- A phone's camera needs HTTPS unless the page is on `localhost` (README).
- There is no test runner and no CI workflow.

## Safeguards

- **Privacy.** The camera and microphone see real people. Keep to the README's privacy section: don't add uploads, logging or analytics of camera data without the owner.
- **Secrets.** This repo is public. Never commit keys or `.env*` files.
- **Ask the owner first** before you:
  - send camera or microphone data anywhere off the device
  - push to `main` or merge into it
  - deploy, or change hosting settings, environment variables or domains
  - change CI, hooks or tool settings
  - force-push or delete a branch.

## Delegating

- **Delegate** independent work that touches different files and can be checked on its own, such as:
  - two pages or components that don't share files
  - research while you build.
- **Brief each helper:** its branch, the files it may touch, the commands to run, and what to report.
- **Review:** have a second agent review the diff of anything that touches camera, microphone or privacy code.
- **Do it yourself** when the job is:
  - a small fix or a lookup
  - two edits to the same shared file (a layout, the global CSS, a shared component)
  - the final check of a claim you are about to make.

## Checkpoints (before compaction, a handoff, or a long step)

1. Commit the working state on your own branch (never `main`). The message says what works and what doesn't. Push when the session allows it.
2. Write down:
   - what changed
   - the commands you ran and their results
   - decisions and the reasons for them
   - what's left and any open questions.

   Put the note in the commit message, or in `docs/agent-notes/<task>.md` if it needs more than a few lines.
3. Keep scratch output (screenshots, logs, build output) out of git. Say where it is if the next session needs it.

## Before saying "done"

- Run the checks that cover what you changed. Report each one as passed, failed (with the output) or not run (with the reason). A check you couldn't run is "not verified", never "passed".
- **Any code:** `npm run build`.
- **Camera features:** tried on a real device with a camera, or "not verified on a device".
- Read your own diff as a reviewer would. Make sure no secret, `.env` file, private data or scratch output is staged.
- Update any docs the change makes wrong: AGENTS.md, `README.md` and the playbook.
