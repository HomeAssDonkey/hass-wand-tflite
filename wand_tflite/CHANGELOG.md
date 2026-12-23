# Changelog

Newest first.

## Unreleased

- The pull request rules in `CLAUDE.md` are now the same in all of Adam's repos: every PR aims at `main`, stays a draft until it is done and tested, and goes back to draft (with a comment saying why) before it is changed. So: merge only PRs that aren't drafts. Nothing in the project itself changed.
  After merging: nothing to do.
- **The repository moved to the `HomeAssDonkey` GitHub organisation.** Links and clone addresses in this repo now use `HomeAssDonkey/…` instead of `A7QG59F2/…`. The old addresses still redirect, so nothing breaks in the meantime.
  After merging: in Home Assistant, replace the old add-on repository address with the new `https://github.com/HomeAssDonkey/hass-wand-tflite` one (Settings → Apps → App store → ⋮ → Repositories), then reload the store.

- CLAUDE.md spells out the coworker workflow (branch + PR, Adam merges, Home Assistant changes arrive as files).
  After merging: nothing.
- No Claude Code `.claude/settings.json` in this public repo. CLAUDE.md now tells Claude to ask, in each session that needs to push, whether to add the git-push rule. Every PR now carries a changelog entry (see CLAUDE.md).
  After merging: nothing.
