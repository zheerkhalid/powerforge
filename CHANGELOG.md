# Changelog

What changed in each version of PowerForge, in plain words.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow [Semantic Versioning](https://semver.org/).

## [1.1.0] - 2026-12-23

### Added

- **Auto switch by battery level.** A new kind of rule: use a plan while the PC runs on battery and the charge is at or below a level you choose, for example Power saver from 30 %. Your own plan comes back when you plug in.
- **Keep awake can stop when the battery gets low.** Switch it on on the Keep awake page and choose the level, so that a forgotten session cannot run the battery flat. It is off by default.

### Fixed

- Closing the window left an empty, frozen window that Windows called "Not responding" while PowerForge went on in the notification area.
- When the PC was shut down while a rule was active, the rule's plan stayed and the next start took it for your own plan. PowerForge now goes back to your plan first. The same happens when you remove the last rule.
- A rule whose plan change failed was not tried again.
- A battery that did not report its charge was shown as 0 % and could set off the low battery reminder.
- Keep awake "while a download or file copy is busy" with a threshold of zero never ended.
- Damaged settings and battery history files were silently replaced by empty ones. They are now kept as `settings.damaged.json` and `history.damaged.json`, the last good copy is used, and PowerForge tells you.
- After a battery was replaced, the wear per year was worked out across the old and the new one.
- "Until a set time" was an hour off on the days the clocks change.
- Wake timer times were not understood on PCs that show the month first or use AM and PM.
- The Sleep and wake page could show a spinner for ever when Windows refused an answer. It now says what went wrong, or that administrator rights are needed, and a setting that Windows refused to change is no longer reported as changed.
- Typing a processor limit applied the change after every digit, and dragging the number did nothing.
- The plan list did not notice a plan that was switched elsewhere.
- When another program already uses the Keep awake hotkey, PowerForge now says so.
- A plan with an "&" in its name was shown wrongly in the tray menu, and Enter did not work when naming a plan.

## [1.0.1] - 2026-12-19

### Changed

- Updated dependencies: security fixes (serde_json, url) and replacements for yanked crate versions (serde, pin-project-lite, owned_ttf_parser). PowerForge works exactly as before.

## [1.0.0] - 2026-11-24

First release.
