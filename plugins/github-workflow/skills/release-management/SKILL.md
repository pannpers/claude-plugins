---
name: release-management
description: >-
  Cut a Semantic Versioning release on GitHub: choose the bump, update version files and changelog, tag, and create the GitHub Release. Use it only when the user explicitly asks to release, tag a version or publish a package ("リリースして", "tag v2.1.0").
user-invocable: false
---

# Release

A release is hard to take back: once a tag is pushed, people and CI pipelines may already have pulled it.

1. **Use the repository's process.** Check `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md` and `RELEASING.md`. If it uses a release tool (release-please, changesets), use that tool; tagging around it leaves its state wrong.
2. **Choose the version** by Semantic Versioning from every commit since the last tag (`git describe --tags --abbrev=0`): the highest bump any commit requires. Before 1.0.0, follow the project's history for breaking changes. Never reuse or skip a number. Tell the user the version and the commits that decided it.
3. **Update the version files and `CHANGELOG.md`** where the repository has them, committed as `chore(release): vX.Y.Z`, through a PR if the branch is protected.
4. **Check what a tag or release triggers** before you push it:

   ```bash
   grep -rnE "tags:|release:|workflow_run" .github/workflows/
   ```

   Such a workflow may publish packages the moment you push, and a published version usually cannot be replaced. Tell the user what will run, and ask before pushing the tag unless they already said to publish.
5. **Tag and publish**:

   ```bash
   git tag -a vX.Y.Z -m "vX.Y.Z"
   git push origin vX.Y.Z
   gh release create vX.Y.Z --verify-tag --title "vX.Y.Z" --generate-notes   # --prerelease for a pre-release
   ```

6. **Confirm** with `gh release view vX.Y.Z`, and report the link and the status of any publish workflow it started.
