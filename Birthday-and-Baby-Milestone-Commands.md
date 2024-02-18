![image](https://github.com/calebdinsmore/angela-lansbury-9000/assets/8718319/3053489e-2f47-4fc7-a4b0-b0258a24d5a9)

These commands enable server members to enter multiple birthdays they want to be announced and celebrated (e.g. their own, their babies', etc.).

# Commands available to all members by default

## /birthday add

Add a birthday.

**Arguments:**

* `name`: The name of the person being celebrated.
* `date`: The date of the birthday (in YYYY/MM/DD format).

## /birthday remove

Remove a birthday you've added.

**Arguments:**

* `name`: The name of the birthday you wish to remove. Must match the name of a birthday you've added exactly.

## /birthday list

List the birthdays added by any member in the server.

**Arguments:**

* `user`

## /birthday upcoming

List upcoming birthdays within the month.

# Commands available only to members with Manage Server permissions (by default)

## /birthday-admin config

Configure the birthday module (**you must do this for birthdays to post**).

**Arguments:**

* [Optional] `birthday_channel`: The channel birthday announcements should be posted in. Make sure Angela can see and send messages in this channel.
* [Optional] `baby_month_milestone_channel`: The channel baby month milestones should be posted in. Make sure Angela can see and send messages in this channel.

## /birthday-admin add

Enables admins to add birthdays on behalf of other server members.

## /birthday-admin remove

Enables admins to remove birthdays of other server members.
