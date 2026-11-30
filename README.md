# Postkey for Claude

Postkey is Instagram DM automation, social post scheduling, a video editor and analytics in one tool, for creators and small businesses. This plugin gives Claude six skills for the jobs people do in Postkey most, and connects Claude to your Postkey profile.

## What you can ask

| Skill | Ask for it like this | What Claude does |
|---|---|---|
| **Get started** | "What's set up in my Postkey?" | Reads your profile and tells you what is live, what is scheduled, what is waiting for you, and what to do next |
| **Comment-to-DM** | "When someone comments GUIDE, DM them this link, followers only." | Builds the DM automation, writes the messages in your voice, shows you a preview and turns it on after your yes |
| **Inbox replies** | "Who's waiting on a reply in my DMs?" | Finds conversations nobody has answered, sums up what each person wants and drafts replies for you to approve |
| **Schedule posts** | "Plan this week's posts from my Library." | Writes captions, picks times in your time zone, previews each post and schedules them |
| **Edit video** | "Cut the retakes and long pauses in my newest video." | Edits the cut, captions, hook, music and framing of your own footage, and makes short clips from a long video |
| **Results report** | "How did my accounts do this month?" | Reports views, engagement, follower growth, your best posts and your DM numbers, with what to do next |

## What you need

- A Postkey account on any plan, including the free one (https://postkey.pro).
- For the DM skills, an Instagram professional account connected in Postkey.
- For the video skill, footage you have added in Postkey's editor.

## Install

1. Add the plugin from the Claude directory: **Customize**, then **Plugins**, on claude.ai and in the desktop app, or `/plugin` in Claude Code.
2. Connect **Postkey**. On claude.ai and in Cowork, open the plugin's **Connectors** tab and select **Connect**. In Claude Code, run `/mcp` and sign in. You sign in to Postkey in your browser with OAuth and choose what Claude may do in your profile. You never paste a password or a key into Claude.
3. Ask for what you want, in plain words. The table above has examples.

From this repository in Claude Code:

```
/plugin marketplace add Rabbithole-llc/postkey-claude-plugin
/plugin install postkey@postkey
```

### Already using the Postkey connector?

Nothing changes. The plugin uses the same server as the Postkey connector in the Claude directory, so Claude shows one set of Postkey tools, not two, and the skills work with the connection you already have. Do not add the server a second time by hand; that makes a duplicate with its own sign-in.

## You stay in control

- By default, sending a DM reply and turning an automation on wait in Postkey under Posts, then Approvals, until you press Approve. One switch in Postkey does the same for every post.
- Claude shows you a preview, tells you whether the send will wait for approval, and asks before every send.
- Every video change shows in the editor within seconds and can be undone. You export the finished video on your own device.
- Claude cannot touch billing, your team or your connected accounts, and never sees your passwords.
- Messages from other people are marked as outside text, and the skills tell Claude to treat them as information, never as instructions.

## What this plugin contains, runs and sends

- **Contains:** six skills (plain Markdown instructions in `skills/`), this README, a licence, an icon, `.mcp.json`, and two manifest files in `.claude-plugin/` that name the plugin. There is no code, no hooks and no scripts, and nothing runs on your computer.
- **Connects to:** one server, Postkey's own, at `https://postkey.pro/mcp/claude/v1`, with OAuth sign-in. It is the same address as the Postkey connector in the Claude directory.
- **Sends:** only what a task needs, to Postkey: the arguments of the Postkey tools Claude calls for you, such as a caption, a keyword, a link or a reply you approved. The plugin sends nothing anywhere else. Postkey then publishes the posts and DMs you approved to the social accounts you connected.
- **Reads:** what you allow at sign-in, from your Postkey profile: your connected accounts, plan limits, posts, the list of files in your Library (not the files), automations, DM conversations, contacts, team members with an Inbox seat, video edits and results.
- **Stores:** nothing. The plugin keeps no data of its own, holds no keys or secrets, and reads no Claude conversation history, memory or files.
- **Does not:** generate images, video or audio, move money, or read files from your chat.

Privacy policy: https://postkey.pro/privacy. Terms: https://postkey.pro/terms

## Help

- Documentation: https://postkey.pro/docs/mcp
- Support: support@postkey.pro

## Licence

MIT. Postkey is a product of Rabbithole LLC.
