# Changelog

All notable changes to this project are documented in this file.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- `CHANGELOG.md`, `SECURITY.md`, `.gitignore` and a pre-commit configuration (gitleaks, ShellCheck, basic file checks).

### Changed

- `scrv` runs with `set -uo pipefail`: an unset variable or a failing pipeline is no longer ignored.
- The Arch Linux container image in the release workflow is pinned to a digest.
- Dependabot runs on Mondays at 06:00 Europe/Prague.

### Fixed

- CI: the package content check no longer pipes `tar` into `grep -q` (SIGPIPE under `pipefail`).

## [1.5.1] - 2026-11-25

### Added

- Arch Linux package (`.pkg.tar.zst`) next to the `.deb`.
- CI on every pull request and push to `main` (syntax check, ShellCheck, trial build of both packages) and Dependabot for GitHub Actions.

### Changed

- nfpm 2.49.0, GitHub Actions updated and pinned to commit SHAs.
- Arch package optional dependencies use Arch package names.
- README updated.

## [1.5.0] - 2026-11-07

### Added

- `.deb` package for the Icenux APT repository (nfpm), release workflow and `--version`.
- Omarchy 4 "Quattro" support (the "Stay Awake" toggle through `omarchy toggle idle`).

### Changed

- Repository links point to the Icenux organization.

## [1.5] - 2026-08-22

### Fixed

- An orphaned `systemd-inhibit` no longer keeps blocking idle after the terminal that started `scrv` is closed.

## [1.0] - 2026-08-14

### Fixed

- Hyprland/Omarchy compatibility: `hypridle` is no longer killed by unhandled signals.

### Added

- First release: toggles the screensaver and screen lock on X11 (Cinnamon, GNOME, MATE, KDE, XFCE)
  and Wayland (Hyprland, Sway, GNOME Wayland).

[Unreleased]: https://github.com/Icenux/scrv/compare/1.5.1...HEAD
[1.5.1]: https://github.com/Icenux/scrv/compare/1.5.0...1.5.1
[1.5.0]: https://github.com/Icenux/scrv/compare/v1.5...1.5.0
[1.5]: https://github.com/Icenux/scrv/compare/v1.0...v1.5
[1.0]: https://github.com/Icenux/scrv/releases/tag/v1.0
