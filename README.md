# pnpm: NODE_PATH points into a non-existent directory when pnpm runs from a workspace package

Minimal reproduction for a regression introduced in **pnpm 10.8.0**.

With `preferSymlinkedExecutables: true`, pnpm exports `NODE_PATH` so that scripts can
resolve packages from the hoisted virtual store. When pnpm is invoked from inside a
workspace package (instead of the workspace root), `NODE_PATH` is built from the
package directory rather than the workspace root, so it points at a directory that
does not exist and every dependency that is only reachable through the hoisted store
fails to resolve.

## Layout

`ansi-styles` is a transitive dependency of `chalk`. pnpm places it in the hoisted
store only — it is not present in the root `node_modules`, and `packages/app` has no
`node_modules` of its own:

```
node_modules/chalk
node_modules/.pnpm/node_modules/ansi-styles   <- only copy reachable by NODE_PATH
```

## Steps

```sh
pnpm install

# from the workspace root — works
pnpm -F app node-path
pnpm -F app check

# from the package directory — fails
cd packages/app
pnpm node-path
pnpm check
```

## Result

| pnpm    | invoked from   | NODE_PATH                                       | `pnpm check` |
|---------|----------------|-------------------------------------------------|--------------|
| 10.7.1  | workspace root | `<repro>/node_modules/.pnpm/node_modules`        | exit 0       |
| 10.7.1  | `packages/app` | `<repro>/node_modules/.pnpm/node_modules`        | exit 0       |
| 10.8.0  | workspace root | `<repro>/node_modules/.pnpm/node_modules`        | exit 0       |
| 10.8.0  | `packages/app` | `<repro>/packages/app/node_modules/.pnpm/node_modules` | **exit 1** |
| 11.21.0 | `packages/app` | `<repro>/packages/app/node_modules/.pnpm/node_modules` | **exit 1** |

Bisected over all 77 published `10.x` releases: last working `10.7.1`, first broken `10.8.0`.

`.npmrc` carries `prefer-symlinked-executables=true` as well, so the reproduction also
works on pnpm versions that read settings from `.npmrc` rather than `pnpm-workspace.yaml`.
