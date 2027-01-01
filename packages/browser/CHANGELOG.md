# @lightpanda/browser

## 2.0.7

### Patch Changes

- browser binary updated to 1.0.12: https://github.com/lightpanda-io/browser/releases/tag/1.0.12

## 2.0.6

### Patch Changes

- browser binary updated to 1.0.11: https://github.com/lightpanda-io/browser/releases/tag/1.0.11

## 2.0.5

### Patch Changes

- browser binary updated to 1.0.10: https://github.com/lightpanda-io/browser/releases/tag/1.0.10

## 2.0.4

### Patch Changes

- browser binary updated to 1.0.9: https://github.com/lightpanda-io/browser/releases/tag/1.0.9

## 2.0.3

### Patch Changes

- browser binary updated to 1.0.8: https://github.com/lightpanda-io/browser/releases/tag/1.0.8

## 2.0.2

### Patch Changes

- browser binary updated to 1.0.7: https://github.com/lightpanda-io/browser/releases/tag/1.0.7

- [#58](https://github.com/lightpanda-io/node-packages/pull/58) [`5af504c`](https://github.com/lightpanda-io/node-packages/commit/5af504cab76942b0a83e3ed275a62fe0f95c06d7) Thanks [@nrigaudiere](https://github.com/nrigaudiere)! - Chore: update dependencies (yargs 18.2.0, terser 5.51.4, dev tooling refresh)

- [#57](https://github.com/lightpanda-io/node-packages/pull/57) [`0d720aa`](https://github.com/lightpanda-io/node-packages/commit/0d720aa7c6a3d819b969ff3ae4ea94222080fe46) Thanks [@nrigaudiere](https://github.com/nrigaudiere)! - Docs: refreshed README header (project positioning, License and Discord badges) and benchmark section (updated figures and links)

## 2.0.1

### Patch Changes

- browser binary updated to 1.0.7: https://github.com/lightpanda-io/browser/releases/tag/1.0.7

## 2.0.0

### Major Changes

- [#39](https://github.com/lightpanda-io/node-packages/pull/39) [`8859020`](https://github.com/lightpanda-io/node-packages/commit/8859020ef243f4615a7027fd7e7d6fef22e3e2b5) Thanks [@arrufat](https://github.com/arrufat)! - - Feat: the platform packages carry browser 1.0.6 instead of 0.4.1

  - Feat: `Browser` / `Session` methods for the browser tools added since 0.4.1: `acceptCookies`, `callPageTool`, `classify`, `download`, `login`, `pageTools`, `popups` and `run`, plus their new options (`goto`'s `waitUntil: 'settled'`, among others)

- [#35](https://github.com/lightpanda-io/node-packages/pull/35) [`0fb2ccd`](https://github.com/lightpanda-io/node-packages/commit/0fb2ccd6824c6b70dfb55ea22467be24e6f0afb6) Thanks [@arrufat](https://github.com/arrufat)! - - Feat: the browser binary ships in optional platform packages (`@lightpanda/browser-<platform>-<arch>`), so no separate install is needed; `npx @lightpanda/browser install` still takes precedence, but a binary a 1.x `install` left behind now comes after the bundled one

  - Feat: `findBinary` and `bundledBrowserVersion` exports
  - `lightpanda.fetch` runs the binary without a shell and without blocking, and no longer fails on output over 1 MiB. A missing or failing binary now rejects with a `ProcessError` instead of exiting the process
  - The `exports` map only resolves deep imports with their extension: `@lightpanda/browser/dist/index` becomes `@lightpanda/browser/dist/index.js` (or `index.cjs`). The root import is unchanged.

- [#35](https://github.com/lightpanda-io/node-packages/pull/35) [`0fb2ccd`](https://github.com/lightpanda-io/node-packages/commit/0fb2ccd6824c6b70dfb55ea22467be24e6f0afb6) Thanks [@arrufat](https://github.com/arrufat)! - - Feat: high-level `Browser` / `Session` API driving the browser tools (the MCP tool set: `goto`, `markdown`, `extract`, `click`, `fill`, ...) with typed methods

  - Feat: `CDPServer` and `BiDiServer` to run `lightpanda serve` for Puppeteer, Playwright and WebDriver BiDi clients
  - Feat: `dump` and `runScript` for one-shot page dumps and saved script replays, with typed browser options
  - `lightpanda.fetch` and `lightpanda.serve` are unchanged

- [#37](https://github.com/lightpanda-io/node-packages/pull/37) [`d8d0903`](https://github.com/lightpanda-io/node-packages/commit/d8d09030f82357e799a4e6657fb11754ecd3f01c) Thanks [@arrufat](https://github.com/arrufat)! - Feat: `Browser.launch`, `CDPServer.launch` and `BiDiServer.launch` take a `stderr` stream that receives the browser's log

### Patch Changes

- browser binary updated to 1.0.6: https://github.com/lightpanda-io/browser/releases/tag/1.0.6

## 1.6.0

### Minor Changes

- [#29](https://github.com/lightpanda-io/node-packages/pull/29) [`654f4e3`](https://github.com/lightpanda-io/node-packages/commit/654f4e345e8960490d19c0aa4b8ea473db4f8fe5) Thanks [@nrigaudiere](https://github.com/nrigaudiere)! - - Feat/#28 Specific binary installation

## 1.5.0

### Minor Changes

- [#26](https://github.com/lightpanda-io/node-packages/pull/26) [`0521c82`](https://github.com/lightpanda-io/node-packages/commit/0521c82aa774bba6bd5d0b3b902d942200a633e7) Thanks [@nrigaudiere](https://github.com/nrigaudiere)! - **BREAKING CHANGE**

  - Feat/#20 Do not download binary on installation
    > [npm - Breaking changes for v12](https://github.blog/changelog/2026-06-09-upcoming-breaking-changes-for-npm-v12/)

## 1.4.0

### Minor Changes

- [#24](https://github.com/lightpanda-io/node-packages/pull/24) [`3465bd7`](https://github.com/lightpanda-io/node-packages/commit/3465bd74d473ff8ce0ea65263c580f20b9ae27be) Thanks [@nrigaudiere](https://github.com/nrigaudiere)! - Feat/#23 Option external stylesheets

## 1.3.2

### Patch Changes

- [`7ac5aac`](https://github.com/lightpanda-io/node-packages/commit/7ac5aac13d19e495557836aada343f2e0dc20bb4) Thanks [@nrigaudiere](https://github.com/nrigaudiere)! - chore: reduce node restrictions

## 1.3.1

### Patch Changes

- [#15](https://github.com/lightpanda-io/node-packages/pull/15) [`feb331c`](https://github.com/lightpanda-io/node-packages/commit/feb331c9739abd9a1426a1d6c1ceb93f33d36d2f) Thanks [@regseb](https://github.com/regseb)! - Don't pollute the console with `"🐼 Running Lightpanda's CDP server…"` (#15)

## 1.3.0

### Minor Changes

- [#16](https://github.com/lightpanda-io/node-packages/pull/16) [`2d43701`](https://github.com/lightpanda-io/node-packages/commit/2d437016575d9322ffd58cc98d0c67a00177cee5) Thanks [@krichprollsch](https://github.com/krichprollsch)! - - prefer dash for binary options (#14)
  - --timeout is deprecated (#16)

## 1.2.0

### Minor Changes

- [#10](https://github.com/lightpanda-io/node-packages/pull/10) [`ce25927`](https://github.com/lightpanda-io/node-packages/commit/ce259272f68b60cfa3a4b63bc1d3b02e78ec545d) Thanks [@nrigaudiere](https://github.com/nrigaudiere)! - _Features_

  - Feat/#9 Fetch dump markdown

  _Chore_

  - Checksum binary
  - fix: add extension from import (#13)
  - chore: not publish index.ts (#12)

## 1.1.0

### Minor Changes

- [#6](https://github.com/lightpanda-io/node-packages/pull/6) [`f64ce54`](https://github.com/lightpanda-io/node-packages/commit/f64ce54c8bbc4b7dd11d02c727f19281af705d1c) Thanks [@nrigaudiere](https://github.com/nrigaudiere)! - _Features_

  - (#5) Add obey_robots option

  _Misc_

  - Upgrade tooling packages

## 1.0.1

### Patch Changes

- [`3059859`](https://github.com/lightpanda-io/node-packages/commit/3059859307ced46bb7868626f9644cad2444c093) Thanks [@nrigaudiere](https://github.com/nrigaudiere)! - Init package

## 1.0.0

### Major Changes

- [#1](https://github.com/lightpanda-io/node-packages/pull/1) [`c5c17b7`](https://github.com/lightpanda-io/node-packages/commit/c5c17b708e10ea1373033873cd308e6ed1e3783f) Thanks [@nrigaudiere](https://github.com/nrigaudiere)! - Initial deployment
