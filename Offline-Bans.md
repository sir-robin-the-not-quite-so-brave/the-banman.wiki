# Overview

This will guide you to apply offline bans in Chivalry: Medieval Warfare.

# The procedure

Some of this is specific for Sneaky Monkeys.

1. Make sure the server is (near) empty as it will have to be stopped
1. Announce in the **#server-console-💬** Discord channel that you're taking the
   console (but make sure it's not already taken)
1. Stop the server from the **Server control** page
1. Go to the **File manager** page and select the file
   `Config/PCServer-UDKGame.ini` for editing
1. Edit and save the file as described below
1. Start the server from the **Server control** page
1. Go to the **Status** page and make sure it started back (normally takes 10-20
   seconds)
1. Announce in the **#server-console-💬** Discord channel that you're done with
   the console.

# Offline ban cases

You can get the list of offline bans by issuing the command `list-bans -f ini`
in the **#bancave** Discord channel.

## Adding new offline bans

This is the easiest case. Just copy the ban line and paste it under the
`[AOC.AOCAccessControl]` section. Make sure it's on a line of its own.

## NetID bans

The bot detects these bans and automatically adds an offline ban for them. The
info from the above command looks like this:

![NetID ban](img/net-id-ban.png)

NetID bans are stored in the `[Engine.AccessControl]` section near the top of
the file. Each such ban takes 2 lines, as shown in the picture, and you need to
remove both.

Then copy the replacement text and paste it under the `[AOC.AOCAccessControl]`
section. Make sure it's on a line of its own.

*Hint:* If you need to replace several NetID bans, you can remove all of them in
one step.

## Replacing an existing ban

This is the rarest case. It happens when there's an existing *normal* ban, which
an admin wants replaced. Maybe because they want a shorter or longer ban, or
because they want to change the ban message.

The ban looks like this:

> Replace previous ban for `NetId=(Uid=(A=23893892892,B=17825793))` with
>
> *The new ban line*

Just copy the `NetID=(...)` part and search for it in the file (*Ctrl+F* in the
browser). Then replace the whole line with *the new ban line*. Again, make sure
it's on its own line.
