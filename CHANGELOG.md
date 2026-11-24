# Changelog

Each section is a version of the mod, the `version` in `mod.json`. The release workflow copies the
section of a tagged version into the release notes.

## 1.0.1

Needs loader 2.35.0.

- The mod no longer calls `rq.chest.install()`, deprecated in loader 2.70.0: the first call that needs the
  game's patch places it, and raises its error there when it cannot. No change in the game.

## 1.0.0

First version.

- A red chest that explodes adds its chance to the next red chest, until one opens.
- An error when the patch cannot be placed points at `logs/rqmod.log`.
