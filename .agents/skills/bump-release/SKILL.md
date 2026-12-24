---
name: bump-release
description: Bumps the version, runs the tests, commits and pushes to the default branch, and publishes a GitHub release with make release. Use when asked to bump the version, cut or publish a release, or /bump-release.
---

# Bump and release

`make bump-release` does the whole release through `scripts/bump-release.sh`. The user asking for a release is the go-ahead for its commit and push to the default branch.

1. **Pick the bump.** Patch unless the user names `minor`, `major` or a version.
2. **Check what `make release` needs.** Read the `release` target and its dependencies in the `Makefile`. If it builds or pushes a Docker image, `docker info` must succeed and `docker login` must be done; the script checks only for `gox`, `github-release` and `GITHUB_TOKEN`. Done when every dependency is accounted for.
3. **Release.** Run it in the background, since the builds are slow:

   ```bash
   make bump-release              # patch
   make bump-release BUMP=minor   # or major, or v1.2.3
   make bump-release DRY_RUN=1    # checks and tests only, on any branch
   ```

   Done when it prints `Released <version>`. The script refuses a dirty tree, any branch but the default one, and failing tests; report the refusal and let the user decide.
4. **Verify.** `gh release view <version>` lists the archives. If `.github/workflows/` has workflows that run on a release, wait for them too. Done when each has finished, with its result reported.

**If `make release` fails**, the version commit is already pushed. Fix the cause and run `make release` alone; `make bump-release` again would skip a version.
