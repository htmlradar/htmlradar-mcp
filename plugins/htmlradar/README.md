# HTMLRadar for Claude Code

HTMLRadar turns a web-page document into a link you control: only the people you choose can open it, you see who read it and which sections they stayed on, and it stays current on the same link.

This plugin connects Claude Code to HTMLRadar. Your agent publishes the page, checks who read it and updates it, while you decide who gets in. Readers need no account and nothing to install.

## Install

```
/plugin marketplace add htmlradar/htmlradar-mcp
/plugin install htmlradar@htmlradar
```

Then run /mcp, choose htmlradar and sign in. There is one approval and no key. At sign-in you choose **Read-only** or **Read and publish**.

## What the tools can do

The plugin is only a connection file and a skill. The server it connects to has 19 tools.

Ten of them only read: `get_comments`, `list_shares`, `list_documents`, `get_share_activity`, `get_share`, `list_attachments`, `get_reading_records`, `get_document`, `whoami` and `get_page_guidelines`.

`get_comments` appears only where comments are available, and the two reply tools below only where replies are also on.

The other nine publish, replace, switch off, change who can open a link, attach or remove a file, or reply to a reader:

- `share_html` publishes the page your agent passes it as a new link and returns the link. On a free account it uses one of two tracked links. Whoever you give the link to can open the page, within the checks you set.

- `create_share` makes another link to a page already on HTMLRadar, with its own recipient, e-mail check, password and end date.

- `replace_document` puts new contents behind links already sent. Everyone who opens one of those links afterwards sees the new page. The old version stays in the page's history on the website.

- `update_share` changes a link's settings: who can open it, the e-mail check and code, the password, the end date, the copy lock and whether readers can comment. Narrowing who can open a link can lock out people who had access.

- `revoke_share` switches a link off, so anyone who opens it sees that it is no longer available, or switches it back on. It deletes nothing.

- `add_attachment` attaches a file that readers of the page's links can download.

- `remove_attachment` removes an attached file. Downloads stop at once, and HTMLRadar cannot restore the file.

- `reply_to_comment` posts a reply to a reader's comment under your name. The reader who started the conversation is told by e-mail, where HTMLRadar has an address for them. It is used only after you have seen the exact words and agreed to them in the chat.

- `take_back_comment_reply` takes back a reply that `reply_to_comment` posted.

These tools make HTMLRadar send a message to a reader: `reply_to_comment` (by e-mail, to the reader who started the conversation, where HTMLRadar has an address for them). No other tool sends a message to a reader. A reader who asks for the one-time code at an e-mail check gets it when they ask.

Your agent is told, in each tool's description and in the skill, to use these nine only when you ask. The hard limit is yours: choose **Read-only** at sign-in and the server refuses all nine.

The skill also tells it to name the recipient and the page, and to wait for your yes, before it replaces a page, changes a link's settings, switches a link off, removes a file or takes back a reply.

Two tools delete. `remove_attachment` deletes an attached file for good, and `take_back_comment_reply` removes a reply you posted. No tool deletes a page or a link; that can be done only on the website.

No tool takes a payment or changes your plan. The tools read no file on your computer: a page reaches HTMLRadar only as markup your agent passes in the chat.

## Readers are told

When someone opens a link you publish, HTMLRadar records how they read it, and you see that record through `get_share_activity` and `get_reading_records`. The plugin adds no recording of its own.

Readers are shown a link to HTMLRadar's [reader terms](https://htmlradar.com/terms/readers), which say what is recorded and who sees it:

- On a link with an e-mail, code or password step, the page the reader meets first says under the field: "By continuing you accept HTMLRadar’s reader terms." The words "reader terms" are the link. This shows before the page opens. The line links the terms; what is recorded is listed there.

- On a link with no such step, the terms are linked on the last line of the page. A link to them also stays along the edge of the page while the reader reads it.

- On a link sent from a paid plan, the same line and link appear, labelled “Reader terms” with no HTMLRadar name.

The terms' section "What is recorded" says:

> While you read the page, HTMLRadar records the address you gave, when you opened it and for how long. It also records which sections you read, how far you scrolled, your device type and roughly where you are (country and city).

> The sender can see this record. On a page that belongs to a company account, the company’s administrator can see it too.

> We do not record what you type or where your mouse goes. HTMLRadar uses no third-party trackers on the page.

A reader's own choices about recording are on the [privacy page](https://htmlradar.com/privacy).

Licence: all rights reserved; see LICENSE.
