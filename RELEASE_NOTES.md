# Synced Vault 1.0.1

This maintenance release makes the synchronization preview optional and fixes clean-environment build verification.

## Changes

- Adds a **Debug mode** setting, disabled by default.
- Synchronizes immediately without an extra confirmation when Debug mode is disabled.
- Shows the complete operation preview and requires confirmation when Debug mode is enabled.
- Updates panel and command text to match the selected synchronization behavior.
- Allows the release build check to validate the prebuilt `main.js` when source files are unavailable.
- Adds regression coverage for both preview modes.

## Upgrade notes

No migration or Dropbox reconnection is required when upgrading from 1.0.0. Existing synchronization history, Vault ID, authorization, and conflict protection remain unchanged.
