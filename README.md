# No Chat Restrictions for Horizon

Lets you use chat and multiplayer even if your Microsoft account settings switch them off.

This is an unofficial port of the Fabric mod **[No Chat Restrictions](https://modrinth.com/mod/no-chat-restrictions)** by **Aizistral** to [Horizon](https://playhorizon.dev), the Rust rewrite of Minecraft: Java Edition. The idea, the design and the original code are theirs. They don't make, endorse or support this port, so please report problems with it [here](https://github.com/ItsTheLemon/horizon-no-chat-restrictions/issues) and not to them.

| The original mod | |
| --- | --- |
| Download (Fabric) | <https://modrinth.com/mod/no-chat-restrictions> |
| Source code | <https://github.com/Aizistral-Studios/No-Chat-Restrictions> |

![Chat works as normal](screenshots/sent.jpg)

## What it does

- **Chat stays usable** when the account's settings would hide or block it.
- **Multiplayer stays usable** when the account's settings would grey it out.
- **Nothing to set up.** Two switches in a small config file.

## How to use it

Put it in and play. The switches are in `config/NoChatRestrictions.json`.

## Screenshots

All taken in game with this port.

| ![Typing a message](screenshots/typing.jpg) |
| --- |
| Typing a message |
| ![Chat settings](screenshots/chat_options.jpg) |
| Chat settings |

## Good to know

- It only lifts checks in your own game. It doesn't get around a server's bans, mutes or rules.
- A ban notice that was already waiting can still show once.

## Install

You need **Horizon Nightly 2026-12-24 (`ee172b7`) for Minecraft 26.4.1**. The mod hooks into the game's own code, so each release works on the exact Horizon build it names.

1. Download `nochatrestrictions-1.4.0-horizon.1.hmod` from the [latest release](https://github.com/ItsTheLemon/horizon-no-chat-restrictions/releases/latest).
2. Put it in the `horizon-native-mods` folder of your instance and turn it on in the Horizon launcher.
3. Start the game. The launcher builds the mod and asks you to allow native code. Native mods run with your user rights, so only allow ones you trust. All the source is here to read.

To build it from this folder: `horizon-launcher native-build path/to/horizon-no-chat-restrictions`

## Credits and licence

- **No Chat Restrictions** by Aizistral, WTFPL. 
- Horizon port by [ItsTheLemon](https://github.com/ItsTheLemon), written with the help of AI (Claude).

This port is released under **WTFPL**, the original's licence: [LICENSE](LICENSE). The icon is cut from a screenshot of this port and isn't the original's logo.

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.
