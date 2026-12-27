# Package Displacer with Djinn

The package contains the design specification, native library, Rust bindings and
TypeScript controls, leaving showcases out of the archive.

Use Git, Python 3.9 or later and an x86-64 Linux host. From the project root,
fetch the [pinned Execute kit](https://github.com/exec-software/exec/tree/54c51426e142d6ed16c78431bb234ad0d2e1320d)
once into the user cache. For offline use, set `DJINN_KIT` to the absolute path
of a clean checkout at that revision and skip setup.

```sh
sh scripts/djinn.sh setup
sh scripts/djinn.sh inspect
sh scripts/djinn.sh check
sh scripts/djinn.sh package
```

The launcher verifies the kit before each action. Inspection and validation
scan the checkout. Packaging compares selected files with the Git index,
so stage intentional changes to those files first. Review the selection in
[`djinn.displacer.nildata`](../djinn.displacer.nildata). No application code runs during these steps.

Find the local archive at
`.execute/djinn-void/packages/displacer-v70.tar.gz`.
Its top directory is `displacer-v70/`. The command does not publish a release.

## Run project checks

Run these actions separately after provisioning the project dependencies.

- `sh scripts/djinn.sh build` runs `npm --prefix lib/libdisplacer-ts run build`.
- `sh scripts/djinn.sh test` runs `npm --prefix lib/libdisplacer-ts run test:editors`.

## Before distribution

Run native widget tests separately and check the Rust bindings against the same
native sources.

See the [packaging decision](adr/0001-djinn-source-package.md).
