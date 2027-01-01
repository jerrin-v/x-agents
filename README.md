# Jerrin Varghese — X Agents (password-protected)

Website: **https://jerrin-v.github.io/x-agents/** — a password-protected copy of X Agents, an Oblivion-style token board of my Claude workspace: every block is a project, every row in it is a chat. The live version is a private claude.ai artifact.

## Latest publishes

The last 3 releases that went live, newest first. Updated by the **Publish site** workflow after each successful release. Data updates come from the X Agents Sync extension through Firestore and make no commits.

<!-- latest-publishes:start -->
| Pushed | Change | Version | Commit |
| --- | --- | --- | --- |
| Tue 29 Dec 2026, 6:12:28 PM UAE<br><sub>Tue 29 Dec 2026, 2:12:28 PM UTC</sub> | Safer LOCK, no old data after a failed read, hidden names stay hidden and agent counts fixed | v1.4.16 | [`adc69b6`](https://github.com/jerrin-v/x-agents/commit/adc69b60d80d4d04668b8a5da69e068a6a24b069) |
| Mon 28 Dec 2026, 4:33:03 PM UAE<br><sub>Mon 28 Dec 2026, 12:33:03 PM UTC</sub> | Each block keeps the tokens of its removed chats | v1.4.15 | [`405022d`](https://github.com/jerrin-v/x-agents/commit/405022d61ecd26fa7d144664773a8ad43db8d801) |
| Mon 28 Dec 2026, 4:07:12 PM UAE<br><sub>Mon 28 Dec 2026, 12:07:12 PM UTC</sub> | The 30-day chat graph keeps the days of removed chats | v1.4.14 | [`859f0b3`](https://github.com/jerrin-v/x-agents/commit/859f0b3fe0a314dcf80635bcdf8e32b97f84a24f) |
<!-- latest-publishes:end -->

## Extension: latest updates

**X Agents Sync**, the browser extension that feeds the site its live data. The last 3 versions, newest first (the top row is the current version). Updated by the **Extension log** workflow after each push of `extension/`; pushing the extension never republishes the site.

<!-- extension-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Fri 01 Jan 2027, 12:54:37 PM UAE<br><sub>Fri 01 Jan 2027, 8:54:37 AM UTC</sub> | Agents of a reply that is still being written are counted | v1.0.29 | [`2ecc626`](https://github.com/jerrin-v/x-agents/commit/2ecc626422b8688dfd48ab99b3e22348eb9f0350) |
| Tue 29 Dec 2026, 6:12:09 PM UAE<br><sub>Tue 29 Dec 2026, 2:12:09 PM UTC</sub> | Long syncs always finish, failed ones retry, and agents that go on after a reply are counted | v1.0.28 | [`59b96c3`](https://github.com/jerrin-v/x-agents/commit/59b96c39cf528de55819226c56420362476e8554) |
| Mon 28 Dec 2026, 4:32:44 PM UAE<br><sub>Mon 28 Dec 2026, 12:32:44 PM UTC</sub> | Blocks keep the tokens of removed chats | v1.0.27 | [`603dba0`](https://github.com/jerrin-v/x-agents/commit/603dba0b2effdd2690abaa999ee2ab29213b2a8b) |
<!-- extension-updates:end -->

- `extension/x-agents-sync.zip.age`: the whole extension (code, `seed.json`, icons, user guide PDF), sealed with the same public key as the site's backup (`keys/backup-recipient.txt`). It opens only with my key.
- `extension/BUILD.txt`: its version, when it was packed, and a SHA-256 fingerprint of each file inside, so a Mac's plugin folder can be checked against it without unsealing.
- Versions up to v1.0.12 were first kept in my private repo `jerrin-v/other`; they moved here on 22 Dec 2026.

## Live data (since 17 Dec 2026)

- The **X Agents Sync** browser extension on my Macs (sealed in `extension/`) reads my Claude projects, chats and usage on a timer (every 15 minutes, or at once when SYNC NOW is pressed on the site) and saves an encrypted snapshot to Firebase Firestore (project `agent-hq-f0082`, doc `snapshots/roster`). The site reads it from there, so data updates make **no git commits**.
- The extension can only lock the snapshot (public key, published as `snapshot-key.json`). The key that unlocks it is built into the site from the `SITE_BACKUP_KEY` secret and only opens after sign-in.
- If Firestore can't be reached, the site shows the snapshot published with it (`backup/roster.json.age`).
- Settings: `tools/live.json`. Code: `tools/encrypt-site.mjs` and `tools/gate.html`.

## Stable restore point

The last stable version before live data (v1.3.77, commit `0966a6d`, snapshot of 16 Dec 2026 12:24 UTC, data from the hourly sync, before Firestore) is in the owner's offline full-history backup of 26 Dec 2026 (`x-agents-full-history.bundle`, branch `stable/before-live-data`). To go back, ask Claude in the X Agents project to restore it from that file.

## Full backup — works without claude.ai

- `backup/claude-hq.html.age` — the page, exactly as published on claude.ai, sealed.
- `backup/roster.json.age` — the snapshot (blocks, chats, activity and token estimates), sealed. Since 17 Dec 2026 the live snapshot is in Firestore (see Live data); this file is the fallback.
- `backup/claude-hq-v1.2.32-hud.html.age` — **safe backup of v1.2.32**, sealed: the last version with the 2D HUD (Block and Node views) next to the Grid view. Kept as a restore point; from v1.2.33 the site is the Grid view only.
- `backup/claude-hq-v1.0.2.html.age` — the older v1.0.2 (Oblivion) page, sealed, published at `/versions/v1.0.2-oblivion.html`.
- `backup/BUILD.txt` — which version and which sync each file holds, and when it was packed.
- `keys/backup-recipient.txt` — the public key the backup is sealed with. It can't open anything.
- `tools/` and `.github/workflows/publish.yml` — the sign-in page and the tools that seal, lock and publish the site.
- Design updates are packed and pushed when I approve them; the version shows at the bottom of the sign-in page.

Note: the fonts load from Google Fonts.
