# AGENTS.md

## Releasing

Consumers pin the Action at the major tag (`uses: CameronBrooks11/just-the-docs-template-openscad@v2`), so a release is only live once `v2` moves.

1. Merge what goes in, then wait for the Engine, Docs site and CodeQL runs on main's head commit to pass.
2. Create the release on that commit. Tags are lightweight `vX.Y.Z`, made by `gh release create vX.Y.Z --target <sha> --title vX.Y.Z --notes-file <notes> --latest`.
3. Write the notes as one bullet per change, bold summary first with the PR number, then what was wrong and what it does now. End with a "What changes on the live sites:" line.
4. Move the major tag to the same commit: `git fetch origin --tags`, `git tag -f v2 <sha>`, `git push --force origin refs/tags/v2`. Check with `git ls-remote --tags origin v2 vX.Y.Z` that both name the commit.

A breaking change starts a new major tag (`v3`) and changes the `uses:` line in `README.md`; the old major tag stays at its last release, as `v1` stays at `v1.7.1`.
