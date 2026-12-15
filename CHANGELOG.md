# Changelog

## 1.9.1 — changes since 1.8.1

### Added

- Dedicated **Processes**, **Registry**, and **Uninstaller** tabs, with file and shortcut cleanup available from Cleanup.
- An ordered uninstall queue: review the complete queue, run uninstallers one at a time, follow progress, and pause the remaining queue without interrupting an installer already running. FMR checks installed-app registration again afterward.
- Registry **Select all** and clear-selection controls that keep the scan results intact, including when used repeatedly.
- Mint, Dark, and Light themes, with updated navigation, spacing, controls, and FMR branding.

### Improved

- Cleanup review and completion feedback report what happened to selected targets and remain visible when the operation finishes.
- Selection and result handling for process cleanup, including large multi-app selections.
- Registry and uninstaller workflows are easier to find and review before taking action.

### Safety

- Scanning does not remove apps, files, shortcuts, or registry values. Cleanup and uninstall actions require explicit review and confirmation.
- Uninstallers remain interactive. FMR does not silently bypass their prompts or restart the PC.
