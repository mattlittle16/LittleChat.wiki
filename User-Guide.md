# User Guide

Everything you need to know to use LittleChat day-to-day.

---

## Logging In

LittleChat uses your organisation's identity provider (e.g. Authentik, Keycloak, Auth0). Click **Sign in** and you'll be redirected to your IdP. No separate LittleChat password is needed.

If this is your first time, the **onboarding wizard** will guide you through setting up your profile.

---

## The Sidebar

The left sidebar contains:

- **Topics** — Grouped sections of channels. Drag channels to reorder them within a group.
- **Channels** — Public rooms you've joined. New users start in General only; browse and join others via the topic browser.
- **Direct Messages** — Private one-on-one conversations.

### Creating a Channel

Click the **+** next to **Channels** in the sidebar. Give it a name. The new channel is public — other users can discover and join it via the topic browser.

### Starting a DM

Click the **+** next to **Direct Messages** and select a user. The conversation is private between you two.

### Deleting a DM

Hover over a DM in the sidebar to reveal the **✕** delete icon and click it to remove the conversation.

---

## Messaging

### Writing a Message

The message box at the bottom supports **inline markdown**. Type normally or use markdown syntax:

| Syntax | Result |
|---|---|
| `**bold**` | **bold** |
| `*italic*` | *italic* |
| `` `code` `` | `code` |
| `# Heading` | Heading |
| `- item` | Bullet list |
| `[link](url)` | Hyperlink |

Switch between **Write** and **Preview** tabs to see how your message will look before sending.

Press **Enter** to send. Use **Shift+Enter** for a new line.

### Editing a Message

Hover over any of your messages to reveal the action pill, then click **Edit**. Make your changes and save.

### Deleting a Message

Hover over any of your messages to reveal the action pill, then click **Delete**. Deletion is permanent.

### Quoting a Message

Hover over any message and click the **quote** icon in the action pill. Your reply will appear with the quoted message above it.

### Highlighting a Message

Hover over a message and click the **star** icon to highlight it. Highlights are visible to everyone in the room and appear in the Highlights view. You can highlight messages in both topics and DMs.

### Bookmarking a Message

Hover over a message and click the **bookmark** icon to save it for personal reference. Bookmarks are private — only you can see them. Access all your bookmarks from the **Bookmarks** entry in the sidebar.

---

## File Attachments

Click the **paperclip** icon in the message toolbar to attach a file. Images and videos display inline in the chat. Other file types appear as a download link.

- Maximum file size: **200 MB per message**
- Supported inline: images (JPEG, PNG, GIF, WEBP, HEIC) and videos (MP4, MOV, WEBM)

---

## Emoji Reactions

Hover over any message to reveal the **emoji** button. Click it to open the emoji picker and react. Click an existing reaction badge to add your own vote to it.

---

## @Mentions

Type `@` followed by a username to mention someone. They'll receive a notification and the message will appear highlighted for them.

---

## Notifications

The **bell icon** in the top bar shows your unread notification count. Click it to see recent mentions and emoji reactions on your messages.

---

## Search

Click **Search** in the top bar (or press the search shortcut) to search across all channels. DMs are excluded from search results.

---

## Your Profile

Click your avatar or name to open your profile. From here you can:

- Upload a profile photo (cropped to a circle)
- Update your display name

---

## Theme

LittleChat supports **light** and **dark** themes. Toggle using the theme button in the top bar. Your preference is saved in the browser.

---

## Highlights

Click the **Highlights** button (star icon) in the topic or DM header to open the highlights panel. This shows all starred messages in that room, newest first.

To highlight a message, hover over it and click the **star** icon in the action pill. Click again to remove the highlight. Highlights are shared — everyone in the room can see them.

---

## Bookmarks

Click **Bookmarks** in the sidebar to open your personal bookmarks. Bookmarks are private — only you can see them, across all rooms.

To bookmark a message, hover over it and click the **bookmark** icon in the action pill.

---

## Daily Digest

Click **Daily Digest** in the sidebar to see a per-room summary of recent activity: highlighted messages, poll results, and notable conversations from the past 24 hours.

---

## Polls

Anyone can embed a poll in a message. Use the **poll** button in the message toolbar to create one. Choose a question, add options, and select single or multi-choice voting.

Poll results update live as votes come in. You can change your vote any time before the poll closes.

---

## Link Previews

When a message contains a URL, LittleChat automatically fetches an unfurl preview (title and description) and displays it below the message. Previews load in the background and do not delay message delivery.

---

## Navigation & URLs

The browser URL reflects where you are in the app:

| Location | URL |
|---|---|
| A topic | `/topics/general` |
| Topic highlights | `/topics/general/highlights` |
| A direct message | `/dm/username` |
| Bookmarks | `/bookmarks` |
| Daily Digest | `/digest` |
| Notifications | `/notifications` |
| Admin panel | `/admin/users` |

Reloading the page returns you to exactly where you were. Sharing a URL with another user will take them directly to that topic or panel (subject to access permissions).

---

## App Updates

When a new version of LittleChat is deployed, a banner appears at the top of the page. Click **Reload** to get the latest version. Your messages and data are unaffected.
