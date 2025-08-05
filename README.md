# `dependenciesMeta.*.injected` Bug Reproduction

```bash
$ pnpm i
$ ls -li './apps/web/node_modules/@my-app' './apps/web/node_modules/@my-app/ui/src/index.ts' 'packages/ui/src/index.ts'                                                   
133183480 -rw-r--r-- 1 ... staff 30  8  5 13:10 ./apps/web/node_modules/@my-app/ui/src/index.ts
132215407 -rw-r--r-- 1 ... staff 30  8  5 13:10 packages/ui/src/index.ts

./apps/web/node_modules/@my-app:
total 0
133180380 drwxr-xr-x 3 ... staff  96  8  5 13:08 .
133178858 drwxr-xr-x 9 ... staff 288  8  5 13:11 ..
133180383 lrwxr-xr-x 1 ... staff 110  8  5 13:08 ui -> ../.pnpm/@my-app+ui@file+..+..+packages+ui_react-dom@19.1.1_react@19.1.1__react@19.1.1/node_modules/@my-app/ui
```

## Issue Description

- The `node_modules/@my-app/ui` directory is symlinked to the virtual store (`.pnpm`)
- Files in the virtual store are copied from the source code without hardlinks
