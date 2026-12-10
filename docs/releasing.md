# Releasing and installing the packages

This fork, `jonking-ajar/excalidraw`, releases as a git tag plus a GitHub release with five tarballs attached. It does not publish to GitHub Packages. The packages share one semver version.

The fork has its own version line, starting at 1.0.0, under tags named `ajar-vX.Y.Z`. The parent's `vX.Y.Z` tags arrive with every sync and are never releases of this fork. The prefix is defined once, as `TAG_PREFIX` in `scripts/semver/packages.js`, and `release.yml` repeats it.

| Release tarball | Source package |
| --- | --- |
| `excalidraw-excalidraw-X.Y.Z.tgz` | `packages/excalidraw` (`@excalidraw/excalidraw`) |
| `excalidraw-common-X.Y.Z.tgz` | `packages/common` |
| `excalidraw-element-X.Y.Z.tgz` | `packages/element` |
| `excalidraw-math-X.Y.Z.tgz` | `packages/math` |
| `excalidraw-fractional-indexing-X.Y.Z.tgz` | `packages/fractional-indexing` |

## Install a release

The tarballs are public and need no token. Depend on the main one by URL, under upstream's name, so your imports stay the same:

```json
{
  "dependencies": {
    "@excalidraw/excalidraw": "https://github.com/jonking-ajar/excalidraw/releases/download/ajar-v1.0.0/excalidraw-excalidraw-1.0.0.tgz"
  }
}
```

It bundles its four siblings, so it installs alone. Use npm. Yarn 1 ignores the bundled siblings and looks for them on the public registry, where these versions do not exist.

## GitHub Packages (parent fork only)

The parent, `redaphid/excalidraw`, also publishes to GitHub Packages as `@redaphid/excalidraw` and `@redaphid/excalidraw-<id>`. This fork keeps `publish.js` and rehearses it with `--dry-run`, so it stays mergeable with the parent, but no workflow here runs it for real. The rest of this section describes the parent's packages.

GitHub Packages accepts only the owner's scope, so the published names start with `@redaphid/`. The source keeps upstream's `@excalidraw/*` names, and each published package depends on its siblings through npm aliases, for example `"@excalidraw/common": "npm:@redaphid/excalidraw-common@1.0.0"`.

### Install from GitHub Packages

GitHub Packages requires a token for every npm install, public packages included. Use a personal access token (classic) with the `read:packages` scope, or a workflow's `GITHUB_TOKEN` with `packages: read`.

1. Add an `.npmrc` next to your `package.json`:

   ```ini
   @redaphid:registry=https://npm.pkg.github.com
   //npm.pkg.github.com/:_authToken=${NODE_AUTH_TOKEN}
   ```

2. Depend on the package under upstream's name, so your imports stay the same:

   ```json
   {
     "dependencies": {
       "@excalidraw/excalidraw": "npm:@redaphid/excalidraw@^1.0.0"
     }
   }
   ```

   Alias `@excalidraw/common` or `@excalidraw/element` the same way, at the same version, if your code imports them.

3. Set `NODE_AUTH_TOKEN` and install.

Types resolve with npm and with pnpm's default layout. Under pnpm `hoist=false`, some declarations inside common and element reach types from packages they do not declare, such as `jotai`, and those turn into `any`.

## Sync from the parent

A merge from `redaphid/excalidraw` brings the parent's bump commits, which set the manifests to the parent's version. Keep this fork's version when you resolve them:

```sh
node scripts/semver/bump.js <this fork's current version>
```

`scripts/semver/next.js` enforces this. A release must be one patch, minor or major step from the last `ajar-v` tag, so a parent version left in the manifests fails CI on the sync PR and fails the release run on `master`, with the command above in the error.

## Cut a release

A release takes three steps: merge the feature, merge a bump PR, and the bump PR's merge releases. `master`'s package manifests always hold the latest release's version, and nothing but a pull request changes them.

1. **Merge the feature.** Each push to `master` runs `.github/workflows/auto-release.yml`. `scripts/semver/next.js` reads the conventional titles of the commits since the highest `ajar-vX.Y.Z` tag:

   | Titles since the last tag | Next version |
   | --- | --- |
   | any `!` after the type, or a `BREAKING CHANGE:` footer | major |
   | any `feat` | minor |
   | any `fix`, `perf` or `revert` | patch |
   | only other types, such as `chore`, `docs`, `ci`, `refactor` or `test` | none |

   When one of those calls for a version, the run succeeds with `Release pending: open a bump PR to X.Y.Z` in its summary and as a notice. It does not tag or publish anything.

2. **Merge a bump PR** at that version:

   ```sh
   node scripts/semver/bump.js 1.11.0
   ```

   Title it `chore(repo): version the packages 1.11.0`.

3. **The bump PR's merge releases.** Its run finds `master`'s manifests at a version no tag has released, and calls `.github/workflows/release.yml` for that commit. The release builds and checks the tarballs, pushes the tag on `master`'s own commit only after every check passes, then creates the GitHub release.

A merge that a tag already contains releases nothing, so a tag pushed by hand is never released twice. You may still push the tag on the bump PR's merge commit yourself:

```sh
git tag ajar-v1.11.0 && git push origin ajar-v1.11.0
```

Whichever lands first releases it. The other run finds the tag already on that commit, and carries on idempotently. A tag on any other commit stops the release with an error.

A pull request that changes the release workflows or `scripts/semver/` rehearses the release through `publish.js --dry-run`, at the version `master` holds or should get.

Both paths run `.github/workflows/release.yml`, one release at a time. It builds and packs the packages at the tag's version, refuses to continue if any package is at another version, and checks the tarballs the way a consumer uses them. `scripts/semver/typecheck-consumer.js` typechecks draw's calls against them. `scripts/semver/verify.js` installs the local tarballs into fresh projects, once from the release-asset tarballs and once from the GitHub Packages tarballs, with npm `overrides` pointing their sibling aliases at the local files instead of the registry. Nothing is fetched from GitHub Packages. There, `@excalidraw/excalidraw` has to install alone at the release version and bundle draw's calls and `index.css` with esbuild, under both the `development` and `production` conditions, every file in `themes/index.json` has to import through `./themes/*`, and common, fractional-indexing, math and element each have to load on their own in Node. It then creates a GitHub release with the five tarballs attached.

If a run fails, rerun it. It skips the packages that are already published.

To rehearse a release without publishing, run the same checks locally. CI's `pack` job runs them on every pull request.

```sh
node scripts/semver/pack.js --version=1.1.0
node scripts/semver/typecheck-consumer.js --version=1.1.0
node scripts/semver/verify.js --version=1.1.0
node scripts/semver/publish.js --version=1.1.0 --dry-run
```

The packages take the repository's public visibility. A tag that is not on `master` fails before anything is built, and a rerun replaces a draft release that a failed run left behind.

The release tarballs install from their URL with no token:

```json
"@excalidraw/excalidraw": "https://github.com/jonking-ajar/excalidraw/releases/download/ajar-v1.0.0/excalidraw-excalidraw-1.0.0.tgz"
```
