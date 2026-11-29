# Whatloom SOC runbook

Whatloom turns a founder’s research and product decisions into a reviewed brief. The GitHub Pages edition offers a static notebook. The local Next.js server and macOS app can also invoke separately installed Codex or Claude CLIs and optionally publish a generated product to a new GitHub repository. First identify the edition, local build ID or Pages deployment, and whether the report concerns Whatloom itself or a repository created by a user. [Product guide](../README.md) · [Organization SOC playbook](https://github.com/nimeshbuilds/.github/blob/main/bot/soc.md)

## Boundaries and owners

| Handoff | What the responder verifies |
| --- | --- |
| Hosted browser → local capabilities | The Pages builder stages an explicit file list. Local API routes and agent execution must stay out of the hosted artifact. The local server checks request host and origin for mutations. Route changes across these boundaries to the web maintainer. [Pages builder](../scripts/build-pages.mjs) · [Local request authorization](../lib/agent-server.ts) |
| Founder’s revision → coding CLI | AI suggestions and imported research are drafts. A build requires approval of the current revision. Record the project revision, build job ID, provider and phase. Keep the founder’s brief and connected account details private. [Build orchestration](../lib/founder-server.ts) |
| Generated workspace → verification → GitHub | Whatloom independently reruns recorded checks, screens files, binds verification to source bytes and tracks the publication destination outside generated source. Confirm account, owner, repository identity, visibility, file digest and remote commit. A builder’s completion message alone cannot establish publication. [Verifier and publisher](../lib/build-publish.ts) · [GitHub account binding](../lib/github-connection.ts) |
| Source tag → downloadable Mac app | The release job matches the tag to the package version, pins its bundled Node version and checks the app before publishing tagged artifacts. This distribution uses ad-hoc signing. Record tag, workflow run, ZIP or DMG checksum and architecture. [Mac release workflow](../.github/workflows/mac-release.yml) · [Native distribution model](../desktop/README.md) |

## Signals and incident actions

The triage bot records UTC time, edition, revision, job phase and sanitized result. `BUILD_CHANGED_AFTER_VERIFICATION` means the verified snapshot no longer matches. `GITHUB_CREATE_UNCERTAIN` means creation has an ambiguous outcome. `GITHUB_PUSH_UNCONFIRMED` means remote commit confirmation is missing. Keep those states distinct. Do not mark a publication as successful or retry blindly. Privately reconcile the recorded destination and commit with the owner. Preserve the job record and digest without attaching generated source, provider output, tokens or device codes publicly.

If there is evidence of unintended publication, ask the user who controls the build to stop the job and suspend further publishing. The destination repository owner handles access changes and any credential rotation. The release maintainer handles Whatloom’s own Pages or Mac artifacts. Capture which of those surfaces is affected before proposing rollback. A generated repository can require its own incident owner even after Whatloom is patched.

## Regression and closure

Use a disposable checkout with the lockfile, the project’s Node version and no personal CLI credentials. From the root, after dependencies are installed, run:

```sh
node --experimental-strip-types --test tests/agent-server.test.mjs tests/github-connection.test.mjs tests/build-publish.test.mjs
npm run typecheck
```

The publisher tests use a temporary bare Git remote and simulated GitHub responses. Add a regression assertion at the affected handoff. Follow [AGENTS.md](../AGENTS.md) for changes to Next.js code. Close the case with a reviewed fix, passing checks, a verified destination or artifact, and the owner’s disposition for previously published copies. Use the [Pages workflow](../.github/workflows/pages.yml) to identify the hosted deployment separately from a Mac release.
