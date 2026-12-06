---
name: himalaya
description: Use when reading, searching, sorting or sending email from the terminal with the Himalaya CLI, including replies, forwards, attachments, flags and moving messages between mailboxes.
---

# Himalaya email CLI

Written for Himalaya 3.0. On another version, check `himalaya <command> --help` first; 3.x replaced the 2.x search grammar and JSON shapes.

If the command is missing, install it:

```bash
mise use -g github:pimalaya/himalaya
```

## Account setup

`himalaya account list` shows the configured accounts. Without one, write `~/.config/himalaya/config.toml`; the release archive ships every key in `share/doc/himalaya/config.sample.toml`. For Gmail, with an app password:

```toml
[accounts.gmail]
default = true
email = "user@gmail.com"
imap.server = "imaps://imap.gmail.com:993"
imap.sasl.plain.authcid = "user@gmail.com"
imap.sasl.plain.passwd.command = ["secret-tool", "lookup", "account", "gmail"]
smtp.server = "smtps://smtp.gmail.com:465"
smtp.sasl.plain.authcid = "user@gmail.com"
smtp.sasl.plain.passwd.command = ["secret-tool", "lookup", "account", "gmail"]
```

The password stays out of the file: the user stores it with `secret-tool store --label=himalaya account gmail`. A keyring lookup needs an unlocked desktop session, so a service started before login can't read it. Finish with `himalaya account check`.

A 2.x config loads unless it holds a key 3.x dropped (`table` and `*-color` keys, `envelope.list.datetime-relative`, an `m2dir` block) or marks several accounts `default`: the load error names the key and line. Every default path (`$XDG_CONFIG_HOME/himalaya/config.toml`, `~/.config/himalaya/config.toml`, `~/.himalayarc`) is merged, `HIMALAYA_CONFIG` is ignored, and `-c` takes one path per flag.

## Rules

- Confirm with the user before sending, replying, forwarding, moving, deleting or changing flags. Show the recipients, subject, body and attachments first.
- Never resend after a failed send without reading the receipt. Exit 3 with `"sent":true` means the message went out and only a follow-up (saved copy, `answered` flag) failed.

## Reading

Reading leaves the seen flag alone unless you pass `--seen`.

```bash
himalaya --json mailbox list
himalaya --json envelope list -m inbox -s 20 | jq -c '.envelopes[] | {id, from: .from[0].email, subject, date}'
himalaya message read 42
himalaya --json attachment list 42
himalaya attachment download --dir "$PWD/downloads" 42 4
```

`-m` takes an alias, a role (`sent`, `trash`, `junk`) or the raw name from `mailbox list`. Attachment ids are MIME part ids from `attachment list`, not positions. `attachment download --stdout` writes one part to stdout.

IDs belong to a mailbox and change when a message moves. List again before reusing an old ID, and confirm a move by the `messageId` field.

JSON keys are camelCase. A command that fails on some items still prints the rest, lists the failures under `errors` with a `code`, and exits 3.

## Searching

`envelope list` takes no query. Use `envelope search`; its `--help` documents the grammar: bare words search the whole message, fields are `field:value` (`from:`, `to:`, `with:`, `subject:`, `body:`, `is:unread`, `tag:`, `mid:`), terms are ANDed, with `or`, `not`/`-` and parentheses. Dates take a day, a range `a..b` open on either side, or an amount back from now (`3d`, `2w`).

```bash
himalaya --json envelope search 'date:2026-09-01.. (subject:"acme corp" or body:"acme corp")' --sort newest-first
```

A clause the backend can't answer fails `search-unsupported`. IMAP has no `has:attachment`: run `envelope list --has-attachment` and filter `hasAttachment`. `himalaya account capability` lists what the account supports.

## Changing the mailbox

```bash
himalaya message move --from inbox --to Archive 42
himalaya flag add --flag seen 42
himalaya message delete 42
```

`message delete` moves to Trash. Run on a message already in Trash, it deletes permanently.

## Sending

`message compose`, `reply` and `forward` print a draft without sending it. Under `--json` the draft is `{from, to, cc, bcc, subject, date, messageId, body, attachments}` you can show for review. Once approved, rerun the same command with `--send`.

```bash
himalaya --json message compose --to a@example.com --subject 'Follow-up' --body-file body.txt --attach cv.pdf
himalaya --json message reply 42 --body 'Thanks, Tuesday works.'
himalaya --json message reply 42 --body 'Thanks, Tuesday works.' --send
```

`reply --all` adds the other recipients to Cc. `forward` carries the source's attachments unless `--no-attachments`.

A send keeps no copy unless `--save <mailbox>` or `message.send.save-copy` asks for one. Gmail and Microsoft Graph file sent mail themselves, so don't save there.

## Troubleshooting

```bash
himalaya account check
himalaya --log-level debug --log-file /tmp/himalaya.log envelope list
```

Debug logs hold message metadata, so keep them private.
