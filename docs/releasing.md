# Releasing

`@lightpanda/browser` releases ship the browser binaries: the packages/<platform>
packages carry them and `packages/browser` pins them exactly as optional
dependencies. The release train, [browser-release.yml], runs them all.

## How the train runs

A stable [lightpanda-io/browser] release `X.Y.Z` (never `-rc`, never nightly)
either is dispatched by their release workflow, or is dispatched by hand from
the Actions tab. The train then:

1. **Bumps the pin** — `packages/<platform>/package.json`, the optionalDependencies of
   `packages/browser`, `src/methods.ts` regenerated from the binary,
   `yarn.lock` — and bumps `@lightpanda/browser` with a patch changeset
   (pending feature changesets stay pending unless the dispatch sets
   `consume_pending_changesets`). It validates (`yarn lint`, `typecheck`,
   `test`) against the new binary, then lands everything as one squash pull
   request.
2. **Packs and tests** the packages with the release's binaries: a clean
   install of the tarballs on all four platforms, plus Deno and Bun.
3. **Publishes the platform packages** — `@lightpanda/browser-<platform>` at
   `X.Y.Z`, with provenance, from the `npm` environment.
4. **Publishes `@lightpanda/browser`** once all four platform packages are on
   npm (an install without them degrades).
5. **Verifies** by installing the published packages on all four platforms and
   running `test/smoke.mjs`.

The pin must hold for the publish jobs to pass: binaries at `X.Y.Z` land on
npm before the `@lightpanda/browser` that pins them, and a version already
published is skipped rather than republished. Re-dispatching the same version
is therefore safe: it republishes only what is missing.

## Dispatching

| Input | Meaning |
| --- | --- |
| `version` | the lightpanda-io/browser release to carry, `X.Y.Z` |
| `publish` | `false` (default) bumps, packs and tests without publishing; `true` releases |
| `consume_pending_changesets` | `false` (default) bumps `@lightpanda/browser` patch for the carried binary and leaves the pending feature changesets pending; `true` also consumes them |

- **Dry run** — dispatch `version=X.Y.Z publish=false`: land and test the bump
  only.
- **Release** — dispatch `version=X.Y.Z publish=true`.
- **Recovery** — dispatch the same `version` and `publish=true` again: only
  the missing pieces are published, and an already staged version ships
  unchanged.
- **Ship pending feature changesets** — dispatch the currently pinned
  `version` with `publish=true` and `consume_pending_changesets=true`: no
  re-pin, just a new `@lightpanda/browser` release consuming the changesets.
  This is also how a hotfix rides: land a manual pin-back first (see below),
  then dispatch that older version with `consume_pending_changesets=true`.

## One-time setup

1. A GitHub App dedicated to this repository's releases (the **distribution**
   app used by the browser repo is read-only on contents and cannot push):
   permissions Contents read & write, Pull requests read & write, installed on
   `lightpanda-io/node-packages` only. Its id and private key go to the
   `RELEASE_APP_ID` and `RELEASE_APP_PRIVATE_KEY` secrets. The app's pull
   requests trigger CI, which the squash merge needs when main requires
   checks; pushes by the workflow's `GITHUB_TOKEN` would not.
2. The **distribution** app of lightpanda-io/browser, granted to
   `node-packages` with Actions write, so their release workflow can dispatch
   the train (the same pattern as their homebrew, docker and python packages).
3. Trusted publishers on npmjs.com: `@lightpanda/browser` trusts the
   `browser-release.yml` workflow, and each `@lightpanda/browser-<platform>`
   package trusts both `browser-release.yml` and `platform-packages.yml`
   (validation follows the calling workflow), all named with the `npm`
   environment. Optionally require approvers on the environment — the only
   human gate left in the flow.
4. If main requires status checks, enable repository auto-merge (the step
   merges with `--auto`); if main requires pull request reviews with auto-merge
   off, the merge step fails on purpose instead of bypassing protection.

## The first release

The pin has to jump many releases at once (`src/methods.ts` will move a lot),
so make the first ride observable:

1. Dispatch `version=<latest stable> publish=false`; review and merge the
   resulting pull request (CI validates it).
2. Dispatch the same `version` with `publish=true`: this is the publish-only
   path; the platform packages ship, then `@lightpanda/browser`, then the
   verify matrix.
3. Merge the browser repo's `update-node-packages` job (the trigger side);
   the next browser release then runs the whole train by itself.

## When something goes wrong

- **A new binary breaks the packages**: validation fails before anything is
  pushed or published; npm stays as it was. Fix the packages on a normal pull
  request; the next browser release retries, or re-dispatch the version.
- **The pull request does not merge within 30 minutes**: main's protection is
  holding it (missing approval, auto-merge off). Merge it by hand and
  re-dispatch the version with `publish=true` for the publish-only path.
- **A publish partially failed**: re-dispatch the same version with
  `publish=true`.
- **A released binary is bad**: never unpublish. Pin back: land a manual
  change (`node scripts/set-browser-version.mjs <older>` plus a changeset),
  then dispatch that older version with `publish=true` and
  `consume_pending_changesets=true` — the guard rejects it only while main
  still pins something newer.

[browser-release.yml]: ../.github/workflows/browser-release.yml
[lightpanda-io/browser]: https://github.com/lightpanda-io/browser
