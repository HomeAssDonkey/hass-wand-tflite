# Changelog

Newest first.

## Unreleased

- **The repository moved to the `HomeAssDonkey` GitHub organisation.** Links and clone addresses in this repo now use `HomeAssDonkey/…` instead of `A7QG59F2/…`. The old addresses still redirect, so nothing breaks in the meantime.
  After merging: in Home Assistant, replace the old add-on repository address with the new `https://github.com/HomeAssDonkey/hass-wand-tflite` one (Settings → Apps → App store → ⋮ → Repositories), then reload the store.

- CLAUDE.md spells out the coworker workflow (branch + PR, Adam merges, Home Assistant changes arrive as files).
  After merging: nothing.
- No Claude Code `.claude/settings.json` in this public repo. CLAUDE.md now tells Claude to ask, in each session that needs to push, whether to add the git-push rule. Every PR now carries a changelog entry (see CLAUDE.md).
  After merging: nothing.
