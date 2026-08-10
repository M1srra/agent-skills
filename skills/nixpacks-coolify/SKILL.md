---
name: nixpacks-coolify
description: Build, configure, and debug Coolify deployments that use the Nixpacks build pack. Covers nixpacks.toml phases and merge semantics (the "..." array-extension syntax vs. override), Node/pnpm version detection, nixpkgs archive pinning, reproducing build plans locally with the nixpacks CLI, and fixing common build failures such as exit 127 (missing binaries like pnpm). Use when editing nixpacks.toml, troubleshooting Coolify/Nixpacks deploys, or adding system packages (ffmpeg, etc.) to a Nixpacks build.
---

# Nixpacks on Coolify

Coolify's default build pack for git-based apps. Nixpacks inspects the repo, generates a build plan, renders a Dockerfile, and builds a Docker image from it.

**When to use:** editing `nixpacks.toml`, adding system packages to a deploy, pinning Node/pnpm versions, or debugging a failed Coolify build.

**When NOT to use:** Dockerfile or Docker Compose build packs (none of this applies), or runtime app bugs after a successful deploy.

## How it works

```text
git push → Coolify webhook → nixpacks plan (providers detect stack)
         → merge: provider plan + nixpacks.toml + env vars + CLI flags
         → generated Dockerfile (visible in the Coolify deploy log)
         → docker build → container start
```

In the Coolify deploy log, the generated Dockerfile is printed with line numbers and the failing instruction is marked with `>>>`. Read that first — it tells you exactly which phase and command failed.

## Merge semantics (the #1 prod-breaker)

Configuration priority, lowest to highest: **Provider < File (`nixpacks.toml`) < Environment < CLI**.

By default, a non-null value at a higher priority **overrides** the lower one — including arrays. Declaring `nixPkgs` in `nixpacks.toml` **replaces** the provider-detected package list (Node, pnpm, openssl, …); it does not append.

Use the `"..."` hole syntax to **extend** instead of replace:

```toml
[phases.setup]
nixPkgs = ["...", "ffmpeg"]   # provider packages + ffmpeg
```

Without `"..."`, this is the classic failure:

```text
RUN ... pnpm install --frozen-lockfile
ERROR: ... exit code: 127    # pnpm: command not found — the toolchain was replaced
```

**Exit 127 in a Nixpacks build almost always means "the command isn't in the nix environment" — check for a `nixPkgs` array missing `"..."` before anything else.**

## nixpacks.toml reference

```toml
[env]                          # build-time env vars (also readable as NIXPACKS_* during detection)
NIXPACKS_NODE_VERSION = "22"

[phases.setup]                 # install the toolchain
nixPkgs = ["...", "ffmpeg"]    # nix packages (search.nixos.org)
nixLibs = ["gcc-unwrapped"]    # exposed via LD_LIBRARY_PATH
aptPkgs = ["wget"]             # installed with apt-get on the base image
nixpkgsArchive = "<commit>"    # pin the nixpkgs snapshot (fixes "package too old/new")
nixOverlays = ["https://..."]  # alternate package sources

[phases.install]               # dependency install
cmds = ["pnpm install --frozen-lockfile"]
cacheDirectories = ["node_modules/.cache"]
onlyIncludeFiles = ["package.json", "pnpm-lock.yaml"]

[phases.build]                 # compile
cmds = ["prisma generate", "pnpm run build"]
dependsOn = ["install"]

[start]
cmd = "pnpm run start"
runImage = "debian:bullseye-slim"   # optional smaller runtime image
onlyIncludeFiles = ["./dist"]        # required when using runImage
```

Every phase also supports `paths` (extra PATH entries). Coolify's UI command overrides (install/build/start) require a `nixpacks.toml` to exist in the repo to take effect.

## Node.js / package manager detection

- Provider reads `package.json` (`engines`, `packageManager`), the lockfile, and `NIXPACKS_NODE_VERSION`.
- pnpm is installed as a nix package derived from the lockfile version (lockfile v9 → `pnpm-9_x`), not necessarily the version in `packageManager`.
- The nixpkgs archive pinned by each nixpacks release determines available package names — the same `NIXPACKS_NODE_VERSION=22` can map to different `nodejs_XX` attributes across nixpacks versions. If the detected Node is wrong, pin `nixpkgsArchive` (see Coolify's Node.js Versioning guide) instead of guessing package names.

## Debugging playbook

1. **Read the generated Dockerfile** in the Coolify log; the `>>>` marker is the failing instruction.
2. **Reproduce the plan locally** (no Docker needed):

   ```bash
   curl -sL https://github.com/railwayapp/nixpacks/releases/latest/download/nixpacks-v1.41.0-x86_64-unknown-linux-musl.tar.gz | tar xz
   ./nixpacks plan .            # merged build plan as JSON
   ./nixpacks build . --out .   # renders the full Dockerfile without building
   ```

   Inspect `phases.setup.nixPkgs` first: if your toolchain (nodejs/pnpm/openssl) is missing, an override happened. Diff the plan with and without your `nixpacks.toml` change. Remember `NIXPACKS_*` env vars affect detection — pass them explicitly when reproducing (`NIXPACKS_NODE_VERSION=22 ./nixpacks plan .`).
3. **Common failures:**
   - `exit 127` → binary missing from nix env → missing `"..."` in `nixPkgs` (see above).
   - `next/font/google` module-not-found → network flake fetching fonts; retry the deploy.
   - postinstall download failures (e.g. `ffmpeg-static` fetching binaries) → prefer providing the tool via nix and treating the npm package as a fallback, or allowlist the build script (`allowBuilds` in pnpm-workspace.yaml for pnpm v10+).
   - "package too old" → set `nixpkgsArchive` to a newer nixpkgs commit.
4. Never iterate by trial-and-error deploys against prod — iterate on the local plan until `nixPkgs` and phase commands are right, then deploy once.

## Recipe: add a system binary (e.g. ffmpeg) safely

```toml
[phases.setup]
nixPkgs = ["...", "ffmpeg"]
```

Then verify locally before deploying:

```bash
./nixpacks plan . | jq '.phases.setup.nixPkgs'
# must contain the provider toolchain AND ffmpeg, e.g.:
# ["nodejs_24", "pnpm-9_x", "openssl", "ffmpeg"]
```

If the app also has an npm-bundled fallback (e.g. `ffmpeg-static`), keep both: the nix package guarantees the tool in prod, the npm package covers local dev.

## References

- Coolify Nixpacks docs: https://coolify.io/docs/applications/build-packs/nixpacks
- Coolify Node.js version pinning: https://coolify.io/docs/applications/build-packs/nixpacks/node-versioning
- Nixpacks config file reference: https://nixpacks.com/docs/configuration/file
- Nixpacks env vars: https://nixpacks.com/docs/configuration/environment
- Nix package search: https://search.nixos.org/packages
