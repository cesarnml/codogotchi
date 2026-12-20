<!-- soa:start -->

## Son-of-Anton Skill Triggers

Use these skills when working in a consumer repo that has installed Son-of-Anton
via `git subtree add --prefix .son-of-anton`.

- **`soa`** — canonical entrypoint for all SoA commands. Invoke via `Skill` tool with `skill: "soa"` and args such as `plan`, `decompose`, `execute`, `resume`, `triage-ticket`, or `triage-standalone`. Skill: `.son-of-anton/.agents/skills/soa/SKILL.md`.
- **`soa-son-of-anton-ethos`** — invoke automatically whenever the user executes, begins, starts, delivers, implements, continues, resumes, runs, drives, carries, or works on any approved multi-ticket phase/epic or standalone PR. This skill owns execution mechanics, stop conditions, polling, and review outcome recording. Skill: `.son-of-anton/.agents/skills/son-of-anton-ethos/SKILL.md`.
- **`soa-pr-review`** — invoke when the user says `triage`. Triages AI-generated PR review comments. Skill: `.son-of-anton/.agents/skills/pr-review/SKILL.md`.
- **`soa-grill-me`** — invoke before accepting any plan or ticket decomposition. Stress-tests assumptions. Skill: `.son-of-anton/.agents/skills/grill-me/SKILL.md`.
- **`soa-closeout-stack`** — squash-merges completed stacked PRs onto main. Only invoked with explicit developer approval. Skill: `.son-of-anton/.agents/skills/closeout-stack/SKILL.md`.
- **`soa-enter-worktree`** — bootstraps a fresh git worktree with deps and env before starting ticket implementation. Skill: `.son-of-anton/.agents/skills/enter-worktree/SKILL.md`.
- **`soa-write-retrospective`** — writes phase or epic retrospectives to `docs/product/retrospectives/`. Skill: `.son-of-anton/.agents/skills/write-retrospective/SKILL.md`.

## Subagent Review Rules

When invoking a review subagent during orchestrated delivery:

- **Preferred-runner:** pass `--subagent <claude-cli|codex-cli|cursor-cli>` to `subagent-review`. The CLI tries the preferred runner first, then the other programmatic runners, then records an honest `skipped` if none are available. No config changes needed when switching agent platforms.
- **Adversarial prompt required:** assume the implementation has holes. Do not rationalize away anything you notice — flag it and let the human decide. A "did the spec land?" checklist is not a review.
- **No rationalizing findings:** report everything you find. The human decides what to act on.

## .son-of-anton Subtree — Never Edit Directly

**Do not modify any file inside `.son-of-anton/` in this repo.** It is a read-only git subtree pulled from `cesarnml/son-of-anton`. Direct edits will not propagate to other consumer repos and will be overwritten on the next `/soa update`.

- SoA tooling changes belong in `cesarnml/son-of-anton`. Upstream first, then pull via `/soa update`.
- If you spot a needed change inside `.son-of-anton/`, stop and tell the developer — do not patch in place.

## Pre-Commit

**Prerequisite:** Son-of-Anton requires a global `bun` install. All CLI delivery commands run via `bun run deliver …`.

Before committing: run `bun run format` **first**, then stage, then commit. Use `bun run verify` (or `bun run verify:quiet`) and `bun run ci:quiet` as the final publication gate before opening a PR.

**Orchestrator-written artifacts must be formatted before staging.** Files written by `bun run deliver` commands (review JSON, triage JSON, state files, handoffs) never pass through the editor and bypass format-on-save. Stage and commit them before running format and the next CI run will reformat them, leaving a trivially-dirty working tree. Always: format → stage → commit.

<!-- soa:end -->

## Standard Delivery Workflow

The default for every change, unless the developer says otherwise:

1. **Implement directly on `main`** (no branch, no PR). Tests with the change.
2. **Review cycle** for anything beyond a trivial fix. Run two adversarial reviews in parallel on the uncommitted diff:
   - Claude subagent: Sonnet, medium effort.
   - Codex CLI: `codex exec -m gpt-6-luna -c model_reasoning_effort="max" --sandbox read-only -C <repo> "<prompt>" < /dev/null` (fall back to `xhigh` if `max` is rejected; the `< /dev/null` matters, or it waits on stdin).
   - If one runner fails, carry on with the other.
   - Patch the findings that are worth it. Run another cycle only when the patches had a large blast radius. Be practical, not paranoid: stop once the change is solid.
   - **Skip the review cycle** for small, obvious bug fixes and simple UI/UX tweaks. Use judgment when the developer doesn't say.
3. **Gate:** `bun run format` → `bun run verify:quiet` → `bun run test` → `bun run mac:test`.
4. **Commit and push to `main`.**
5. **Release:** bump the version as the change warrants, then install and publish (see Release below).

## Release

1. Bump `CFBundleShortVersionString` (semver: patch for fixes, minor for features) and increment `CFBundleVersion` in `apps/menubar/Info.plist`. Commit as `chore(release): vX.Y.Z`.
2. `APPLE_CODE_SIGN_IDENTITY="Developer ID Application: Cesar Napoleon Mejia Leiva (928CA6F2BP)" APPLE_NOTARY_PROFILE=speakit bash scripts/package-dmg.sh` builds, signs, notarizes and staples `builds/Codogotchi.dmg`. There is no `.env` or `codogotchi-notary` profile on the MBP16; the `speakit` profile is the same team.
3. Install locally: quit Codogotchi, replace `/Applications/Codogotchi.app` with the app from the DMG, relaunch.
4. `git tag vX.Y.Z && git push origin vX.Y.Z`, then `gh release create vX.Y.Z builds/Codogotchi.dmg`.
5. Appcast: add a new `<item>` to `web/public/appcast.xml` signed with Sparkle's `sign_update` (`--account <acct>`). The Codogotchi EdDSA private key (public `YCLg2Rv…` in `Info.plist`) is **not** in the MBP16's or the Air's keychain as of 2026-12-20; only the KhunSpeak (`ed25519`) and `media-claw` keys are. Never sign with those. Without the right key, publish the GitHub release and leave the appcast alone. `scripts/generate-appcast.sh` needs `~/.codogotchi-release-archive/` with every past DMG, and that archive isn't on the MBP16, so prepend the item by hand instead of regenerating. Commit and push; Vercel deploys it to https://codogotchi.app/appcast.xml.
