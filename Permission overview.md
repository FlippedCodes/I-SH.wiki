# Permission Overview

In this page we look at who can run which commands. This is important to not cause any data leaks or unwanted actions through the bot.

## Everyone

These commands are seen as non-critical and can be run by everyone.

- `hub register`
- `hub list`
- `hub listservers`
- `help`
- `ping`
- `changelog`
- `about`
- `report`
- `tos`

## Manage Channels - Permission

These commands require Manage Channels permissions to run.

- `hub join`
- `hub leave`

## Ban - Permission

These commands require Ban Members permissions to run.

- `blockuser add`
- `blockuser list`
- `blockuser search`
- `blockuser remove`

## Hub Owner

A hub owner is the user that created the a hub.

- `hub rename`
- `hub kick`
- `hub transfer`
- `hub delete`

## Owner

Only the owner of the bot can run these commands as they are highly critical.

- `eval`
- `broadcast`
