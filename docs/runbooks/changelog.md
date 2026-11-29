# Updating the changelog

1. For a change that affects users, add a short bullet under `## Unreleased`
   in [CHANGELOG.md](../../CHANGELOG.md). Cover CLI and library behavior,
   compatibility, installation, and documentation that helps users adopt
   SkillsX. Add an entry for internal work only when it changes something a
   user or maintainer needs to know.
2. Check the diff, tests, and relevant contract before describing behavior.
   State what users can do, what changed, or what action they need to take.
   Keep PR titles and CI details out of the entry. Keep prior releases intact.
3. Before an authorized release, compare the previous release tag with the
   release branch. Fill gaps, combine overlapping entries, replace
   `Unreleased` with the new version, and link it to the GitHub comparison
   with the previous tag.

Use concise English. Add upgrade steps when an existing installation or
integration needs to take action.
