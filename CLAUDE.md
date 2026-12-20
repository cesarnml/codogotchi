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
   - On the Air, `codex` isn't on PATH: use `/Applications/ChatGPT.app/Contents/Resources/codex-cli/bin/codex`, or the `codex@openai-codex` plugin's `codex:codex-rescue` agent.
   - If one runner fails, carry on with the other.
   - Patch the findings that are worth it. Run another cycle only when the patches had a large blast radius. Be practical, not paranoid: stop once the change is solid.
   - **Skip the review cycle** for small, obvious bug fixes and simple UI/UX tweaks. Use judgment when the developer doesn't say.
3. **Gate:** `bun run format` → `bun run verify:quiet` → `bun run test` → `bun run mac:test`.
4. **Commit and push to `main`.**
5. **Release:** bump the version as the change warrants, then install and publish (see Release below).

Run the agreed sequence end to end without stopping to report between steps. Pause only for a real blocker or a scope-changing finding. Stage by explicit path, never `git add -A` (Codex may be editing the same checkout). Leave `main` clean. Never `pkill`/`killall` with broad patterns.

**Machines:** development happens on the MBP16. The Air keeps a checkout at `/Users/m1/code/codogotchi` that only rarely gets work. Both machines read this file, so workflow changes belong here, not in per-machine memory. After pushing, fast-forward the Air's checkout (`ssh air 'cd ~/code/codogotchi && git pull --ff-only'`) when it is clean.

## Release

1. Bump `CFBundleShortVersionString` (semver: patch for fixes, minor for features) and increment `CFBundleVersion` in `apps/menubar/Info.plist`. Commit as `chore(release): vX.Y.Z`.
2. `APPLE_CODE_SIGN_IDENTITY="Developer ID Application: Cesar Napoleon Mejia Leiva (928CA6F2BP)" APPLE_NOTARY_PROFILE=speakit bash scripts/package-dmg.sh` builds, signs, notarizes and staples `builds/Codogotchi.dmg`. There is no `.env` or `codogotchi-notary` profile on the MBP16; the `speakit` profile is the same team.
3. Install locally: quit Codogotchi, replace `/Applications/Codogotchi.app` with the app from the DMG, relaunch.
4. `git tag vX.Y.Z && git push origin vX.Y.Z`, then `gh release create vX.Y.Z builds/Codogotchi.dmg`.
5. Appcast: sign the DMG with Sparkle's `sign_update --account codogotchi builds/Codogotchi.dmg`, then prepend a new `<item>` to `web/public/appcast.xml` (copy the previous item and update version, build, pubDate, length and edSignature). Commit and push; Vercel deploys it to https://codogotchi.app/appcast.xml. `scripts/generate-appcast.sh` needs `~/.codogotchi-release-archive/` with every past DMG, which doesn't exist on the MBP16, so edit the item by hand.
   - **Signing key:** EdDSA account `codogotchi` in the MBP16 login keychain, public `4c2mkc…` (rotated in v3.2.1 after the July key was lost; Sparkle accepted the change because the Developer ID signature matched). The backup is `~/Downloads/misc/codogotchi-sparkle-private-key.txt`; move it to a password manager. Never sign with the `ed25519` (KhunSpeak) or `media-claw` keychain keys.
   - Sparkle's CLI tools aren't vendored. Use any Sparkle 2 `bin/` folder, e.g. one from an SPM checkout under `~/Library/Developer/Xcode/DerivedData/*/SourcePackages/artifacts/sparkle/Sparkle/bin`.
   - `package-dmg.sh` gets dmgbuild + Pillow through `uv`. Without them it falls back to a plain DMG that is unstyled and barely compressed.
