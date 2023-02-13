# Permission Overview

In this page we look at who can run which commands. This is important to not cause any data leaks or unwanted actions through the bot.

## Everyone

These commands are seen as non-critical and can be run by everyone.

- `hub register`
- `help`
- `ping`
- `changelog`
- `about`

## Manage Channels - Permission

These commands require Manage Channels permissions by the user.

- `hub join`
- `hub leave`

## Hub Owner

A hub owner is the user that created the a hub.

- `hub delete`

## Owner

Only the owner of the bot can run these commands as they are highly critical.

- `eval`
- `adminbroadcast`
