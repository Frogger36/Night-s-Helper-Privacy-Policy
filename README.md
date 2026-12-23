# Privacy Policy — Nights Helper

**Effective date:** December 22, 2026
**Last updated:** December 22, 2026

This Privacy Policy explains what information the Nights Helper Discord bot (the "Bot", "we", "us") collects, why it collects it, how it is stored, how long it is kept, and what choices you have. It applies to everyone who interacts with the Bot, including server owners and staff who configure it and members of any server the Bot is in.

By adding the Bot to a server or interacting with it, you acknowledge the practices described here. If you do not agree, please do not use the Bot, and server owners may remove it at any time.

---

## 1. Summary

- The Bot stores **what it needs to run its features**: server settings, moderation cases, appeals, tickets, reports, leveling, giveaways, partners, backups, and activity totals.
- When **Message Logging** is on, the Bot keeps a copy of messages for **7 days** so it can log edits and deletions. Nothing else stores the content of your messages, except reported messages, the answers you give in tickets and appeals, and the AI memories described below.
- When **Voice Moderation** is on, the Bot **joins voice channels and listens**. Speech is sent to **Groq** to be turned into text. Audio is never saved to disk; only the clip around a flagged phrase is posted to the case's evidence thread.
- When **Status Rewards** is on (off until a server sets it up), the Bot checks custom statuses for an invite to that server, and gives a role for it. The status itself is never stored.
- When an **AI feature** is on (all are off by default), the text and media involved are sent to **Google Gemini**.
- When **AI memories** are on (off by default), the AI saves short notes about what you tell it, so it can remember them the next time you talk. You can ask it what it remembers, or to forget.
- The Bot **does not sell, rent, or share** your data for advertising or profiling.
- All stored data is kept in local databases on the machine that hosts the Bot.
- Each server can turn any feature off with `/config_features`.

---

## 2. Information We Collect

The Bot receives information from Discord as part of normal operation. The tables below describe exactly what is **stored** and what is only **processed temporarily** (used in memory and then discarded).

### 2.1 Information stored in the database

Each server the Bot is in has its own separate database.

| Data | What it contains | Why | Feature |
|---|---|---|---|
| Server configuration | Role and channel IDs, staff ranks, users or roles given Config Access, which features are on, panel settings (welcome, tickets, reporting, AI, voice moderation and so on), the server rules text and flagged voice phrases staff enter | To remember how each server has set up the Bot | All features |
| Moderation cases | Case number, the user ID, the moderator's ID, the action, reason, duration, time, revoke details, and a link to the evidence thread | To keep a record of warnings, timeouts, kicks, bans and suspensions, and to show `/modlogs` | Moderation & Appeals |
| Active punishments | User ID, case number, punishment type, and end time | To lift timed punishments when they end | Moderation & Appeals |
| Appeals | User ID, case number, the questions and your answers, status, the staff member who handled it, and their response | To review and respond to appeals | Moderation & Appeals |
| Voice penalties | User ID, mute or deafen, end time, and case number | To lift timed voice mutes and deafens, even after a restart | Voice Moderation |
| Message cache | Message ID, channel ID, author ID, author username, avatar link, message text, attachment and sticker names and links, and when it was cached | To log edited and deleted messages | Message Logging |
| Purge records | The messages removed by `/purge` (author, text, attachment links), the channel, and the moderator | So staff can put purged messages back | Message Logging |
| Reports | The reported message's ID, channel, author ID, text, the IDs of the people who reported it, status, and who handled it | To show reports to staff and track them | Reporting |
| False reports | User ID, number of dismissed reports, and the last time | To warn people who keep making false reports | Reporting |
| AI usage | User ID, which AI feature was used, and when | To enforce per-person limits on AI use | AI |
| AI memories | User ID, short notes the AI or staff saved about you, and when | So the AI chat can remember things you told it | AI |
| AI blacklist | User ID, reason, length, who added it, when, and how many times the AI has blacklisted you | To stop people who misuse the AI chat from using it | AI |
| Tickets | Ticket channel, opener's user ID, ticket type, your answers to the ticket questions, who claimed and closed it, people added to it, times, and your rating | To run and log tickets | Tickets |
| Leveling | User ID, XP, level, and the time XP was last given | To run levels, `/rank` and `/leaderboard` | Leveling |
| Crates | Crate types set by staff, dropped crates, and the user ID of who claimed each one | To run crate drops | Crates |
| Giveaways | Giveaway details, the host's user ID, entrants' user IDs, winners' user IDs, the user IDs of people removed from a giveaway and who removed them, and requirements | To run giveaways and pick winners | Giveaways |
| Daily message counts | User ID, date, and number of messages sent that day | To check giveaway message requirements | Giveaways |
| Member activity | User ID and the time of your last message | To find inactive staff | Mod Inactivity |
| Weekly activity totals | User ID, messages sent this week, and seconds spent in voice this week | To pick Member of the Week | Member of the Week |
| Open voice sessions | User ID and the time you joined voice | To work out voice time when you leave | Member of the Week |
| Status rewards | User ID and the role the Bot gave you for having a server invite in your status | So the role can be removed when the invite is | Status Rewards |
| Reaction offenses | User ID, number of banned reactions used, number of bans from them, and the last time | To punish repeat offenders | Reaction Filter |
| Voice rooms | The room's channel IDs and the owner's user ID | To let you manage your own voice room | Voice Rooms |
| Partners | The rep's user ID, the partner server's name, and the message IDs | To track partnerships | Partners |
| Server backups | Roles, channels, permission settings, emojis, and for each member: user ID, username, nickname, and role IDs | To restore the server if it is damaged | Backups |

### 2.2 Information processed temporarily (not stored)

| Data | How it is used |
|---|---|
| Message content | Read for the message cache, reports, AI chat, and AI command mode. Only saved where listed in 2.1. Leveling, message counts, and activity only use the fact that a message was sent. |
| Voice audio | When Voice Moderation is on, held in memory until it is transcribed, plus the last 5 minutes of each channel for the conversation clip. Never saved to disk. |
| Voice transcripts | Checked against the server's flagged phrases. Only the transcript around a flagged phrase is kept, in the case's evidence thread. |
| Voice join/leave events | Used for voice time, voice rooms, stages, and voice moderation. |
| AI chat history | The last 5 turns of AI chat in each channel, held in memory so the AI can follow the conversation. Lost on restart. |
| Custom status | When Status Rewards is on, your custom status is checked for an invite link to that server. Any invite code in it is looked up with Discord to see which server it's for. The status is not stored, logged, or sent anywhere else. |
| Online status and activities | Discord sends these along with custom statuses. The only part used is whether you're offline, because offline members' statuses are hidden and the role is left alone. Games, Spotify and other activities are ignored. Held in memory only. |
| Invite use | When you join, the Bot compares invite use counts to tell who invited you, for the welcome message. Held in memory only. |
| Command interactions | When you use a slash command, button or form, Discord sends the Bot your user ID, display name, roles, and the server and channel. Used to respond and check permissions. |
| Server membership and role data | Used to check permissions, give and remove roles, and make backups. |

### 2.3 Information we do not collect

The Bot does not collect or store:

- Email addresses, IP addresses, phone numbers, or payment information
- Your DMs, except your replies while answering appeal questions
- Presence or activity information (custom statuses, online status, games, Spotify, and so on). Section 2.2 explains how Status Rewards uses it without storing it.
- Saved voice recordings. Audio is only held in memory, except the flagged clips posted to evidence threads.
- Attachment files themselves. Only their names and links are stored (crate and ticket panel images uploaded by staff are the exception).

---

## 3. How We Use Information

Information is used only to provide the Bot's features:

- **Permissions:** deciding who can use staff and config commands
- **Moderation & Appeals:** warnings, timeouts, kicks, bans, suspensions, case logs, and appeals
- **Message Logging:** logging edited, deleted and purged messages to the server's logging channel
- **Reporting:** sending reported messages to staff, and the optional AI report review
- **Voice Moderation:** listening for flagged phrases, punishing them, and posting evidence
- **AI:** AI chat and AI command mode
- **Status Rewards:** giving a role to members with an invite to the server in their status, and removing it when they take it out
- **Tickets, Partners, Giveaways, Leveling, Crates, Member of the Week, Voice Rooms, Stages, Welcome & Leave, Boosts, Sticky Messages, Echo, Embed Sender, Custom Emojis, Mod Inactivity, Reaction Filter, and Backups**

We do not use your information for advertising, marketing, or profiling. The AI report review can delete messages and give warnings or timeouts on its own; every one of these is logged as a normal moderation case that can be revoked or appealed.

---

## 4. Third-Party Services

Most data stays between Discord and the Bot. These features send data to an outside service, and only when they are turned on:

| Service | Feature | What is sent |
|---|---|---|
| Google Gemini | AI chat | Your message, your display name, the server name, the last few turns of the chat, the server's AI personality text, and the AI's memories about you |
| Google Gemini | AI command mode | Your instruction, and any server info, members or channel messages the AI looks up to carry it out |
| Google Gemini | AI report review | The reported message and the conversation around it (names, text, images, GIFs, videos, stickers, link previews), the server rules, and anonymised past case reasons with no names or IDs |
| Groq (Whisper) | Voice Moderation | Speech audio from the voice channel the Bot is in |
| Google Text-to-Speech | Voice Moderation | The announcement read out when someone is punished, which includes their name |

These services handle data under their own privacy policies. All AI features are off until turned on in `/config_ai`, and Voice Moderation is off until turned on in `/config_voice_moderation`.

---

## 5. Discord Permissions and Intents

The Bot requests the following privileged gateway intents from Discord:

- **Message Content:** for message logging, reporting, leveling, AI chat, and the other features above
- **Server Members:** for welcome messages, roles, backups, Member of the Week, and moderation
- **Presence:** only for Status Rewards, to see whether a member's custom status has an invite to the server in it

The Bot only joins voice channels when Voice Moderation is on.

---

## 6. Data Storage and Security

- Data is stored in SQLite database files on the machine that hosts the Bot. Each server's data is kept in a separate file.
- Some data is also posted in Discord itself as part of a feature, for example log messages, case evidence threads, ticket logs, and reports. That data is kept by Discord and can be deleted by server staff.
- Access to the host machine and the database files is limited to the bot operator.
- The Bot's console output may show server names, server IDs, and sometimes user or role IDs, for example when an error occurs. This is used only for troubleshooting.

No method of storage or transmission is completely secure. We take reasonable steps to protect stored data but cannot guarantee absolute security.

---

## 7. Data Retention

| Data | How long it is kept |
|---|---|
| Message cache and purge records | 7 days |
| AI usage records | 8 days |
| Status rewards | Until the role is removed or you leave the server |
| AI memories | Until you ask the AI to forget them or staff delete them |
| AI blacklist | Kept while the Bot is in the server |
| Weekly activity totals | Deleted at each server's weekly reset (Sunday 00:00 UTC unless the server changes it) |
| Open voice sessions | Deleted when you leave voice |
| Voice audio | Only in memory, gone within minutes. Flagged clips stay in the evidence thread until staff delete it. |
| Server backups | The 10 most recent backups are kept |
| Moderation cases, appeals, reports, tickets, leveling, giveaways, partners, daily message counts, member activity, reaction offenses | Kept while the Bot is in the server, or until removed by staff |
| Server configuration | Kept while the Bot is in the server, or until changed by staff |
| In-memory data (AI chat history, invites, interactions) | Discarded when no longer needed, and always on restart |

Turning a feature off does not delete its data. If the Bot is removed from a server, that server's stored data is not deleted automatically. A server owner can request deletion at any time (see Section 9).

---

## 8. Data Sharing

We do not sell, rent, or trade your information. Outside of the services in Section 4, it is not shared with third parties.

Information may be visible to others as a natural part of using the Bot inside Discord. For example:

- Moderation actions, edited and deleted messages, reports, voice evidence, and ticket logs are posted to staff channels.
- Level-ups, leaderboards, Member of the Week, giveaway winners, crate claims, and welcome messages are posted publicly.
- Staff can view moderation cases with `/modlogs`.

All Bot activity passes through Discord, which processes data under its own Privacy Policy and Terms of Service. We are not responsible for Discord's practices.

We may disclose information if required to do so by law or in response to a valid legal request.

---

## 9. Your Rights and Choices

Depending on where you live, you may have rights over your personal data, including the right to:

- **Access:** ask what data the Bot holds about you
- **Correction:** ask for inaccurate data to be corrected
- **Deletion:** ask for your data to be deleted
- **Objection or restriction:** ask that your data not be processed

To make a request, contact us using the details in Section 13. Please include your Discord user ID and, if relevant, the server ID. We will respond within a reasonable time, and within any period required by applicable law.

Other choices:

- **Members:** you can appeal moderation cases with the button the Bot sends you.
- **Server owners:** you can turn any feature off with `/config_features`, remove the Bot at any time, and request deletion of all of your server's data.
- **Server staff:** you can revoke cases with `/revoke`, change settings, and delete log messages and evidence threads in Discord.

---

## 10. Legal Basis for Processing (EEA/UK Users)

Where the GDPR or UK GDPR applies, we process data on the basis of **legitimate interests**: providing the Bot's features, including moderation and safety features, to the servers that have chosen to add it. You may object to this processing at any time by contacting us.

---

## 11. Children's Privacy

The Bot is intended for use on Discord, which requires users to be at least 13 years old (or the minimum age of digital consent in your country). We do not knowingly collect information from anyone under that age. If you believe a child has provided information through the Bot, contact us and we will delete it.

---

## 12. Changes to This Policy

We may update this Privacy Policy from time to time, for example when features are added or changed. The "Last updated" date at the top shows when it was last revised. Continuing to use the Bot after changes take effect means you accept the updated policy.

---

## 13. Contact

For questions, concerns, or data requests about this Privacy Policy or the Bot, contact:

- **Discord:** @thefrogfunyt
