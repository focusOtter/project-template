# Bootstrap — the standard start for every project

*Michael's rule: everything gets a repo, set up the same way every time, plus a
linked Google Drive folder for notes so the repo stays uncluttered. This file is
the checklist. Delete it from a project repo once setup is done — it lives
permanently in the template.*

## What Michael supplies (one message)

- Project name (or a working title)
- One or two sentences: what it is, who it's for
- Which account/org (@mtliendo personal vs @focusotter brand) — Edison asks if unclear
- Anything already known: stack, deadline, related Drive/social links

**Visibility rule (Michael, 2026-12-24): repos default to PUBLIC.**
Private only when Michael says so for that specific project.

## Setup checklist (Edison, in order)

- [ ] **Repo** created with the name and a one-line description (≤120 chars,
      written for a stranger landing cold). Public by default.
- [ ] **Topics/tags** — 3–6, lowercase: domain + stack + format
      (e.g. `auth0`, `ai-agents`, `talk`, `maker`).
- [ ] **README** — from this template's README.md, filled in, no placeholder
      brackets left behind.
- [ ] **OG image** (1200×630) generated in Michael's Focus Otter style: project
      title, one-line hook, otter mark. Set as the repo's social preview
      (Settings → Social preview) and saved to the Drive folder as `og-image.png`.
- [ ] **Google Drive folder** named to match the repo, with subfolders `notes/`,
      `media/`, `social/` — linked from the README, and the repo linked back
      from a `LINKS` doc in the folder.
- [ ] **Starter issues** — only ones Michael asked for or that the brief
      implies, each with owner + done-when, using the handoff template in
      HANDOFF.md.
- [ ] **Access check** — the step that's easy to forget: confirm both the Muse
      GitHub App and Devin's app can actually see the new repo (app
      installations are per-repo selections; a brand-new repo may need to be
      added). Edison verifies his own read access; Michael confirms Devin's
      side when he briefs it.

## What Michael does next

1. Chat with Devin: lay out the project's goals, get the **project board** set
   up (`Backlog → Ready → In progress → Review → Done`).
2. First live test on a new repo: have Edison tag Devin on a small real task
   and confirm Devin reacts — that validates the whole handoff before the
   workflow depends on it.

## Naming conventions

- Repo: lowercase-kebab, short enough to say out loud (`vb-pov`, not
  `volleyball-point-of-view-app-v2`)
- Drive folder: same name as the repo, so the pair is findable from either side
- Issues: verb-first titles (`Add OG image to talk page`), owner in the body,
  not the title
