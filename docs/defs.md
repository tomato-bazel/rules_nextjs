<!-- Generated with Stardoc: http://skydoc.bazel.build -->

User-facing rules for rules_nextjs.

Exports `next_build`, which runs `next build` as a Bazel action with
the workspace's deps as inputs and `.next/` as the declared output.
Forces hermeticity-relevant Next.js env vars
(`NEXT_TELEMETRY_DISABLED=1`, `NEXT_PRIVATE_STANDALONE=1`,
`NODE_ENV=production`) so the build itself doesn't drift.

Targets returning `NextBuildInfo` expose the `.next` tree
programmatically so future rules (deploy targets, doc-site
extractors, `oci_image` wrappers) can consume builds without
re-running `next build`.

## Two-action design

`next_build` expands into two actions:

  1. **Stage** (`copy_to_directory_bin_action` from aspect_bazel_lib):
     materializes `srcs` + `data` into a TreeArtifact of *real files*
     (not symlinks).
  2. **NextBuild** (run_shell): copies the staged tree into a
     writable working dir, links node_modules in from
     aspect_rules_js's content store, rewrites the app's tsconfig
     (absolute extends + cleared paths), wraps next.config to inject
     `webpack.resolve.extensionAlias`, then runs `next build`.

The stage action exists because Bazel's sandbox materializes inputs
as symlink chains back to the workspace source. Webpack with its
default `resolve.symlinks: true` realpaths each src and walks parent
dirs for `node_modules` from the *realpath'd* (workspace) location,
finding the user's pnpm-managed source tree and pulling source `.ts`
packages whose compiled `.js` siblings only exist in bazel-out.
Staging as real files keeps webpack's realpath inside the sandbox so
transitive resolution walks aspect_rules_js's content-store layout
(which has compiled `.js`).

## Bundler: webpack (not Turbopack)

Next 16 defaults to Turbopack, but Turbopack rejects symlinks whose
canonical targets fall outside its configured project root with
`Invalid symlink` / `Symlink ... points out of the filesystem root`.
That's the exact topology aspect_rules_js produces (every npm package
under `<app>/node_modules/<pkg>` is a symlink to a sibling
content-addressed store at `bazel-out/.../bin/node_modules/.aspect_rules_js/`)
and that Bazel's per-action sandbox produces (output files symlink
back to a master output base outside the sandbox root).

We pass `--webpack` to force the webpack pipeline. Webpack tolerates
arbitrary symlink topologies — it just follows them transparently via
`open(2)`. The trade-off is a slower build vs. Turbopack, but the
build actually succeeds.

A patched Turbopack that tolerates out-of-root symlinks is in
development at fastverk/next.js (branch `fastverk/symlink-outside-root`).
Once that lands upstream, this rule can drop `--webpack`.

<a id="next_build"></a>

## next_build

<pre>
load("@rules_nextjs//next:defs.bzl", "next_build")

next_build(<a href="#next_build-name">name</a>, <a href="#next_build-deps">deps</a>, <a href="#next_build-srcs">srcs</a>, <a href="#next_build-data">data</a>, <a href="#next_build-app_dir">app_dir</a>, <a href="#next_build-bundler">bundler</a>, <a href="#next_build-next_bin">next_bin</a>, <a href="#next_build-node_options">node_options</a>, <a href="#next_build-output">output</a>)
</pre>

Run `next build` hermetically and emit the `.next` tree as a Bazel-output directory.

**ATTRIBUTES**


| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| <a id="next_build-name"></a>name |  A unique name for this target.   | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required |  |
| <a id="next_build-deps"></a>deps |  `ts_project` / npm link targets the app imports. Brought into runfiles for the build action.   | <a href="https://bazel.build/concepts/labels">List of labels</a> | optional |  `[]`  |
| <a id="next_build-srcs"></a>srcs |  Application source files + public/ assets + `next.config.mjs` + `instrumentation.*`.   | <a href="https://bazel.build/concepts/labels">List of labels</a> | required |  |
| <a id="next_build-data"></a>data |  Additional inputs that should land in the working tree before `next build` runs (e.g. migrations.zip -> public/).   | <a href="https://bazel.build/concepts/labels">List of labels</a> | optional |  `[]`  |
| <a id="next_build-app_dir"></a>app_dir |  Package-relative app root. Defaults to the package containing the rule.   | String | optional |  `""`  |
| <a id="next_build-bundler"></a>bundler |  Which Next.js bundler to run. Default `webpack` (the Next 16 default is Turbopack, but most workspaces hit issues with Turbopack against aspect_rules_js's content-store symlink topology + `jsx: preserve` compiled output). Set to `turbopack` if (a) your `@next/swc-<triple>` includes the fastverk fork's `LinkType::OUTSIDE_ROOT` fix and (b) your ts_project rules emit `.js` not `.jsx` (i.e. JSX is compiled, not preserved).   | String | optional |  `"webpack"`  |
| <a id="next_build-next_bin"></a>next_bin |  `js_binary`-compatible target for the Next CLI. Generate one via `bin.next_binary(name = "next_cli")` loaded from `@npm//<app-pkg>:next/package_json.bzl` (aspect_rules_js auto-emits a binary generator for any npm package with a `bin` field), then pass `:next_cli`.   | <a href="https://bazel.build/concepts/labels">Label</a> | required |  |
| <a id="next_build-node_options"></a>node_options |  Passed as NODE_OPTIONS to the `next build` node process. Defaults to a 4GB V8 heap — Next's webpack build OOMs at Node's ~2GB default on large apps. Scoped to this action so it doesn't churn the global action-cache key. Set to a larger ceiling on roomier runners, or "" to use Node's default.   | String | optional |  `"--max-old-space-size=4096"`  |
| <a id="next_build-output"></a>output |  The Next.js build output mode, surfaced on `NextBuildInfo` and used to gate downstream rules. `standalone` (default) forces `NEXT_PRIVATE_STANDALONE=1` so the build emits a self-contained `.next/standalone` server tree — the only mode `next_standalone` (runnable binary + OCI bundle) accepts. `static` (`output: 'export'`), `vercel`, and `default` skip that env and produce no runnable server; set the matching `output:` in your `next.config` for those.   | String | optional |  `"standalone"`  |


<a id="next_dev"></a>

## next_dev

<pre>
load("@rules_nextjs//next:defs.bzl", "next_dev")

next_dev(<a href="#next_dev-name">name</a>, <a href="#next_dev-app_dir">app_dir</a>, <a href="#next_dev-next_bin">next_bin</a>)
</pre>

`bazel run`-launched Next.js dev server. Runs `next dev` in the workspace tree against pnpm-managed node_modules.

**ATTRIBUTES**


| Name  | Description | Type | Mandatory | Default |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| <a id="next_dev-name"></a>name |  A unique name for this target.   | <a href="https://bazel.build/concepts/labels#target-names">Name</a> | required |  |
| <a id="next_dev-app_dir"></a>app_dir |  Package-relative app root. Defaults to the package containing the rule.   | String | optional |  `""`  |
| <a id="next_dev-next_bin"></a>next_bin |  `js_binary` target for the Next CLI — used only to borrow its runfiles' hermetic Node toolchain. The Next CLI itself is loaded from the workspace's pnpm-managed `node_modules/next` so dev-mode module resolution matches `pnpm dev`.   | <a href="https://bazel.build/concepts/labels">Label</a> | required |  |


<a id="NextBuildInfo"></a>

## NextBuildInfo

<pre>
load("@rules_nextjs//next:defs.bzl", "NextBuildInfo")

NextBuildInfo(<a href="#NextBuildInfo-tree">tree</a>, <a href="#NextBuildInfo-output">output</a>, <a href="#NextBuildInfo-app_dir">app_dir</a>)
</pre>

A `next build` output tree.

**FIELDS**

| Name  | Description |
| :------------- | :------------- |
| <a id="NextBuildInfo-tree"></a>tree |  Directory: the .next output (standalone + static).    |
| <a id="NextBuildInfo-output"></a>output |  Build output mode this tree was produced with (`standalone` / `static` / `vercel` / `default`). Only `standalone` trees carry a self-contained `server.js` that `next_standalone` can turn into a runnable binary + OCI bundle.    |
| <a id="NextBuildInfo-app_dir"></a>app_dir |  Package-relative app root the build ran from (`""` when the app is the repo root). Consumers use it to locate the nested `standalone/<app_dir>/server.js` entry.    |


<a id="NextStandaloneInfo"></a>

## NextStandaloneInfo

<pre>
load("@rules_nextjs//next:defs.bzl", "NextStandaloneInfo")

NextStandaloneInfo(<a href="#NextStandaloneInfo-bundle">bundle</a>, <a href="#NextStandaloneInfo-entry">entry</a>, <a href="#NextStandaloneInfo-app_dir">app_dir</a>)
</pre>

A deployable Next.js `output: 'standalone'` bundle: the standalone server tree at the bundle root with `.next/static` re-stitched alongside it, ready for `pkg_tar`/`oci_image` or `bazel run`.

**FIELDS**

| Name  | Description |
| :------------- | :------------- |
| <a id="NextStandaloneInfo-bundle"></a>bundle |  Directory: the assembled run tree. `pkg_tar(srcs=[<target>.bundle], package_dir="/app")` lands it at `/app`.    |
| <a id="NextStandaloneInfo-entry"></a>entry |  Bundle-root-relative path of the deterministic entry shim (see `NEXT_STANDALONE_ENTRY`). Use as the `oci_image` `cmd` (e.g. `cmd = ["__next_standalone_server.cjs"]`).    |
| <a id="NextStandaloneInfo-app_dir"></a>app_dir |  Package-relative app root the build ran from (informational; the real `server.js` nesting is discovered by the entry shim).    |


<a id="next_standalone"></a>

## next_standalone

<pre>
load("@rules_nextjs//next:defs.bzl", "next_standalone")

next_standalone(<a href="#next_standalone-name">name</a>, <a href="#next_standalone-build">build</a>, <a href="#next_standalone-next_bin">next_bin</a>, <a href="#next_standalone-visibility">visibility</a>, <a href="#next_standalone-tags">tags</a>)
</pre>

Deployable bundle + runnable server for a standalone `next_build`.

Emits two targets:
  * `<name>.bundle` — the assembled run tree (TreeArtifact). Feed it to
    `pkg_tar(srcs = [":<name>.bundle"], package_dir = "/app")` for an
    `oci_image`, or any consumer that wants a ready-to-serve Next.js tree.
  * `<name>` — a `bazel run`-able launcher that serves the bundle with the
    hermetic Node (honors `PORT` / `HOSTNAME`).

Fails at analysis if `build` was not produced with `output = "standalone"`.


**PARAMETERS**


| Name  | Description | Default Value |
| :------------- | :------------- | :------------- |
| <a id="next_standalone-name"></a>name |  target name; the runnable. The bundle is `<name>.bundle`.   |  none |
| <a id="next_standalone-build"></a>build |  a `next_build` target (must be `output = "standalone"`).   |  none |
| <a id="next_standalone-next_bin"></a>next_bin |  the `js_binary` Next CLI target (borrowed for hermetic Node).   |  none |
| <a id="next_standalone-visibility"></a>visibility |  standard Bazel visibility, applied to both targets.   |  `None` |
| <a id="next_standalone-tags"></a>tags |  standard Bazel tags, applied to both targets.   |  `None` |


