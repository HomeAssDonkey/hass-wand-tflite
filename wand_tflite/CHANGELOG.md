# Changelog

Newest first.

## Unreleased

- **The changelog now has a heading for version 1.0.0.** Home Assistant matches an update to the heading that is exactly its version, so the next update will show only what is new. The app itself has not changed.
  After merging: in Home Assistant, **App store → ⋮ → Check for updates**. There is no update to install.
- **Claude's rules now come from one place.** The pull request rules that were repeated in `CLAUDE.md` now live in `HomeAssDonkey/claude-repo-template` and are copied into this repo's `.claude/` folder automatically; `CLAUDE.md` just points to `.claude/shared-rules.md`. New with it: a push guard (`.claude/hooks/guard-push`) that stops Claude from pushing to `main`, force-pushing or deleting branches, and short rules on making new repos from the template and on line endings. Nothing in the project itself changed.
  After merging: nothing. Later rule changes arrive on `main` as commits named "Sync shared Claude rules"; they need no review here.
- The pull request rules in `CLAUDE.md` are now the same in all of Adam's repos: every PR aims at `main`, stays a draft until it is done and tested, and goes back to draft (with a comment saying why) before it is changed. So: merge only PRs that aren't drafts. Nothing in the project itself changed.
  After merging: nothing to do.
- **The repository moved to the `HomeAssDonkey` GitHub organisation.** Links and clone addresses in this repo now use `HomeAssDonkey/…` instead of `A7QG59F2/…`. The old addresses still redirect, so nothing breaks in the meantime.
  After merging: in Home Assistant, replace the old add-on repository address with the new `https://github.com/HomeAssDonkey/hass-wand-tflite` one (Settings → Apps → App store → ⋮ → Repositories), then reload the store.

- CLAUDE.md spells out the coworker workflow (branch + PR, Adam merges, Home Assistant changes arrive as files).
  After merging: nothing.
- No Claude Code `.claude/settings.json` in this public repo. CLAUDE.md now tells Claude to ask, in each session that needs to push, whether to add the git-push rule. Every PR now carries a changelog entry (see CLAUDE.md).
  After merging: nothing.

## 1.0.0

- First version.
