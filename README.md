# Privacy Policy — Cash Mod

**Last Updated:** December 1, 2026

This Privacy Policy explains how **Cash Mod** ("the Bot", "we", "us") collects, uses, stores, encrypts, and protects data when you interact with it on Discord, specifically within the **CA Study Hub** Discord community and its paired staff server.

By remaining in a server where Cash Mod operates or by interacting with its commands, voice channels, or support tickets, you acknowledge the practices described in this policy.

---

## 1. Data We Collect

Cash Mod collects only the data strictly necessary to operate its community management, voice room, study tracking, moderation, and support features:

### A. Discord User & Member Identifiers
- **User IDs, Usernames/Tags, Display Names, and Avatar URLs:** Used to identify members for moderation cases, support tickets, welcome cards, private voice room ownership, and study leaderboards.
- **Guild & Channel IDs:** Used to associate actions, voice rooms, and tickets with the appropriate server and channels.

### B. Voice & Study Activity Data
- **Voice Channel State:** Join/leave events, channel IDs, camera on/off state (for study classification), and session durations used to:
  - Create, number, and clean up temporary **Join-to-Create (JTC)** and **Private Voice Rooms**.
  - Calculate study time, active study days, and ranks on the **Study Leaderboard** (`/profile`, `/leaderboard`).
- **Private Voice Room Presets:** Custom room names, user limits, lock/hide preferences, and trusted/blocked user ID lists saved by users.

### C. Support Ticket Data
- **Ticket Metadata & Message Content:** When you voluntarily open a support ticket, messages, attachment metadata, edits, and deletions sent inside the active ticket channel are processed and mirrored between the community ticket channel and the staff ticket channel.
- **Ticket Transcripts:** Upon ticket closure, an archived transcript (HTML/PDF) of the ticket conversation is generated and stored for support and moderation record-keeping.
- *Messages sent outside of active support ticket channels are not mirrored or stored as ticket transcripts.*

### D. Moderation & Case Records
- **Reports, Warnings, & Actions:** Records of user reports (`/report`), moderator warnings (`/warn`), and moderation actions (`/action`, including timeouts/mutes, kicks, and bans), along with timestamps, case IDs, and moderator-provided reasons.

---

## 2. How We Use Your Data

We use the collected data solely to:
1. Provide automated voice channel creation, management, and permissions.
2. Track and display community study statistics and leaderboards.
3. Facilitate cross-server staff support tickets and maintain support transcripts.
4. Enforce server rules, track moderation history, and process member reports.
5. Generate welcome images and update server member-count statistics.
6. Format staff announcements and moderation log entries. **User message content is never used to train machine learning or AI models.**

We do **not** sell, rent, or trade your data to third parties, and we do **not** use your data for advertising or profiling.

---

## 3. Data Storage, Encryption, and Security

We take the security of your data seriously and apply multiple layers of protection:

- **Encrypted Storage & Database Security:** All operational data is stored in a private, access-controlled **PostgreSQL** database with encryption at rest on the host storage volume. Message audit log records are designed for **AES-256-GCM** authenticated encryption at rest (with unique initialization vectors, authentication tags, and key-versioning support).
- **Encryption in Transit:** All communication between Cash Mod, Discord's API, internal services, and the database uses encrypted transport (**TLS/SSL**) where supported by the deployment environment.
- **Secret & Log Hygiene:** Diagnostic logs automatically redact sensitive credentials and tokens so that secrets and private data are not exposed in console or log outputs.
- **Strict Access Controls:** Database access is restricted to authorized system administrators, and moderation/ticket records are accessible only to authorized server staff through designated staff channels and commands.

---

## 4. Data Retention

- **Temporary Voice Rooms (JTC):** Active room state is deleted automatically when the voice room becomes empty and is cleaned up. Saved private room presets remain until updated or deleted upon request.
- **Study Leaderboard & Moderation Cases:** Retained for the lifetime of the community server to preserve accurate rankings and moderation history, unless a valid deletion request is processed.
- **Support Tickets & Transcripts:** Retained for administrative, dispute-resolution, and community safety purposes.

---

## 5. Your Rights & Data Deletion

You have the right to:
- **Request Access:** Ask what data Cash Mod holds associated with your Discord User ID.
- **Request Deletion:** Request the removal of your personal data (such as saved private VC presets, study statistics, or ticket records, subject to legitimate moderation and safety retention requirements).
- **Opt Out of Optional Features:** You may avoid voice study tracking by not joining tracked study voice channels, and you may avoid ticket message logging by not opening a support ticket.

To submit a data access or deletion request, please contact the server administration via a support ticket in **CA Study Hub** or email **[Your Contact Email]**.

---

## 6. Changes to This Policy

We may update this Privacy Policy as features evolve. Any updates will be reflected by the **Last Updated** date at the top of this document.

---

## 7. Contact

If you have any questions about this Privacy Policy or Cash Mod's data practices:
- **Discord:** Contact staff in the **CA Study Hub** server.
- **Email:** [Your Contact Email]
