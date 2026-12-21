# Changelog

The **Next** series continues development of the plugin by the original author and focuses on ongoing maintenance, reliability improvements, and compatibility with current Unraid releases.

Development of the plugin will continue with ongoing maintenance, improvements, and enhancements.

## 2026.12.21

### New Features

- Add **Unraid Managed** CPU power mode to allow Unraid to manage CPU power settings without interference from Tips and Tweaks.
- Default to Unraid Managed for new installations while preserving existing governor selections.

### Fixes and Improvements

- Delay applying tweaks by 30 seconds at server startup.
- Remove obsolete CPU governor and Performance Boost schedules when switching to Unraid Managed.
- Prevent pressing Enter in Settings input fields from inadvertently restoring defaults.
- Disable dependent CPU power settings and scheduling controls when unavailable.
- Display Unraid Managed in the CPU Frequency Scaling status when selected.
- Support comma or space separated Ethernet NIC lists.
- Reorganize Settings into descriptive sections and group CPU governor and Performance Boost scheduling controls separately.
- Update Help for CPU power management, scheduling, and Ethernet NIC selection.

## 2026.11.03

### Improvements
- Improve installation validation, extraction failure handling, and bundle cleanup.
- Improve legacy configuration migration and temporary file handling.
- Apply saved settings after live installation or updates when the array is running, avoiding duplicate application during boot.

## 2026.09.08

### Fixes
- Revised the help text for disk cache settings to better explain what each setting controls.
- Revised the inotify watch settings to remove the previous automatic adjustment and warning behavior. File Activity and Recycle Bin now use the system-configured inotify watch limit, allowing the user to adjust the limit in Tips and Tweaks when needed.

## 2026.05.26

### Improvements
- Updated the Tweaks page to load current system settings after page render for improved responsiveness.
- Refactored and cleaned up `rc.tweaks` for improved readability, maintainability, and robustness.
- Added validation and appropriate minimum/maximum limits for numeric configuration fields.

### Fixes
- Removed redundant diagnostics archiving during reboot shutdowns since Unraid already generates diagnostics.
- Updated syslog shutdown archiving to use the persistent `/boot/config/stop` shutdown hook mechanism.

### Notes
- Due to changes in syslog shutdown archiving, you will need to make a change on the UI and save the settings to apply the new shutdown configuration.

## 2026.05.17

### Improvements
- Updated CPU scaling and power management handling for improved compatibility with modern Linux CPU frequency drivers
- Simplified CPU power management controls with a more user-friendly and generic policy-based approach
- Improved Tweaks page layout, responsiveness, and UI behavior

### Fixes
- Updated CPU scaling and boost handling for newer Intel and AMD CPU frequency drivers
- Reworked help text and UI descriptions for improved clarity and consistency
- Fixed several UI logic and scheduling issues related to CPU Boost and Power Saving settings
- Corrected various Tweaks page layout and rendering issues

### Enhancements
- Added improved dynamic UI handling for CPU scheduling and power management controls
- Improved compatibility with modern CPU power management features and driver behavior

### Notes
- CPU scaling settings have been redesigned using a simplified policy-based model
- Existing CPU scaling settings are not automatically converted to the new policy modes
- After upgrading, review the CPU scaling settings on the Tweaks page and click Apply to save the updated configuration

## 2026.05.15

### Fixes
- Fix misspelling of balanced AMD Pstate EPP governors.

## 2026.03.27

Initial release of the **Next** series maintained by the original author.

The focus of this release is reliability, stability, and improved operational behavior...

Additional enhancements include expanded CPU governor options for AMD systems and improved visibility of network tuning settings by displaying Rx/Tx ring buffers, flow control, and TSO settings for each network interface.

### Improvements
- Updated user interface for improved compatibility with Unraid 7.x responsive design
- Modernized layout and visual separators on the Tweaks page
- Improved validation and usability of numeric configuration inputs

### Fixes
- Updated help text for **Balanced Performance** and **Balanced Power** CPU profiles
- Corrected several UI layout issues introduced by recent Unraid UI changes
- Limited Rx and Tx ring buffer configuration values to supported ranges

### Enhancements
- Added additional CPU governor options (**On Demand** and **Conservative**) for AMD Pstate
- Improved network tuning controls by displaying Rx/Tx ring buffers, flow control, and TSO settings per NIC
- Updated settings icons and UI controls for improved clarity

### Notes
- Minimum supported Unraid version is now **6.12**
- This release resumes active development of the plugin
- Detailed technical changes are documented in the GitHub release notes
