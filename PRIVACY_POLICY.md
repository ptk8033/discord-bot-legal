# Privacy Policy

**Last Updated:** December 24, 2026

This Privacy Policy explains how the Discord bots operated by **PTK8033** (collectively, the "Bots") collect, use, store, and protect data when you interact with them on Discord.

The Bots include:

1. **Voice Relay / Shotcaller Bots** — real-time voice audio relay across linked voice channels/servers.
2. **Multipurpose Community & Utility Bots** — moderation, security, music/audio, text-to-speech, soundboards, economy/games, giveaways, reminders, timers, AI chat/image generation, lookup utilities, and server analytics.
3. **Private Notification & Smart Home Bots** — owner-only system monitoring alerts and Home Assistant integration.

---

## 1. Data We Process

Depending on which Bot and features are enabled in a server, the Bots may process the following categories of data:

### A. Core Discord Identifiers & Configuration
- Discord User IDs, Guild (Server) IDs, Channel IDs, and Role IDs.
- Server-specific bot settings, prefixes, permissions, and command configurations.

### B. Voice & Audio Data (Shotcaller / Voice Relay & Audio Bots)
- **Live Voice Relay:** Audio captured in designated capture channels is processed **in memory in real time solely to relay it to bound speaker bots**. It is **not permanently recorded or saved to disk** by the Bots.
- **Music / TTS / Soundboards:** Track queries, URLs, or text provided to playback/TTS commands are processed temporarily to deliver audio.

### C. Messages, Moderation & Utility Data
- **Command Invocations:** Text submitted directly to Bot commands (e.g., reminders, timers, giveaways, economy/bank balances, game state, lookup queries such as traffic violation lookups).
- **Moderation & Logging:** Where server administrators enable moderation or logging modules (`ModLog`, warnings, mutes, security, reports), relevant event metadata (user IDs, channel IDs, timestamps, reasons, and message content associated with moderation actions or configured log channels) may be stored.
- **Server Analytics:** Basic message/activity counts and IDs where analytics logging is enabled in a server.

### D. AI & Smart Home Features
- **AI Chat / Image Features:** Prompts and limited recent conversation context sent when invoking AI commands are transmitted to the configured third-party AI provider (e.g., Google Gemini / OpenAI) solely to generate a response.
- **Smart Home & System Alerts (Owner-Only):** Only the authorized Bot owner can access smart-home controls and receive infrastructure alerts via Direct Message or private webhook. Messages from other users are ignored.

---

## 2. Data We Do **Not** Collect

- We do **not** sell, rent, or trade your personal data.
- We do **not** collect passwords, payment details, or government identification numbers (users should **never** submit sensitive secrets to AI or chat commands).
- We do **not** permanently record voice channel conversations.

---

## 3. Third-Party Services

Some optional features interact with third-party providers under their own privacy policies:

- **Discord** — messaging, voice transport, and bot APIs.
- **AI Providers (e.g., Google Gemini, OpenAI)** — only when AI commands are explicitly triggered.
- **External Media / Lookup Sources** — only when users request audio streams or lookup utilities.

---

## 4. Data Storage & Retention

- Data is stored locally on private, access-restricted self-hosted infrastructure operated by **PTK8033**.
- **In-memory data** (live voice relay audio, short-term caches) is discarded immediately after processing.
- **Configuration, moderation, economy, reminder, and analytics data** is retained only as long as needed to provide the feature or until a server administrator or user requests deletion.
- Backups are stored privately and rotated periodically.

---

## 5. Security

We apply reasonable technical safeguards—including restricted server access, isolated containers, role/owner-only permission checks, and encrypted transport (HTTPS/TLS)—to protect stored data against unauthorized access. However, no system is 100% immune to risk.

---

## 6. Your Rights & Data Deletion Requests

If you would like to request access to, correction of, or deletion of data associated with your Discord User ID or Guild ID:

1. Contact us via the details below and include your **Discord User ID** (and **Guild ID**, if applicable).
2. We will review and remove applicable stored data within a reasonable timeframe (typically within **14 days**), except where retention is required for security/abuse prevention logs.

Server administrators may also stop future data collection immediately by disabling logging modules or removing the Bot from their server.

---

## 7. Children's Privacy

The Bots are not intended for children below the minimum age required by Discord's Terms of Service. If you believe data from an underage user has been collected improperly, please contact us for prompt deletion.

---

## 8. Changes to This Policy

We may update this Privacy Policy as Bot features evolve. Any updates will be published at this page with a revised "Last Updated" date.

---

## 9. Contact

- **Discord:** `@ptk8033` ([Profile](https://discord.com/users/526485438098309130))
- **GitHub Issues:** https://github.com/ptk8033/discord-bot-legal/issues
