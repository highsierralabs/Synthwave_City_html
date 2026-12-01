---
id: T17-publish
title: Push to the private remote and prepare GitHub Pages
status: done
depends_on: [T16]
owns: [plans/T17-publish.md, .github/**, docs/GOVERNANCE.md, .githooks/**]
reads: [Agents.md, docs/release/**, ../Synthwave_City/.github/workflows/pages.yml]
budget: 0            # packed bytes added to the shipped file
executor: orchestrator
updated: 2026-12-01
---

# T17: Push to the private remote and prepare GitHub Pages

## 1. Purpose

The operator, 2026-11-19: "I've created the private remote at
https://github.com/highsierralabs/Synthwave_City_html. Commit and push the build with a playable
version on the GitHub.io. I will review it before we push it to public."

After this task `main` is on the private remote, and a Pages workflow publishes the committed release
file as `index.html` as soon as Pages can be enabled.

## 2. Context and orientation

- The parent project's workflow (`../Synthwave_City/.github/workflows/pages.yml`) builds with npm and
  deploys only while the repository is public. Its action pins are reused here.
- The product is committed as `docs/release/synthwave-city.html` and must be byte-identical to a
  fresh build (Agents.md, definition of done), so the site serves that file instead of rebuilding.

## 3. Scope

In: the workflow, the remote, the push, the records; and, since 2026-11-29, the governance page and
the git hooks. Out: making the repository public, the account plan, a custom domain.

## 4. Interfaces

The site, when live: `https://highsierralabs.github.io/Synthwave_City_html/` (the UTF-16 file) and
`.../safe.html` (the ASCII twin).

## 5. Plan of work

M1. Scan the history for home paths, host names, tailnet addresses and secrets. M2. Try to enable
Pages. M3. Workflow, records, commit, remote, push. M4. Watch the workflow run.

## 6. Validation and acceptance

- The scan finds nothing private. `git ls-remote origin main` equals local `HEAD`. The workflow's
  build job succeeds; its deploy job is skipped while the repository is private.

## 7. Idempotence and recovery

Pushing again is harmless. Enabling Pages later: `gh api -X POST
repos/highsierralabs/Synthwave_City_html/pages -f build_type=workflow`, then re-run the workflow.

## 8. Progress

- [x] 2026-11-19 M1. 37 commits, all authored by the noreply address, no AI trailers. No match in
  any commit for the user's home folder, `Users/`, the desktop's host name, the tailnet name, `ts.net`,
  100.x or 192.168 addresses, GitHub or Anthropic token prefixes, `password`, `api key`, private
  keys or e-mail addresses. Present and not private, but worth a look before going public: workspace
  paths `C:\highsierralabs\...` in Agents.md, `tools/pack/browser-test.mjs` and plans T00, T01, T04 to
  T07, T09, T13 and T15 (they point at the parent project on this machine).
- [x] 2026-11-19 M2. Blocked: `POST /repos/.../pages` answered 422, "Your current plan does not
  support GitHub Pages for this repository."
- [x] 2026-11-19 M3. Workflow and records committed (`d6f6d59`); `origin` added; `git push -u origin
  main`; `git ls-remote origin main` = local HEAD `d6f6d59`.
- [x] 2026-11-19 M4. Run 44686037113: build job success in 6 s, deploy job skipped (private). The
  downloaded `github-pages` artifact holds `index.html` and `safe.html` byte-identical to
  `docs/release/synthwave-city.html` and `.safe.html`, and `LICENSE`.
- [x] 2026-11-20 Review copy, the operator's choice: a tailnet-only preview. A scratch Node server
  outside the repository binds `127.0.0.1:5182` and serves `docs/release/` (`/` the UTF-16 file,
  `/safe.html` the ASCII twin, `text/html`, `no-store`, read on every request); `tailscale serve
  --bg --http 5182` maps the tailnet to it, no funnel. Over the tailnet address both pages came back
  200 `text/html` and byte-identical to the release files, and both booted in Chromium on the GPU
  with a canvas and no console or shader errors. Not checked: the operator's phone or tablet. The
  mapping persists; the server lives only as long as the session that started it. Remove with
  `tailscale serve --http=5182 off`.
- [x] 2026-11-20 Release, on the operator's instruction ("Go ahead and make the repo public and turn
  on github.io. Takedown the tailnet and Tailscale mapping on port 5182."). `1e7896d` pushed;
  `gh repo edit --visibility public` (now PUBLIC, MIT); Pages enabled with `build_type=workflow`;
  run 44770007503: build and deploy succeeded. The site's `/` and `/safe.html` answer 200 and are
  byte-identical to the release files; GitHub sends `text/html; charset=utf-8`, and the byte order
  mark wins over it, as designed (architecture.md, the container). Both pages booted in Chromium on
  the GPU with a canvas and no errors other than a 404 for `/favicon.ico`, which the site does not
  have. The preview server was stopped and `tailscale serve --http=5182 off` run; nothing listens on
  5182 and no mapping names it. Records: Agents.md (Git), a play link in README.md.
- [x] 2026-11-29 Git governance, on the operator's instruction ("Go-ahead and make the changes to the four repos."). The operator ratified
  a git governance baseline for every repository (`https://github.com/highsierralabs/Git_Governance`,
  `BASELINE.md` version 1.0) and chose the repositories where a push publishes as the first to adopt
  it. Added: `docs/GOVERNANCE.md`, this repository's settings; `.githooks/`, the baseline's hook kit
  version 1.0, copied unchanged but for `governance.conf` (`publishes=true`, `adopted` set to
  `b2d52e8`). `owns` and the §14 row gain both paths; Agents.md (Git) points at the page and gives
  the command that switches the hooks on. Nothing in `src/`, the tools or `docs/release/` changed, so
  the shipped file is the same bytes. Checks before the commit: `npm run check`,
  `CHECK OK` (typecheck, `115 passed (115)`, import rules, plans:check); the public-safety scan of the
  staged tree, 0 findings.
- [x] 2026-12-01 Baseline version 1.1, on the operator's instruction ("Ratified."). The operator
  ratified version 1.1 of the git governance baseline, which adds rules for parallel work and four
  settings. `docs/GOVERNANCE.md` names version 1.1 and gains one row, Parallel work: shared tree,
  which is what Agents.md (Parallel tasks) already describes. The hooks are unchanged, at kit
  version 1.0. Nothing in `src/`, the tools or `docs/release/` changed, so the shipped file is the
  same bytes. Checks: `npm run check`, `CHECK OK` (typecheck, `115 passed (115)`, import rules,
  plans:check). The public-safety scan was not run: it reads a commit, and there is none yet. Not
  committed.

## 9. Surprises and discoveries

- GitHub Pages is not available for a private repository on this account's plan. Where it is (a paid
  plan), the site is still public to anyone with the address; only GitHub Enterprise Cloud can
  restrict a Pages site to signed-in users. A private preview on github.io is not possible here.

## 10. Decision log

- 2026-11-19. **Serve the committed file, do not rebuild in CI.** The reviewed file is the published
  file, and the workflow needs no Node, npm or Chromium.
- 2026-11-19. **Deploy only while public**, as in the parent: until then every push would fail the
  deploy job.
- 2026-11-19. **Nothing made public, no plan changed.** Both are the operator's decisions.
- 2026-11-29. **The git governance baseline binds this repository**, at the operator's word. No id
  scheme is enforced. The operator kept the subject limit at 72 characters; 21 of the 41 earlier
  subjects are longer and stay as they are, because history is not rewritten.
- 2026-11-29. **The hooks are a copy in the repository**, not a download or a submodule: a hook that
  fetches code when it runs is a way in.
- 2026-12-01. **Parallel work stays in the shared tree.** Version 1.1 of the baseline offers task
  branches in linked worktrees as a second mode; this repository keeps the default, with tasks kept
  apart by disjoint `owns` lists (Agents.md, Parallel tasks). Nobody has checked that the build and
  the tests stay out of a nested `.worktrees/` folder, or how a worktree would get `node_modules/`.

## 11. Contract change requests

None.

## 12. Outcomes and retrospective

Public and live at `https://highsierralabs.github.io/Synthwave_City_html/` since 2026-11-20, serving
the committed release file unchanged. The tailnet preview is removed. Not verified by me: the site
on the operator's phone or tablet, Firefox and Safari. The workspace paths noted in M1 went public as
they were, by the operator's decision.

2026-11-29, git governance: the repository follows the operator's baseline, with its settings in
`docs/GOVERNANCE.md` and its hooks in `.githooks/`. Not verified by me: the `pre-push` hook on a real
push from this repository (it was run by hand against the adoption commit, and its refusals were
exercised in throwaway repositories by the kit's self-test, 33 cases); and the hooks in any other
clone, where `core.hooksPath` has to be set again.

2026-12-01, baseline version 1.1: the repository follows version 1.1 of the baseline, which adds
rules for parallel work. Its mode is the shared tree, as before, and `docs/GOVERNANCE.md` says so.
