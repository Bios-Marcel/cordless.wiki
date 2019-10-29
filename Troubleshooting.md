This page shows some well known problems and their solutions, workaround or explanations.

## Shortcuts don't work correctly

A common reason is, that your <kbd>Caps Lock</kbd> key is activated. Sadly cordless can't differentiate between <kbd>Shift</kbd> an <kbd>Caps Lock</kbd>, so make sure you aren't activating it by accident.

Another common reason is, that your terminal emulator is capturing specific key combinations instead of forwarding those to cordless.

This can be solved by doing one of the following:

* [Changing the shortcuts in cordless](
In order to see the full documentation for the configuration, check out the `man configuration` command within cordless.)
* Reconfiguring your terminal emulator to not register the shortcuts that you need for cordless
* [Getting a different terminal emulator](https://github.com/Bios-Marcel/cordless/wiki/What-Terminal-should-you-use%3F)

## Can't login as a Bot

If you want to log in as a bot, you need to provide the characters `Bot ` infront of your token, since this is a Discord API requirement and there is no way to differentiate between a normal token and a bot token.

## Emojis don't work

Sadly, emojis aren't support by all terminals. On Windows you'll generally not be able to see emojis and even have some rendering issues, since it doesn't support UTF-8. There's really not much you can do about it. Microsoft is currently working on a new terminal over at https://github.com/Microsoft/Terminal. Maybe this is gonna help you when it's done.

For the Linux and MacOS users, I can only recommend to try out which terminal works best for you.

*See https://github.com/Bios-Marcel/cordless/wiki/What-Terminal-should-you-use%3F*