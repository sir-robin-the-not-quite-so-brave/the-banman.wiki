# Overview
The Banman is a Discord bot, designed to help managed bans for Chivalry: Medieval Warfare.

It periodically reads the current bans from the configured Chivalry server and updates its database. The bot also converts "strange" symbols and alphabets to latin ones. This is called transliteration.

## Commands

The bot is configured to respond either to messages on the **#bancave** channel, beginning with `!bm`, or to direct messages by admins. When doing the latter one doesn't have to use the `!bm` prefix.

There is a `help` command which currently shows this:

```
Chivalry Ban Manager

Usage: !bm [COMMAND]
Commands:
  guide       User guide
  ping        Ping the bot
  profile     Show the canonical Steam profile URL
  log         Show ban log
  search      Search the bans database
  wanted      List player mentions in the watch-list channels
  add-ban     Add an offline ban
  remove-ban  Remove an offline ban
  list-bans   Show the offline bans
  help        Displays help information about the specified command
```

It can also give help for specific command. E.g `!bm help help`:

```
Displays help information about the specified command

Usage: !bm help [COMMAND...]

When no COMMAND is given, the usage help for the bot is displayed.
If a COMMAND is specified, the help for that command is shown.

      [COMMAND...]   The COMMAND to display the usage help message for.
```

## Player profile

The bot can identify players by several means:
 - steamID (e.g. `STEAM_0:0:61887661`)
 - steamID3 (e.g. `[U:1:123775322]`)
 - steamID64 (e.g. `76561198084041050`)
 - full profile URL (e.g. `https://steamcommunity.com/profiles/76561198084041050/`)
 - custom URL (e.g. `robin-the-not-quite-so-brave`)
 - full custom URL (e.g. `https://steamcommunity.com/id/robin-the-not-quite-so-brave`)

You can use the command `!bm profile url-or-id` to retrieve a link to the player's steam profile (+ some more info).

Note, that players can change their custom URLs and some use that to try to hide themselves. That's why the bot internally uses the steamID64.

## Ban history

There are several commands for searching the ban history:
 - By player ID using the command `!bm log url-or-id`. E.g. `!bm log 76561198084041050`.
 - By date using the command `!bm log yyyy-mm-dd`. E.g. `!bm log 2021-04-01` for bans made on 1st of April, 2021. It also supports typing `today` or `yesterday` instead of date.
 - By free text using `!bm search <query>`. E.g. `!bm search haich`. Type `!bm help search` to see some examples, or `!bm search -t` to get a link to a tutorial for more advanced queries.

Note, that I started gathering ban info on 2018-03-28, so older bans might not be there.

## Offline bans

Normally, to ban a player in chivalry, both the admin and the player must be in the game. However there are many situations where this hard to happen or just impractical. For example we can receive report with proof about player misbehaving. Or they may have left the game when they saw the admin logging in. What's worse, they may change their name so it's harder to recognize them.

In these cases we can add the so-called offline bans. These are bans that are added by directly editing a configuration file while the server is offline. All you need is:
* the player ID
* how long the ban should be
* ban reason
* (and access to the server console so you can stop the server, edit the file and start the server)

Since the offline bans need to be applied while the server is stopped, it's better to that when it is empty. And so, we had the following workflow: I would get requests for offline bans, which I'd have to keep up somewhere so I can apply them when the server is empty, usually in the mornings.

### How the bot can help?

The bot manages the list of requested bans. Any admin can request an offline ban by using the command `add-ban`. For example, let's say that we want to ban player with ID 66561198084041050 (I'm using a fake ID here) for misbehaving. We can do that with

```
!bm add-ban 66561198084041050 P7D misbehaving! make next ban permanent`
```

This will add a *request* for ban for 7 days for the specified player. The ban reason will be "misbehaving! make next ban permanent - admin", where *admin* is the discord name of the admin who issued the command.

We can see the current list of requested offline bans with:

```
!bm list-bans
```

And if we decide to remove a requested ban we can do so with `!bm remove-ban 66561198084041050`.

### But wait! Are they really banned?

Well, no, not really. These commands just handle a list of requested bans. To apply them one has to stop the chivalry server, edit the appropriate configuration file, save it, and start the server. The bot won't do any of these things.

But it can still help! If you use the command

```
!bm list-bans -f ini
```

the bot will show the information about the offline bans in a way that can be copied and pasted to the configuration file. And if the offline ban replaces an existing ban it will show how to find and remove the old one.

The bot will also detect when a requested offline ban was applied and will automatically remove it from the list.

Here is a small guide how to [apply the offline bans](https://github.com/sir-robin-the-not-quite-so-brave/the-banman/wiki/Offline-Bans).

## Handling broken NetID bans

The "broken NetID bans" are the ones that are made through the Chivalry menu instead of using the console commands. They are "broken" because:
* One cannot specify a duration: they are only permanent
* They loose the ban message
* They can only be removed by editing the config file (see [offline bans](#offline-bans)).

So it's not good to use them, but sometimes they are the only option. E.g. if the player name contains only strange symbols and characters, which the admin cannot type in the console.

The bot detects such bans and converts them to 7-day offline ones. These still need to be applied like the rest of the offline bans.

One can replace the default with the `add-ban` command. E.g.:

```
!bm add-ban -f 66561198084041050 P0D Speed hacks. Perma!
```

The `-f` option will force the ban to be replaced. Without it the command will fail, because there is an existing offline ban.

## Watch-list channels

The bot also monitors the channels **#watch-list-💬** and **#report-evidence-🔎** for mentions of profile URLs. 

One can search for previous mentions using:

```
!bm wanted 76561198001320989
```

This will produce links to all the recorded mentions of the specified player, along with who mentioned them, when and on which channel.

Note, that only full URLs like `https://steamcommunity.com/profiles/76561198084041050` or `https://steamcommunity.com/id/robin-the-not-quite-so-brave` are recognized when mentioned in the channel, but you can use all the supported `id-or-url` options when searching.
