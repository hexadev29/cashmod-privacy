# Privacy Policy — Cash Mod & Commerzo

**Last Updated:** December 18, 2026

This Privacy Policy explains how **Cash Mod** ("the Bot") and the **Commerzo** web dashboard (`https://commerzo.in`) ("we", "us") collect, use, store, encrypt, and protect data when you interact with us on Discord—specifically within the **Commerzo (CA Study Hub)** community server and its paired staff server—or log in to the Commerzo website.

By remaining in a server where Cash Mod operates or by interacting with its commands, channels, tickets, or web dashboard, you acknowledge the practices described in this policy.

---

## 1. Data We Collect

Cash Mod and Commerzo collect only the data necessary to operate our study-productivity, voice room, community statistics, anti-spam, moderation, and support features:

### A. Discord User, Member Directory & Web OAuth2 Data
- **Member Directory Profiles:** Discord User IDs, usernames, global display names, server nicknames, avatar hashes/URLs, server join timestamps, assigned role IDs, bot status, server boost timestamps (`premiumSince`), and active communication timeout timestamps.
- **Member Change Audit History:** Records of changes to member usernames, nicknames, assigned roles, boost status, and timeouts for moderation and verification context.
- **Web Dashboard Authentication (`https://commerzo.in`):** When you sign in using Discord OAuth2, we store your Discord ID, username, display name, avatar hash, server membership/role eligibility, encrypted OAuth token credentials, and session records.

### B. Voice, Study, Focus & Partner Activity Data
- **Voice & Study Tracking:** Voice channel join, move, and leave timestamps, channel IDs, camera on/off state (for `CAMS` vs. `Non-CAMS` study classification), and session durations used to:
  - Create, order, and clean up temporary **Join-to-Create (JTC)** and **Private Voice Rooms** (`/vc`).
  - Maintain live member-count and active voice-study server counters.
  - Calculate daily, weekly, and monthly study totals, assign study rank milestone roles, and generate `/profile` cards, `/leaderboard` rankings, and monthly Hall of Fame records.
- **Private Voice Room Presets & Controls:** Custom room names, user limits, lock/hide states, and trusted/blocked user ID lists saved by users.
- **Productivity & Study Partners:** Daily persistent goals (`/goal`), session goals (`/session-goal`), Pomodoro timer state and daily stats (`/pomodoro`), study partnership links/requests, dashboard notifications, and user-configured privacy visibility preferences.

### C. Message Content & Interaction Data
- **Automated Anti-Spam Protection (SpamShield):** Messages sent in non-exempt server channels are inspected ephemerally in memory (normalized text, SHA-256 content hashes, character-shingle similarity fingerprints, attachment metadata, and mention patterns) to detect and contain cross-channel spam bursts, floods, and mass mentions. If containment triggers, a sanitized alert preview is sent to the staff spam-log channel.
- **AFK Status & Mention Digest (`/afk`):** User-configured AFK status messages are stored while active. When an active AFK user is explicitly mentioned, Cash Mod records the mention metadata (message ID, channel ID, author ID/tag, message link, timestamp, and a brief excerpt of up to 120 characters) to send a DM digest when the user returns.
- **Support Tickets & Transcripts:** When you open or participate in a support ticket, messages, embeds, attachments, replies, edits, and deletions inside active ticket channels are mirrored between the main community server and the private staff server (and displayed to authorized staff/participants on the web dashboard). Upon closure, HTML and PDF transcripts are generated and archived.

### D. Moderation & Case Records
- **Reports, Warnings & Sanctions:** Records of member reports (`/report`), staff warnings (`/warn`), moderation actions (`/action`, including warnings, timeouts, kicks, and bans), case IDs, pending rejoin notices, timestamps, and moderator-provided reasons.

---

## 2. How We Use Your Data

We use collected data solely to:
1. Create, manage, and secure public JTC and private study voice rooms.
2. Track study time, assign earned rank milestone roles, and render `/profile` and `/leaderboard` visuals.
3. Sync goals, Pomodoro timers, study partners, and private VC controls between Discord and `https://commerzo.in`.
4. Generate personalized welcome banner images and update server member/voice statistics channels.
5. Deliver `/afk` status replies and missed-mention DM digests.
6. Protect the community from raids and spam via real-time SpamShield containment.
7. Operate cross-server support tickets, maintain transcripts, and enforce server rules and moderation cases.
8. Fetch and publish official ICAI exam announcements and admit card updates (`/announcement`).

### AI & Machine Learning Disclosure
- **General member chat messages are never sent to AI models, and Discord user data or message content is never used to train machine learning or AI models.**

We do **not** sell, rent, or trade your personal data to third parties, and we do **not** use your data for advertising or marketing.

---

## 3. Data Storage, Encryption & Security

- **Database & Cache Storage:** Primary operational data is stored in a private, access-controlled **PostgreSQL** database, with a local **SQLite** offline resilience cache on the bot host for temporary synchronization (such as AFK and ticket state recovery) and archived transcript files on controlled server storage.
- **Encryption at Rest:** Guild message audit logs are encrypted using **AES-256-GCM** authenticated encryption (with per-record initialization vectors, authentication tags, and key versioning) and are never stored in plaintext. Sensitive member directory fields, feature event details, and OAuth token bundles are likewise encrypted at rest.
- **Encryption in Transit:** Communication with Discord APIs, web clients (`https://commerzo.in`), and internal services uses TLS/HTTPS and authenticated internal transport.
- **Access Controls & Log Hygiene:** Diagnostic logs automatically redact tokens, credentials, and secrets. Staff moderation views, message audit logs, and user dossiers are restricted strictly to authorized server moderators via role-based access checks.

---

## 4. Data Retention

- **Temporary Voice Rooms:** Active JTC/private room runtime state is cleared automatically when empty rooms are cleaned up. Saved private VC presets remain until modified or deleted upon request.
- **AFK Status & Mentions:** Active AFK status and recorded mention records are cleared when the user returns and sends a message (after delivering the DM digest).
- **Support Ticket Transcripts:** Configured for a default retention of **14 days**, unless longer retention is required for unresolved moderation or safety investigations.
- **Web Dashboard Sessions:** Expire automatically after **7 days** (or earlier upon logout or staff revocation).
- **Study Statistics, Focus Tools & Moderation Records:** Retained while the server operates to preserve leaderboard accuracy, personal goal/Pomodoro history, and community safety enforcement, unless a valid deletion request is processed.

---

## 5. Your Rights, Controls & Data Deletion

You have the right to:
- **Configure Dashboard Privacy Controls:** Adjust profile discoverability, VC activity visibility, study goal sharing, and non-partner DM preferences in **Settings → Privacy** on `https://commerzo.in`.
- **Limit Optional Collection:** Avoid study tracking by not joining study voice channels, avoid AFK tracking by not enabling `/afk`, avoid ticket logging by not opening tickets, and revoke web dashboard access at any time.
- **Request Access, Export, or Deletion:** Request a copy of data associated with your Discord User ID or request deletion of personal records (such as saved VC presets, goals/Pomodoro data, study records, or non-safety logs, subject to legitimate moderation and server-safety retention requirements).

To submit a privacy, access, or deletion request, please open a support ticket in the **Commerzo** Discord server or contact the administration using the details below.

---

## 6. Changes to This Policy

We may update this Privacy Policy as Cash Mod and Commerzo features evolve. Updates will be reflected by the **Last Updated** date at the top of this policy.

---

## 7. Contact

If you have questions about this Privacy Policy or wish to exercise your data rights:
- **Discord:** Open a support ticket or contact staff in the **Commerzo** server.
- **Website:** `https://commerzo.in`
