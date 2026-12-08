# Changelog
All notable changes to this project are documented in this file.

## [2.1.7] - 2026-12-08

### Bugfix

Improved loop-device management: Loop devices are now reliably detached after image creation, including in case of errors or cancellation.


## [2.1.5] - 2026-09-27

### Bugfix
 Temporarily stop udiskie during all critical image-processing operations to prevent automatic mounting of image partitions,
 unnecessary password prompts, and issues on systems where udiskie is installed. udiskie is disabled only for the critical section
 and reliably restarted afterward, including when an error occurs.



## [2.1.4] - 2026-09-21

### Bugfix

* During the clone process, target partitions are unmounted and removed from the partition table to prevent them from being automatically mounted again.
' Temporarily stop udiskie during critical image-processing operations to prevent automatic mounting of image partitions, unnecessary password prompts, and issues on systems where udiskie is installed. udiskie is disabled only for the critical section and reliably restarted afterward, including when an error occurs.


## [2.1.3] - 2026-09-13

### Bugfix

* Eliminated HTTP 404 errors during automatic updates
* Latest GitHub release is detected automatically
* Download URL is generated automatically from the detected release tag
* No manual version update in the updater is required


## [2.1.1] - 2026-09-13

### Bugfix

* Removed disabling of automount (udiskie).
* During the restore process, target partitions are unmounted and removed from the partition table to prevent them from being automatically mounted again.
* Restore did not confirm completion when no SSID was entered.



## [2.1.0] – 2026-08-21

### New features

- Added intelligent cloning. Existing additional partitions are overwritten only after user confirmation.

### Bugfix
- Fixed an issue where the application could fail to download.


## [2.0.8] – 2026-07-21

### Bugfix
- Fixed an issue where writing the device ID in uppercase to fstab and cmdline.txt could result in a non-bootable system


## [2.0.7] – 2026-06-29

### Test
- New Version for checking updates.


## [2.0.6] – 2026-06-29

### Bugfix
- Fixed an issue where the application could fail to restart after a successful update.


## [2.0.5] – 2026-06-28

### Changed
- updater system
- Minor UI design adjustment


## [2.0.4]
 
 - added updater


## [2.0.3] – 2026-06-12

- Fixed a rare issue where restored devices could become unbootable after changing the device UUID. The update includes improved handling and synchronization of cmdline.txt, MBR, and fstab.
- Reworked device UUID update logic to improve reliability during restore operations.
- The device selection combobox now displays "None" when no device is selected.

## [2.0.2] – 2026-05-10

- Updated the confirmation window
- Added a new message when no target device is selected

## [2.0.1] – 2026-05-08

### 🔧 Internal Architecture Changes

- Reworked partition restore handling architecture  
- `StringGrid` no longer stores internal restore variables or partition state  
- Introduced dedicated internal restore record structure for:
  - partition metadata
  - restore parameters

- `StringGrid` is now used strictly as:
  - display layer only
  - read-only visualization component
  - separation of UI and restore logic for improved reliability

- Reduced risk of:
  - UI-state desynchronization
  - accidental data corruption
  - invalid restore state caused by grid modifications

---

### 🛠 Restore & Boot Configuration Improvements

- Improved automatic adjustment of:
  - MBR
  - `cmdline.txt`
  - `fstab`

- More reliable handling of:
  - PARTUUID replacement
  - boot device migration
  - restored system consistency

- Improved detection and replacement logic during image restore process

---

### ⚠️ Safety Improvements

- Added confirmation dialog before writing images to target devices  
- Prevents accidental overwrite of disks or partitions  
- Additional safeguard before destructive write operations are executed  

---

### 🔒 Stability Improvements

- Improved internal consistency between restore engine and UI  
- Cleaner separation between runtime data and presentation layer  
- Reduced hidden side effects caused by UI component state usage  

---

## [2.0.0] – 2026-05-02

### 🚀 Major Release – Unified Command System

- Introduced a unified delete command system with clear semantic commands:
  - `file`
  - `fileintree`
  - `allintree`
  - `dir`

- Clear separation between:
  - file operations
  - directory operations
  - recursive tree operations

- Improved readability and maintainability of exclude files  
- Deterministic and simplified command behavior  
- Strict command-based execution model without external dependencies  

---

### 🔒 Security Critical Change

- ❗ **Removed all shell command execution from exclude system**

- The system no longer supports:
  - shell calls
  - external command execution
  - `system()` / `exec()` usage
  - shell expansion or chaining

- All operations are now:
  - internally parsed
  - executed via filesystem API only
  - strictly sandboxed within the MountPoint

- Eliminated attack vectors:
  - command injection
  - shell expansion exploits
  - environment variable injection
  - argument injection via exclude file

---

### 🔄 Syntax Changes

- Standardized exclude file format:

- No shell parsing  
- No escaping or chaining  
- Wildcards supported internally: `*`, `?`

---

### ✨ Improvements

- Clear semantic behavior of commands:
- `file` → single file or wildcard match  
- `fileintree` → recursive file pattern deletion  
- `allintree` → deletes contents of a directory (keeps directory)  
- `dir` → deletes directory including all contents  

- Reduced ambiguity in destructive operations  
- Consistent and predictable execution behavior  
- Improved path handling relative to MountPoint  

---

### 🛠 Engine Improvements

- Refactored delete engine into direct filesystem dispatcher  
- Removed dependency on external tools and shell  
- Optimized directory traversal logic  
- Consolidated duplicate traversal implementations  
- Improved recursive deletion reliability  
- Simplified internal logic for maintainability  

---

### 🧪 Editor Improvements

- ✅ **Added syntax validation in Exclude Editor before saving**
- Prevents invalid or unsafe entries at edit time  
- Detects:
- invalid commands  
- malformed syntax (`COMMAND = PATH`)  
- illegal or ambiguous paths  
- Improves user feedback and reduces runtime errors  

---

### 🔒 Safety Enhancements

- Strong MountPoint boundary enforcement  
- Guaranteed prevention of path escaping outside image root  
- All exclude entries treated strictly as data (never executable)  
- Improved validation of parsed entries  

---

### ⚠️ Breaking Changes

- Removed all legacy and shell-based command support  
- Old exclude files are no longer compatible  
- Migration to new syntax required  

---

### 🔒 Safety & Stability

- Improved handling of non-existent targets  
- More predictable behavior during deletion operations  
- Clear distinction between destructive and non-destructive actions  

---

[1.8.0] – 2026-04-29

### 🚀 Highlights
- Improved reliability and consistency of MBR and fstab handling  
- Safer restore process with deterministic behavior  
- New exclude file editor with built-in syntax validation  

---

### ✨ Improvements
- Checkboxes `deletepartition3` and `deletepartition4` are now only displayed if the corresponding partitions exist  
- The cancel function for `Create Image` and `Write Image` now prompts for confirmation  
- Introduced an internal editor for exclude files  

---

### 🛠 Validation & Processing
- Added syntax validation when processing exclude files  

---

### 💽 Improved MBR and fstab handling

**Reworked fstab generation logic:**
- System partitions (p1/p2) are always taken from the image  
- Additional partitions (p3+) are preserved from the target device when available  
- Automatic fallback to image entries if device entries are missing, only if the fallback is mountable  
- Introduced consistent PARTUUID handling  
- Unified mapping between MBR, fstab, and cmdline  

**Improved MBR processing:**
- Clear separation between image-defined structure and device-specific data  
- Avoids unintended disk signature changes  
- Ensures deterministic restore behavior  

**Increased robustness:**
- Better handling of incomplete or broken existing fstab files  
- More reliable restore process on systems with additional partitions  


## [1.7.12] – 2026-04-14

### 🐛 Bugfixes
- When switching to restore mode, the source file is now checked for existence. If it does not exist, the field is cleared.

### ✨ Improvements
- Expanded tips.md with additional information and guidance.
- Introduced integrated help system with offline documentation viewer




## [1.7.11] – 2026-04-12

### 🐛 Bugfixes
- Fixed a Qt5 ComboBox issue where mouse capture was not properly released after selecting an item. This caused broken hover effects and required two clicks to interact with other UI elements.

### ✨ Improvements

- Device lists (source and destination) now exclude loop and RAM devices, showing only real physical devices.



## [1.7.10] – 2026-04-11

### ✨ Improvements
- Added a tips/help file with compression recommendations and exclude file syntax documentation.
- Added installation of README, CHANGELOG, LICENSE and tips documentation to `/usr/share/doc/pibackup/`.
- Critical buttons and UI elements are now disabled while backup or restore processes are running to prevent invalid operations and accidental user interaction.


## [1.7.9] – 2026-04-08

### ✨ Improvements

* Removed checkbox to optionally ignore the MBR signature, no need anymore


## [1.7.7] – 2026-04-08

### Bugfix

* In some cases MBR signature not read properly.Changed MBR reading from low level reading with fpopen to filestream.


## [1.7.6] – 2026-04-08

### Bugfix

* Invalid MBR signature could cause a crash
* Added a checkbox to optionally ignore the MBR signature (the image is checked with e2fsck after creation anyway)
* Improved error messages


## [1.7.5] – 2026-04-07
### Bugfix
- Corrected download instructions in README
- Added missing dependency for Qt5
 
## [1.7.0] – 2026-03-27
### ✨ Improvements
- Installation now via `sudo apt install ./pibackup.deb` from the `/bin` directory  
- No startup script needed anymore.
- Corrected display of transfer speed and written bytes during recover operation with compressed images.
- Updated doc files.

## [1.6.2] – 2025-12-17
### Added
- Info for usersetup

## [1.6.1] – 2025-12-17
### Bugfix
- Fixed issues where unmounting failed due to mount points left behind from earlier runs.

## [1.6.0] – 2025-12-16
### Added
### options useful for setting up a fresh Raspberry Pi OS and headless systems.
- Enable SSH on first boot
- Set or change username and/or password
- Configure Wi-Fi – set or change SSID and password (PSK)

## [1.5.6] – 2025-11-13
### Improved
- Fixed progress bar behavior during resizing
- Perform thread check on shutdown instead of using static timeout

## [1.5.5] – 2025-09-07
### Changed  
- The main function selection buttons have been moved to the top of the form.  
- The progress bar now updates during resize operations.  
- All functions for executing external programs have been moved into a separate unit.  

## [1.5.4] – 2025-09-02
### Improved
- More reliable resource handling and shutdown of background processes.  
- Code simplified: less duplication, clearer execution flow.  

### Added
- External programs (`resize2fs`, `e2fsck`, etc.) are now executed in a separate thread:  
- GUI remains responsive during long-running operations.  
- Progress and cancellation are handled more consistently.  


## [1.5.3] – 2025-08-30
### Improved 
- restore functions

## [1.5.2] – 2025-08-29
### Improved 
- now only a single call to resize2fs is needed.
- Before calling resize2fs, a sync is now executed.

## [1.5.1] – 2025-08-28
### Added
- Added check for free disk space at target before creating image.

### Fixed
- Bugfix: Wrong exclude file was used when removing DHCP.

## [1.5.0] – 2025-08-22
### Improved
- Improved large parts of code

### Added
- Added progressbar

## [1.4.1] – 2025-08-04
### Fixed
- Bugfix: Overwriting of empty blocks after shrinking was incomplete under certain conditions.
- Fixed issue where `raspberry.exclude` caused `dpkg` to fail due to removal of essential package info directories.

### Improved
- More details are now shown in the log display during operations.
- Log output can now be saved to a file via the GUI.
- Improved saving and restoring of user settings between runs.

## [1.4.0] – 2025-07-30
### Added  and removed on 2025-08-01
  - Empty sectors are now overwritten with **0xFF** after shrinking with `resize2fs`:
  - Improves compression of image files
  - Ensures no residual data remains for security reasons

## [1.3.0] – 2025-07-23
### Added
- New `start_pibackup.sh` script:
  - Starts `pibackup` with `sudo` in the background
  - Automatically closes the launching terminal window
- Recommended `.desktop` usage with clean startup behavior
---
## [v1.2.0] – 2025-07-22
- Improved error handling using exceptions.
- Improved partition display in the grid.
---
## [v1.1.1] – 2025-07-20
- Fixed GUI issue in restore process: corrected misplaced input field.
---
## [v1.1.0] – 2025-07-20
- Added option to automatically delete the uncompressed image file after successful compression (checkbox in GUI).
---

## [v1.0.2] – 2025-07-18
- Solved problem when selecting image file for restore.
---

## [v1.0.1] – 2025-07-17
- Improved partition layout preview during restore.
- Minor updates to progress display and status messages.
- UI: Small layout and text improvements.
- Small bugfixes in backup and restore functionality.
---

## [v1.0.0] – 2025-07-15
- Initial public release.
