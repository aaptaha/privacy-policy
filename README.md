# Aaptaha respects a server's privacy!

*Throughout this policy, the word "Aaptaha" shall mean, depending on the context, either the bot / service, or its developer.*

*Aaptaha is [required by Discord](https://discord.com/developers/docs/legal), and by the law in many places, to have a privacy policy. This policy applies to everyone who uses Aaptaha, and to members of servers that have Aaptaha. The latest version is always at https://github.com/aaptaha/privacy-policy.*

*This policy covers only the Aaptaha bot run by its developer (Discord application ID 583897295267954697). Aaptaha's [source code](https://github.com/aaptaha/seva) is public, so you can check what it does with data. Copies of Aaptaha run by others are not covered by this policy.*

---

## In short

- Aaptaha stores only what its features need to work: mostly numeric Discord IDs (of users, servers, channels, roles and messages), server settings, and economy balances.
- Aaptaha never asks for your real name, email, phone number, or any other real-world information.
- The data is used only to run Aaptaha. **It is never sold, never used for advertising or marketing, and shared only as described below.**
- Server admins can delete all of a server's data, and anyone can ask for their own data to be deleted (see [Your rights](#your-rights)).

---

## Contact

Aaptaha is made and run by one developer in India. For any question, request or complaint about privacy, email the developer at [aaptaha@gmail.com](mailto:aaptaha@gmail.com). You can also message the developer in [Aaptaha's support server](https://discord.gg/XEzy2Y5).

---

## What Aaptaha stores

Aaptaha creates a small database for each server it's in. Unless said otherwise below, data is kept until the server's database is deleted (see [Your rights](#your-rights)). Removing Aaptaha from a server does not delete it.

| What | Why | How long |
| --- | --- | --- |
| Server settings set by the admins: mute role, board settings (emoji, number of reactions, channel), debate channel and moderator role, welcome message (channel, text, title, image link), and whitelisted channel IDs. | To make those features work. | Until changed or turned off. |
| Economy: the user ID and balance of each member (bots excluded). An entry is made for every member when Aaptaha joins a server, and for every member who joins after that, even if they never use economy commands. | For economy commands like `balance`, `daily`, `give` and `leaderboard`. | Leaving the server doesn't remove it. |
| Mutes: the roles a member had when muted with `mute`. | To give them back on `unmute`. | Deleted on `unmute`. If the member leaves while muted, it's kept so that they're muted again if they rejoin. |
| Anyboard: IDs of the messages it has posted. | So that it doesn't post the same message twice. | |
| Debates: for each message in a debate, the author's display name and user ID, the text, its edits, and links to its attachments. | To make the file of the debate, which is sent at the end. Every participant is told about this in the `debate` command's help. | Deleted when the debate ends. |
| Command cooldowns: which user, channel or server used a command, and when. | Saved when Aaptaha restarts, so that cooldowns keep working and prevent spam. | Until the cooldown is over. |

When enough people react to a message, `deletboard` and `anyboard` repost it (its text, images, author's name and avatar, and a link to it) in the channel the admins picked. This stays on Discord like any other message.

Aaptaha also keeps some data only in memory, which is lost when it restarts. This includes what Discord sends it (like member lists), rate limits, and the state of commands that are running. For example, `copy_emojis` remembers the ID of the server you're copying emojis to, for up to an hour. Aaptaha is built using the [discord.py library](https://github.com/Rapptz/discord.py), so check out the library's documentation for in-depth technical information on its cache.

---

## What Aaptaha reads

Discord sends Aaptaha the messages in the channels it can see. Aaptaha reads them only to find commands meant for it (messages starting with its prefix, or pinging it), and does not store them, except as described in this policy (debates and logs). It also gets each server's member list, which it uses for commands like `user` and to make economy entries, and the reactions on messages, which it uses for boards.

---

## Logs

Aaptaha logs its __**own**__ working, so that its developer can find out why it failed or crashed, and fix it. The logs include:
- Errors, warnings, and technical details of its working. These can include the messages Aaptaha sends, and the data it gets from Discord to run a command (for example, a message someone reacted to for a board).
- When a command fails because of a bug: the text of that command, and the error. This is also posted in a private channel in Aaptaha's support server, which only its developer can see.

**Other than the above, Aaptaha does NOT log anyone's messages.**

Logs are kept only as long as they're needed to find and fix problems, and are deleted regularly.

---

## Other services

- **Discord:** Aaptaha works through Discord, so all of the above passes through Discord, and [Discord's privacy policy](https://discord.com/privacy) applies to it as well.
- **Wikipedia:** `wiki` sends your search text to Wikipedia, which is run by the Wikimedia Foundation. Your Discord account details are not sent.
- **Links you give:** for commands which take a link (like `add_emoji`, `say` and `welcome`), Aaptaha opens it to check or download it. That website sees Aaptaha's server, and not you.
- **Bot lists:** Aaptaha tells top.gg, discordbotlist.com, discord.bots.gg, bots.ondiscord.xyz, discordextremelist.xyz and discords.com the number of servers it's in. Nothing else is sent.

---

## Your rights

- **Server admins** can delete the server's whole database in one go with the `delete_db` command (check its help first). This also deletes everyone's economy balances there, and some commands won't work until it's recreated using the `recreate_db` command. Since removing Aaptaha doesn't delete the database, use `delete_db` before removing it, or ask the developer later.
- **Anyone** can ask the developer (see [Contact](#contact)) to see, correct or delete the data Aaptaha has about them. You will get a reply within 30 days. Deleting your data also resets your economy balances.
- If you are not satisfied with the reply, you can complain to the data protection authority of your country. In India, that's the Data Protection Board of India.

---

## Children

Aaptaha is meant for people who are allowed to use Discord under [Discord's Terms of Service](https://discord.com/terms). Aaptaha does not ask for anyone's age.

---

## Security

Only Aaptaha's developer can access its data and logs. Still, no system can be guaranteed to be 100% secure. If a data breach affects your data, the developer will inform those affected, and the authorities where the law requires it. If you find a security problem, please report it privately to the developer (see [Contact](#contact)).

What you post on Discord is up to you. Aaptaha is not responsible for what other users post, or for how a server's admins set it up (for example, which messages a board reposts).

---

## Legal

Aaptaha is obliged to respond to legal requests and warrants (including requests for data sharing) under the laws and jurisdiction of Republic Of India. To the extent allowed by law, the Courts at Delhi, India shall have exclusive jurisdiction over any disputes.

This privacy policy can change. Changes are effective as soon as they are posted here, and significant changes will also be announced in the support server. You should check this page regularly to stay up-to-date. Your continued use of Aaptaha after a change is posted means that you accept the updated privacy policy.
