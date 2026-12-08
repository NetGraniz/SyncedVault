# Synced Vault

**Keep your Obsidian vault in sync across devices using your own Dropbox account.**

Synced Vault synchronizes notes, images and other attachments between your devices. You choose when to sync, and if a note was edited independently on two devices, the plugin preserves the conflicting local version instead of silently overwriting it.

Designed for Obsidian on desktop and mobile. Tested on Windows and iOS; Android and other desktop platforms have not been independently verified. Requires Obsidian 1.5.0 or later and a Dropbox account. A paid Obsidian Sync subscription is not required.

## What you can do

- Synchronize your notes and attachments through Dropbox with a single button.
- Keep track of the last successful synchronization in the Synced Vault sidebar.
- Preserve conflicting edits in a separate `Sync Conflicts/` folder.
- Synchronize deletions without silently bringing back outdated copies of deleted notes.
- Preview changes before applying them using optional **Debug mode**.
- Synchronize the shared trash created by [Synced Trash](https://github.com/NetGraniz/SyncedTrash).

> **Sync is manual.** Synced Vault does not run automatic or background synchronization. You need to press **Sync now** on each device when you want to exchange changes.

## Installation

1. Open **Settings → Community plugins** in Obsidian and enable community plugins if necessary.
2. Select **Browse**, search for **Synced Vault**, then select **Install** and **Enable**.
3. Repeat on each device you want to synchronize.

[View Synced Vault in the community plugin directory](https://community.obsidian.md/plugins/synced-vault)

If you prefer manual installation, download `main.js`, `manifest.json` and `styles.css` from the [latest release](https://github.com/NetGraniz/SyncedVault/releases/latest), place them in `<vault>/.obsidian/plugins/synced-vault/`, reload Obsidian and enable the plugin.

## First-time setup

> [!IMPORTANT]
> Back up your vault before the first sync. Disable other synchronization services or plugins that manage the same vault, including Remotely Save and Obsidian Sync. Set up and synchronize one device at a time.

### 1. Create a Dropbox app

This one-time setup lets Synced Vault access its own folder in your Dropbox without requiring you to give it access to your entire account. No programming is required.

1. Sign in to Dropbox and open the [Dropbox App Console](https://www.dropbox.com/developers/apps/create).
2. Choose **Scoped access**, then **App folder** (not Full Dropbox).
3. Give the app a name and create it.
4. Open the **Permissions** tab and enable these three permissions:
   - `files.content.read`
   - `files.content.write`
   - `files.metadata.read`
5. Save your changes. In the **Settings** tab, find and copy the **App Key**.

You only need to create this Dropbox app once. Reuse its App Key on every device connected to the same vault.

### 2. Connect your first device

1. Open **Obsidian → Settings → Synced Vault**.
2. Paste the **App Key** into **Dropbox App Key**. Do not enter the App Secret.
3. Choose a **Vault ID**, such as `main`. This identifies the vault in Dropbox. Use a different ID for each unrelated vault.
4. Decide whether to enable **Sync .obsidian settings** before your first sync. Leave it off if you only want to sync notes and attachments.
5. Select **Open Dropbox** and approve access in your browser.
6. Copy the one-time authorization code displayed by Dropbox, paste it into **Authorization code** in Obsidian and select **Connect**.
7. Select **Sync now** and let the synchronization finish successfully. For the first run, you may want to enable **Debug mode** to review proposed changes.

### 3. Connect your other devices

For a new device, starting with an empty Obsidian vault is the simplest option. If it already contains notes, back them up before connecting; different versions of the same file may create conflict copies.

Install Synced Vault, then repeat the connection steps using the **same Dropbox account, App Key, Vault ID and Sync .obsidian settings option**. You must authorize each device separately. Select **Sync now** and wait for it to finish downloading the vault.

## Everyday use

Open the Command palette (`Ctrl+P` on Windows) and run **Open Synced Vault panel**. The panel displays your Dropbox authorization status, last successful sync time and buttons for **Sync now** and **Settings**.

You can also use the circular-arrow ribbon icon or the **Synchronize Dropbox vault** command.

A typical workflow:

1. Sync when you open Obsidian on a device to receive changes from your other devices.
2. Work on your notes as usual, including while offline.
3. Sync again when you finish editing and have an internet connection.
4. On your next device, sync before continuing your work.

Avoid simultaneous syncs and editing the same note on two devices before synchronization. **Connected to Dropbox** means saved authorization exists; it does not guarantee that the internet connection or latest sync succeeded. Check **Last sync** for the last successful run.

## How synchronization handles your files

| Situation | What Synced Vault does |
| --- | --- |
| A note is created or edited on one device | Transfers the change to your other devices on their next sync. |
| A note is edited differently on two devices | Keeps the Dropbox version at the original path and saves the previous local version in `Sync Conflicts/`. |
| A note is deleted on one device | Records the deletion and removes the unchanged original from other devices when they sync. |
| An outdated device still has a deleted note | Does not silently restore it to its original path; where necessary, preserves a separate conflict copy. |
| A deletion conflicts with a new remote edit | Keeps the newly updated remote note. |

Review conflict copies manually. They are not automatically merged and are uploaded on a subsequent sync. Once you have combined or chosen the content you want, you can remove the unwanted copies.

> [!WARNING]
> Remote deletions can permanently remove local files. Synced Vault is a synchronization tool, not a backup or a complete version history. For recoverable deletion within Obsidian, consider using Synced Trash alongside it, and keep separate backups regardless.

## Settings

| Setting | What it does |
| --- | --- |
| **Dropbox App Key** | Connects the plugin to the Dropbox app you created. |
| **Vault ID** | Identifies your vault in Dropbox. Must match across its devices. |
| **Authorize Dropbox / Authorization code** | Connects this device to Dropbox. |
| **Forget saved authorization** | Removes the saved authorization locally while preserving sync history. Useful when reconnecting the same account after revoking access. |
| **Sync .obsidian settings** | Optionally syncs most Obsidian settings and community plugins. Off by default. Choose before the first sync and use the same setting on every device. |
| **Debug mode** | Shows planned uploads, downloads, deletions and conflicts, and asks for confirmation before applying changes. Off by default. |

### What gets synchronized?

Notes, images, PDFs and other supported attachments are included. The visible `Trash/` folder and `Sync Conflicts/` are included too.

The hidden `.trash`, `.git` and `.synced-vault` folders and empty directories are not synchronized. Obsidian's configuration folder (`.obsidian` by default) is excluded unless you enable configuration sync before the first synchronization. Workspace layout, Synced Vault's own plugin settings and Remotely Save's plugin settings remain excluded even when that option is enabled.

Some filenames incompatible with Windows are excluded; avoid unsupported characters, reserved names and files that differ only by letter case (such as `Note.md` and `note.md`).

## Switching from another sync service

Make sure your current vault contains the latest versions of your notes and create a backup. Disable the previous sync service on all devices before using Synced Vault. Sync the device with the complete, up-to-date vault first, then connect and sync the remaining devices one at a time.

Synced Vault uses its own Dropbox App Folder. It does not import data directly from Remotely Save's cloud storage or delete that data. Migration starts from the files already present in your local Obsidian vault.

## Using Synced Trash alongside Synced Vault

[Synced Trash](https://github.com/NetGraniz/SyncedTrash) adds a recoverable recycle bin to Obsidian. Synced Vault automatically includes its visible `Trash/` folder in synchronization, so you can delete a note on one device and restore it from another after syncing.

Install Synced Trash on each device where you want to capture deletions. The two plugins work independently; neither is required to use the other.

## Limitations

- **Maximum file size: 100 MiB (approximately 105 MB).** A larger included file stops synchronization with an error. Move oversized files outside the vault or reduce their size before retrying.
- **Dropbox only.** Other cloud providers are not supported.
- **Manual sync only.** You must initiate synchronization on each device; there is no background scheduling.
- **Dropbox storage usage can grow over time.** Old file versions and deletion records are retained in Dropbox. There is currently no automatic remote storage cleanup. Do not manually delete files inside the app's Dropbox folder.
- **Do not change the Dropbox account, App Key, Vault ID or configuration sync scope after your vault has been synchronized.** To switch to a different setup, back up your data and configure a fresh vault instead.
- Network failures or edits made while synchronization is running can interrupt the sync. Retry after the connection is stable and you have finished editing. A conflict copy may appear after recovery from an interrupted sync.

## Troubleshooting

**Dropbox authorization fails.** Check the App Key and the three required permissions in the Dropbox App Console. Save the permissions and request a new authorization code if necessary. Use the App Key, not the App Secret.

**My changes are missing on another device.** Check that both devices use the same Dropbox account, App Key and Vault ID. Sync the device containing your latest changes first, then sync the other device. Check the last successful sync time and any error messages.

**I see files in `Sync Conflicts/`.** These are preserved local copies. Open them, compare with the current notes, and merge or keep the versions you need before deleting anything.

**A sync fails or I want to know what it will do.** Enable **Debug mode** in Synced Vault settings. Review the proposed operations and select **Apply changes** if they look correct. In this view, `push` uploads a file, `pull` downloads one, `tombstone` records a deletion, `remove` applies a remote deletion and `conflict` preserves a local version separately.

## Privacy and security

Synced Vault communicates directly with Dropbox using the authorization you grant. Your vault data is stored in the Dropbox App Folder you authorize, not on a separate server operated by the plugin author. The plugin does not add end-to-end encryption to your files.

Dropbox contains internal sync data rather than a normal, browsable copy of your Obsidian folder. Do not edit that data manually. Authorization tokens are stored in the plugin's local data file; protect your vault and device backups, and never publish that file or your authorization codes or tokens.

## Feedback and support

If you encounter a problem or have a feature request, [open an issue on GitHub](https://github.com/NetGraniz/SyncedVault/issues). Include your Obsidian version, plugin version, device and operating system, the steps to reproduce the problem and a redacted error message or Debug mode preview. Never share private notes, Dropbox authorization codes or tokens.

[Release notes](https://github.com/NetGraniz/SyncedVault/releases) · [License](LICENSE) · [Synced Trash](https://github.com/NetGraniz/SyncedTrash)
