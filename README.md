# typescript-template

A TypeScript monorepo template on Bun 1.5.0. Bun installs, runs, tests, type
checks, lints, formats, and publishes. tsdown builds the packages, knip and
jscpd look for dead and copied code, lefthook runs the Git hooks, and mise pins
the toolchain.

## Getting started

Create a repository from this template and clone it. Install
[mise](https://mise.jdx.dev) and
[activate it in your shell](https://mise.jdx.dev/getting-started.html), so that
`bun` and `lefthook` below are the pinned versions. Without activation, put
`mise exec --` before each command.

```sh
mise trust
mise install --locked
bun install
bun run setup      # prompts for your package scope, e.g. @myscope
bun install        # relink workspace packages under the new scope
lefthook install   # turn on the Git hooks
bun run check
bun run test
bun run build
```

`setup` replaces the `@template` scope across every manifest and source file. It
does not rewrite `bun.lock` or the links already in `node_modules`, so `check`
and `test` cannot resolve the renamed packages until `bun install` runs again.
It does not touch the root `package.json` `name` or this README. Update those by
hand, and replace or delete `LICENSE`, which covers the template rather than
whatever you build from it.

## Commands

These are Bun's own, with nothing to install:

| Command             | Does                                                   |
| ------------------- | ------------------------------------------------------ |
| `bun install`       | install dependencies from `bun.lock`                   |
| `bun lint`          | lint, with the rules that need types; `--fix` fixes    |
| `bun fmt`           | format in place; `--check` only reports                |
| `bun run typecheck` | `bun check` across all projects                        |
| `bun run test`      | `bun test`, resolving sibling packages from source     |
| `bun run check`     | typecheck, lint, and format check                      |
| `bun run release`   | build, `bun publish --recursive`, then tag the release |

`bun check` and `bun run check` both run the `check` script. The type checker
alone is `bun run typecheck`.

These come from other tools:

| Command             | Does                                            |
| ------------------- | ----------------------------------------------- |
| `bun run build`     | build every package with tsdown                 |
| `bun run knip`      | find unused files, exports, and dependencies    |
| `bun run jscpd`     | find copied code                                |
| `bun run changeset` | record a release note                           |
| `bun run version`   | turn release notes into versions and changelogs |

Lint and format settings are in `bunfig.toml`.

## Git hooks

Bun does not install Git hooks, so lefthook does. Before a commit it type
checks, and lints and formats the staged files, staging what it fixed. Before a
push it runs `check`, `test`, `knip`, and `jscpd` on the whole tree.

The push hook checks the files in your working tree, not the commits being sent,
so a broken commit can still get through. CI checks the pushed commit, on pull
requests and on `main`.

## Layout

```
apps/       private applications
packages/   publishable libraries
```

Packages build with tsdown into `dist/`, unbundled, as ESM and CJS with matching
declarations. `bun build --library` writes one module format per build and
bundles each entry point into one file, so it does not replace tsdown here.

`isolatedDeclarations` is on, so exported symbols need explicit type
annotations. That is what lets tsdown generate declarations through oxc rather
than the TypeScript compiler.

## Adding a package

Copy a directory under `packages/`, then:

1. Change `name` in its `package.json`.
2. Keep the `<scope>/source` condition first in its `exports`, pointing at
   `./src/index.ts`. Typechecking resolves sibling packages from source through
   that condition, so `check` works before anything is built. Bun does not read
   `customConditions` from `tsconfig` at runtime, so `test` and `start` pass the
   same condition with `--conditions`.
3. Add it to `references` in the root `tsconfig.json`, and in the `tsconfig.json`
   of any package that imports it.
4. Run `bun install`.

There is no central path map to update.

## Publishing

Record a change with `bun run changeset`, apply the versions with
`bun run version`, commit, then run `bun run release`. It publishes each package
whose version is not on the registry yet, skips private ones, and creates the
Git tags, which you push with `git push --follow-tags`. npm keeps a scoped
package restricted unless its `package.json` has
`"publishConfig": { "access": "public" }`.

To see what a package would contain, build it and run `bun pm pack --dry-run` in
its directory; `bun publish --dry-run` needs an npm login.

## Toolchain

`mise.toml` and `mise.lock` pin Bun along with Tilt, lefthook, jq, ripgrep, and
uutils coreutils, with a checksum for each platform's download. CI installs the
same lockfile through `jdx/mise-action`. Instead of activating mise, you can
review `.envrc` and run `direnv allow`; that also loads the optional `.env`,
`.env.local`, and `.envrc.private` files. On Linux, mise sets
`PLAYWRIGHT_SKIP_VALIDATE_HOST_REQUIREMENTS=true`. uutils ships one multicall
binary, so run its utilities as `coreutils <utility>`, for example
`coreutils sort`; plain `sort` stays the system one.

The weekly dependency workflow bumps the mise pins and `mise.lock` except Bun
and uutils coreutils, and runs on macOS so a pin without macOS builds fails
before it lands. Change Bun in `mise.toml`, `engines.bun`, and `@types/bun`
together, then run `mise lock` and `bun install`. coreutils stays on 0.12.0
because 0.13.0 ships no macOS builds.
