# Changelog

## 1.9.4

### Improved

- Expanded theme-matched ambient lighting across the main window in Mint, Dark, Light, and Glass. Motion remains optional and respects Windows animation settings.
- Kept process-list action buttons compact and readable; removed decorative button overlays that clipped narrow actions.
- Cleanup results now say when Windows reports no active file lock at scan time, and that FMR checks again before recycling. Unverified and in-use files remain excluded from bulk selection.
- Process cleanup reports now include per-process verified outcomes: completed, already exited, blocked, changed since scan, timed out, or failed, with details and Windows error codes where available.
- File and registry cleanup reports now distinguish completed, already gone, blocked, changed since scan, in use, cancelled, and failed items instead of merging them into one generic not-confirmed count.
- The uninstall queue rechecks registration and the exact interactive uninstall command before each launch. Stale or changed entries are skipped; a local item-level report records exit codes and post-run registration checks.
- Added a bounded local action ledger for process, service, file, registry, DNS, network-usage reset, and uninstall outcomes. **History** opens recent verified actions, with details and Windows error codes where available.
- Process CPU readings now average two 300 ms intervals, and the candidate summary tooltip explains both the sample window and working-set overlap.
- Network usage reset only targets the Windows Settings process, refuses ambiguous multiple reset buttons, and reports confirmation as needing read-back because Windows does not expose the counter value to FMR. MSI reboot-required exit codes stay distinct from verified removal.
- Added an explicit gaming session start/end workflow with profile and available-memory baselines, interrupted-session records, Keep closed shutdown on session end, and a prompt to review unresolved service recovery.
- Keep closed watch details now show a verified parent process when observed at restart, labeled as a clue rather than proof; unverified or absent parents are reported as unknown.
- Saved cleanup profiles can include explicit protected app/service targets in addition to apps to close. Applying a profile adds its protections to the existing user keep list and does not remove established keep rules.
- Cleanup profiles can be exported and imported as versioned, schema-validated files. Imports preserve app close and protected-target keys, reject duplicate names, and cannot contain executable commands.
- Link a profile to a game's executable. FMR can suggest the matching profile during a scan, and the user still chooses **Apply** before any apps are selected.
- Cleanup batch reports now carry a schema version, fail closed on damaged or unsupported data, and retain the latest 100 completed reports while preserving active journals.
- Gaming session end and interrupted-session status now summarize in-window FMR actions and unresolved same-user, same-machine service recovery records; unreadable evidence is reported without blocking session handling.
- New action-ledger entries carry the active gaming session ID, so session summaries no longer depend on timestamps for newly recorded actions. Older entries still use a limited time-window fallback.
- Choose Gaming, Streaming, Recording, or Balanced priority to sort closeable apps by sampled CPU and memory impact. Protected targets stay below closeable targets, and changing priority never selects or closes apps.
- File and shortcut scans now use a versioned rule pack with explicit roots, age thresholds, benefit, and risk. FMR rechecks the applicable rule before recycling each file.
- Added a read-only Startup items view for Run/RunOnce registry entries and Startup folders. It shows exact sources and commands, and leaves ambiguous executable targets unresolved.
- Expanded the read-only Startup items view to enabled scheduled task actions and automatic Win32 services. Startup changes remain unavailable until restoration can be verified.
- The uninstall scan now flags likely duplicate registrations without merging them and shows when an interactive command needs review before queueing.
- Gaming sessions now save start/end CPU and memory observations plus foreground app context and offer a redacted JSON trace export on demand.
- Added read-only Storage overview totals for FMR-supported temporary, crash, error-report, and shader-cache folders, with scan caps and safe folder navigation.
- Scheduled task inventory now includes only enabled boot/logon-triggered tasks and shows the configured principal/logon type; unrelated periodic tasks are excluded.
- Storage overview separates logical file bytes from Windows allocated disk space and marks allocation totals incomplete when Windows cannot report some files.
- Uninstall preflight recognizes Windows Installer product-code registrations without a command string, validates the product code before creating an interactive `/x` request, and rechecks name, version, publisher, command, hive, and view before launch.

### Safety

- File-use checks are point-in-time observations. A different app can still open a file between FMR's final check and Windows moving it to the Recycle Bin; the Recycle Bin provides the normal recovery path.

## 1.9.3

### Added
- A dedicated Network tab with live send/receive rates, adapter totals, link speed, IP addresses, gateways, and DNS servers.
- A reviewed **Flush DNS cache** action for Windows' DNS resolver.
- A shortcut to Windows' per-network Data usage controls, where usage history can be reviewed and reset.

### Notes

- Adapter totals are operating-system counters and can include overlapping VPN or virtual adapters; they are not a billing meter.
- DNS flushing clears cached name lookups only. It does not clear browser history or reset network-usage statistics.

## 1.9.2

### Added

- Startup update checks against FMR's GitHub releases, with **Update now** and **Wait** choices. Waiting opens the utility with a persistent update banner and release-notes link.
- In-app update download progress and cancellation. FMR verifies the release package, checks the contained EXE version, and restarts into the new build after a safe handoff.
- A rollback path that keeps the previous EXE if the staged replacement or restart fails.

### Notes

- Update checks are best effort; network or GitHub outages do not block startup.
- Versions before 1.9.2 do not include the updater and need one manual update to 1.9.2. Later versions can update in-app.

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
