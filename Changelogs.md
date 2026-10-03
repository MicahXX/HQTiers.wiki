## [4.0] — October 3, 2026

### Added

* Individual **Left/Right positioning** for each nametag element (default: left).
* Settings to remove **icon spacing** and the **separator beside the player name**.
* Fully working **global leaderboard** with placements, points, pagination, search, and refresh.
* Live nametag preview displaying **your Minecraft username**.

### Improved

* Redesigned the nametag settings screen with clearer controls and support for smaller GUI sizes.
* Updated dependencies for each supported Minecraft version.

### Changed

* Global nametags now show your **global placement**.
* Players who haven't played ranked no longer display a global nametag.
* Replaced the nonfunctional streak column with **win rate**.
* Global leaderboard profiles now open the player overview.

### Fixed

* Incorrect TR values and rating-history labels.
* Highest-tier selection.
* Dangling separators, doubled spaces, and duplicate nametag decorations.
* Duplicate history requests and outdated search/history results appearing after switching selections.
* Minecraft version compatibility requirements.

---

## [3.3] — August 29, 2026

### Added

* Ability to see actual TR in nametag (default: off)

### Fixed
* Wording issues
* some other small bugs

---

## [3.2] — August 17, 2026

### Added

* 2 new keybinds
* nametag off/on default:on
* tab list off/on default:off

---

## [3.1] — August 17, 2026

### Changed

* Changed how we got the data from the api so we get the tier and elo from one place (/leaderboard/{ladder})

### Fixed
* Fixed issues cuz of the new api changes.

---

## [3.0] — August 17, 2026

### Changed

* Changed nethop into nethpot.
* Changed a few parts of the code.

---

## [2.9] — August 16, 2026

### Changed

* Updated rendering.

### Improved

* Improved general performance.

### Fixed

* Fixed performance with Lunar.

---

## [2.8] — August 14, 2026

### Changed

* Refactored the entire codebase.

### Improved

* Improved performance.

### Fixed

* Fixed some stuff with the LB and PlayerStatsScreen.

---

## [2.7] — August 11, 2026

### Changed

* tablist off by default

---

## [2.6] — August 11, 2026

### Added

* Added support for displaying the **selected ladder** when no player stats are available.
* Falls back to the **highest ladder** when no ladder is explicitly selected.

---

## [2.5] — August 10, 2026

### Added

* Made the **best ladder** the default ladder.
* Added client-specific rendering systems for improved compatibility.

### Fixed

* Fixed **Lunar nametag** rendering.

---

## [2.4] — August 9, 2026

### Fixed

* Fixed **CART stats** not appearing correctly.

### Changed

* Cleaned up and refactored the codebase.

---

## [2.3] — August 6, 2026

### Added

* Switched to the **new API**.
* Added improved **global support**.
* Improved `HqTiersPlayerStatsScreen`.
* Added a keybind for switching modes back.

### Changed

* Updated the rank/stat system to work with the new API.

---

## [2.1] — August 5, 2026

### Added

* Added new icons.
* Added a keybind for switching forward.
* Added a setting to hide **unranked** players.

### Improved

* Improved the appearance of the **player stats** and **leaderboard** screens.
* Improved stat updating behavior.

### Fixed

* Various fixes and improvements to the stats and leaderboard systems.

---

## July 29, 2026

### Changed

* Migrated away from **Yarn mappings**.
* Removed the remaining Yarn mapping references.

---

## July 28, 2026

### Added

* Added `/hqtiers stats <ign>` command.
* Added improved rendering.

### Changed

* Changed all **SR** references to **TR**.
* Fixed missing files.

---

## July 27, 2026

### Changed

* Various internal changes and improvements.

---

## July 23, 2026

### Fixed

* Fixed separator rendering.

### Changed

* Updated various systems to account for API changes.
* Made additional adjustments to API integration.

---

## July 20, 2026

### Changed

* Made changes to the rank system in preparation for **Ranked** and additional game modes.
* Adjusted the system to better support future gamemodes.

---

## July 10, 2026

### Added / Improved

* Got the mod into a stable, working state.
* Added various features and improvements.

### Fixed

* Fixed multiple issues affecting the mod.
* Made several additional fixes and adjustments.

