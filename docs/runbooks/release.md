# Releasing SkillsX

1. Prepare a release PR. For a patch, run
   `npm version patch --no-git-tag-version --ignore-scripts` to update both
   manifests. Finalize [CHANGELOG.md](../../CHANGELOG.md) using the
   [changelog runbook](changelog.md).
2. Run `npm ci --ignore-scripts`, `npm run check`, and `npm pack --dry-run`.
   Review the package contents and merge the PR after CI passes.
3. With release authorization, switch to `main` and run
   `git pull --ff-only`. Confirm that HEAD is the merged release commit.
   Create and push the matching stable tag (example for `0.2.2`):

   ```sh
   git tag -a v0.2.2 -m "SkillsX v0.2.2"
   git push origin refs/tags/v0.2.2
   ```

4. Wait for the [Release workflow](https://github.com/gertyhiler/skillsx/actions/workflows/release.yml).
   It tests a single tarball, publishes it to npm through Trusted Publishing
   (OIDC), and attaches the same file to GitHub Releases.
5. Verify the version from a clean directory. Use the version being released:

   ```sh
   version=0.2.2
   npx --yes "@gertyhiler/skillsx@$version" --version
   bunx "@gertyhiler/skillsx@$version" --version
   npm view @gertyhiler/skillsx dist-tags
   ```

   Check that both launchers report the expected version and that npm's
   `latest` tag points to it. Download the GitHub release archive and the
   exact npm archive (`npm pack "@gertyhiler/skillsx@$version"`) into
   separate directories, then compare their SHA-256 digests.

## Recovery

- npm scans new releases before making them installable. If the publish step
  succeeded but installation still returns a 404, wait and retry the read-only
  verification. [npm publish-time scanning](https://github.blog/changelog/2026-07-28-npm-publish-time-malware-scanning-and-dual-use-metadata/)
- If the GitHub release step failed after npm accepted the archive, rerun
  the failed job once the exact npm version is available. The job checks the
  npm integrity before creating or resuming the GitHub release.
- If OIDC authentication fails, verify the npm Trusted Publisher configuration
  for `@gertyhiler/skillsx`: owner `gertyhiler`, repository `skillsx`,
  workflow `release.yml`, and `npm publish` permission.
- Treat a pushed release tag as immutable. Investigate integrity mismatches
  before retrying. Ship corrections to a published package under a new version.
