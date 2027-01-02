![Mail Dot — Dot is great for writing mail, but its chat window is not.](docs/images/social-preview.png)

Mail Dot brings Dot, ChatGPT's always-on agent, into Apple Mail on the Mac. Dot runs in the cloud on its own computer and keeps working between conversations, and Mail Dot gives it a private connection to your mail. Dot drafts replies that draw on the whole correspondence, answers questions about your mail in plain language with the messages it relied on, and reports on each thread so that you can see at a glance what is decided, what is open and what waits on you. You stay in Mail throughout, and nothing is sent until you press Send.

Download the signed, notarized installer from the [Releases page](https://github.com/JGKarlin/maildot/releases). [What's new](CHANGELOG.md) lists what each release fixes and adds.

**For future releases under the [Mail Dot Personal Use License](LICENSE): free for personal use.** Business and institutional use, including university work, requires a separate written license, even if users install Mail Dot on their own Macs. [Contact Hooner LLC](mailto:mail_dot@icloud.com) for team evaluations, deployment, or product integration. Previously released downloads keep [their original license](https://github.com/JGKarlin/maildot/blob/c4f3745f483d3964f0fac593f99832d5551190bd/LICENSE).

<p align="center"><img src="docs/images/window-briefing.png" width="288" alt="The Mail Dot window for a thread of seven messages, in the Briefing view: Dot's question about which hall to book, with three suggested answers and a fourth choice, then what has been decided and what is still to decide. The state, Question for you, and the ⋯ menu are at the top. The bottom row offers No Reply Needed and Ask Dot on the left, and Call Dot and the settings gear on the right."></p>

## Why Mail Dot

Dot can already read and write mail in ChatGPT, but working through several accounts in a chat window, or by voice alone, does not suit most working days. Scanning lists, opening threads and editing text in place are what a mail client does best. Apple Mail, however, still searches only by words and drafts without knowledge of earlier correspondence, the calendar or the documents a reply depends on.

Mail Dot joins the two. Mail remains the place where mail is read, sorted and sent; Dot supplies the reasoning, the writing and the search, and its work appears in Mail on the message it concerns.

## What Mail Dot does

### Drafts replies in context

When an important message arrives, or when you open one, Mail Dot offers it to Dot. Dot reads the thread, earlier mail with the same person, your calendar and any other sources connected to it in ChatGPT, and writes a reply in the language of the message. The draft waits in Mail Dot's panel in the reply window, where you insert it, save it to Drafts or send it, and can ask Dot to revise it in a sentence or by voice. When your instruction can be read in clearly different ways, Dot asks you one question first. Each version of the draft is kept, and Version ‹ n of N › steps through them, each with the words and answers that led to it. Words you type for Dot, and your own edits to a draft, are kept until you use them, even if you close the panel.

Where the context does not settle the reply, Dot asks one question with concrete answers, and a single press answers it. Mail Dot keeps your answer so that Dot does not ask again, and shows a draft already written before any question. Dot never asks about a point that one of its sources states. How far it drafts on its own assumptions about the rest, or checks them with you first, is yours to set: under Drafting in Mail Dot's settings, a slider, Dot asks before drafting, runs from Less through Balanced, the default, to More.

<p align="center"><img src="docs/images/reply-question.png" width="312" alt="Mail Dot's panel in a reply window with the state Dot has a question: Tanaka proposes Thursday at 15:00, but the calendar shows a faculty meeting until 15:30. Three suggested answers and a fourth choice, Something else, follow. Insert, Save Draft, Send and No Reply are at the bottom, with the settings gear at the bottom right."></p>

Mail Dot offers Dot only mail worth answering: bulk mail, mailing lists, receipts, account notices, one-time codes and automated messages stay out, and each account has its own switch for automatic drafts. Your drafting rules, such as how to open a message or how formal to be, go with every request, together with any notes on how to write to a particular person. A request you make yourself goes ahead of the automatic checks, and while yours waits for Dot the panel says how many requests are ahead of it. When connecting a plugin you lack in ChatGPT, such as a calendar or a mail account, would have made a draft better, Dot may tell you so in its ChatGPT chat, at most once for each plugin in 30 days.

<p align="center"><img src="docs/images/settings-drafting.png" width="276" alt="The Drafting tab of Mail Dot's settings: under Drafting Questions, the Dot asks before drafting slider set to Balanced, between Less and More; under Sending, the Confirm before sending checkbox ticked; and under Drafting Rules, two rules that Dot applies to every draft, with a field for adding another."></p>

<p align="center"><img src="docs/images/reply-queue-position.png" width="312" alt="Mail Dot's panel while a reply waits for Dot, with the status reading: Waiting for Dot. 2 requests ahead of yours. Then Dot drafts your reply."></p>

### Answers questions about your mail

Ask Dot opens from the Ask Dot button in the line at the top of the message pane, which also closes it again, from the Ask Dot button at the bottom of the Mail Dot window, or anywhere in Mail with Shift-Option-Command-F. It takes a question about your mailbox as a whole: a message to find ("the file Priya sent about the budget") or what your mail says about a matter ("when is the workshop, and who has confirmed?"). Filters narrow it by account, period, direction, correspondent and attachments. Dot answers in sentences, and every statement cites the message it rests on; each citation opens that message, and Mail Dot marks any that Mail does not hold. A line for each account says what Dot searched there, with a filled check where Mail Dot saw the search itself and an outlined one where it has only Dot's word. A history keeps earlier questions and answers.

<p align="center"><img src="docs/images/ask-dot.png" width="408" alt="The Ask Dot bar with a question about a revised budget, an answer with numbered citations, three source messages, and a line for each of three accounts stating what was searched: a Work account with a filled check mark, and a Gmail and an iCloud account with outlined check marks."></p>

Gmail, iCloud and Outlook are searched on the provider's servers through their connectors. For every other account Mail Dot builds an encrypted search index on the Mac, covering only the folders you allow and kept in step with Mail. It holds each message's sender, date, subject and own text, without the quoted history. It finds messages by their words in any language, Japanese included. **Search by Meaning**, chosen per account under Accounts in Mail Dot's settings, adds embeddings made on the Mac by the language model built into macOS (which macOS may first download from Apple), so a question also finds messages that concern the same matter in different words. Each account's row shows its progress, and unticking it removes that account's embeddings. To read past mail while Mail is closed, Search by Meaning asks for Full Disk Access, which macOS grants only for the whole disk; Mail Dot reads only the Mail folder at `~/Library/Mail`, writes nothing there and skips junk and deleted mail. Without that access it reads through Mail, which works only while Mail is open.

<p align="center"><img src="docs/images/settings-search-by-meaning.png" width="276" alt="The Accounts tab of Mail Dot's settings, with three columns of checkboxes headed Mail Dot, Auto replies and Search by Meaning. An iCloud account and a Gmail account, each read through Dot's connector, have no box in the third column. A Work account read through Mail has Search by Meaning ticked and shows a progress bar. Beneath, a Calendars section shows Google Calendar and iCloud Calendar connected, and a footnote states that Search by Meaning is not needed for Gmail or iCloud."></p>

### Reports on every thread

For each message it handles, Dot reports on the thread: how it began, how it developed, what has been decided, what remains open and who must act. The line at the top of the message pane, beside Mail's count of messages, gives the state: "Checking" while Dot decides whether a reply is needed, "Drafting" while it writes, then "Draft ready", "Question for you", "No reply needed", or "Replied" once you have answered, however you did it. The line stays in place while the message scrolls, and the state is always shown in full.

<p align="center"><img src="docs/images/message-top-line.png" width="456" alt="The top of Mail's message pane for a conversation of three messages: the line reads 3 Messages, then Mail Dot's state, Draft ready, with a check mark, and at the right Open Mail Dot, Ask Dot and Summarize. Beneath it is the latest message, from Maya Okafor, about the venue and date of a spring workshop."></p>

Open Mail Dot, in the same line, opens the Mail Dot window over the message; Ask Dot and Mail's own Summarize button sit beside it, and Summarize brings the message back to its top when you have scrolled down. The window shows the state at the top, beside the ⋯ menu, then what needs you (Dot's question or its draft), then where the matter stands, how the thread got there, any meeting the mail sets with a button that adds it to your calendar, or Update Calendar when the thread moves a meeting already on your calendar, and what Dot did. When you answer Dot's question, the matter moves to Decided at once. The buttons at the bottom fit the state: No Reply Needed, Open in Reply, Discard Draft and Ask Dot on the left, then Call Dot and the settings gear at the right.

<p align="center"><img src="docs/images/window-briefing-draft.png" width="288" alt="The Mail Dot window for a single message with Dot's draft ready: the draft, a one-line account of the message, and a note that Dot checked the calendar. The state, Draft ready, and the ⋯ menu are at the top. The bottom row offers Open in Reply, Discard Draft and Ask Dot on the left, and Call Dot and the settings gear on the right."></p>

#### Three views

Choose how the window lays out a report under Layout in Mail Dot's settings; the choice applies to every window.

<p align="center"><img src="docs/images/settings-layout.png" width="276" alt="The Layout tab of Mail Dot's settings, headed Mail Dot window, with three cards to choose from: Briefing, one column, what needs you comes first; Storyline, the thread as a timeline, ending at your next step; Ledger, two panes in a wider window, each decision a row. Briefing is selected."></p>

**Briefing**, the default and the view at the top of this page, is one column with what needs you first. It suits a quick decision.

**Storyline** shows the thread as a timeline: what waits on you, then the message that began it, each development, the points decided and the latest message with any meeting, ending at your next step and its due date. It suits a long thread whose history matters.

<p align="center"><img src="docs/images/window-storyline.png" width="288" alt="The Mail Dot window in the Storyline view: a line saying Maya asks for the hall by Monday, then a timeline from the origin on November 3 through the offer of two halls, the budget limit and the decisions of November 11, to this message with a planning call and an Add to Calendar button."></p>

**Ledger** uses two panes in a wider window: the thread report (Origin, Development, Now) and what Dot did on the left, and each decision as a row on the right, marked decided or open with who and when. The decision that waits on you opens in place with Dot's question, its answers and a box for your reply. It suits a matter with many decisions, and needs about 820 by 730 points; on a smaller screen the window shows Briefing.

<p align="center"><img src="docs/images/window-ledger.png" width="432" alt="The Mail Dot window in the Ledger view: on the left the thread report and what Dot did; on the right the decisions as rows, with Dates and Catering decided, the Hall marked as yours to decide with Dot's question and four answers opened beneath it and a box for telling Dot the answer, with Call Dot and Tell Dot beside it, Extra budget waiting on the hall, and a planning call with an Add to Calendar button."></p>

## Which accounts Mail Dot works with

**Gmail, iCloud and Outlook work only through their plugin connectors in ChatGPT. Reading through Mail is only for accounts that have no connector.**

| Account | How Dot reads it | How Dot searches it |
| --- | --- | --- |
| Gmail, Google Workspace | ChatGPT's Gmail connector, required | On Google's servers, through the connector |
| iCloud | ChatGPT's iCloud Mail connector, required | On Apple's servers, through the connector |
| Outlook.com, Microsoft 365 | ChatGPT's Outlook Email connector, required | On Microsoft's servers, through the connector |
| Any account without a connector, such as a self-hosted Exchange server or another IMAP service | Through Mail on the Mac, in the folders you allow | In Mail Dot's encrypted index on the Mac, with Search by Meaning as an option |

Under Accounts in Mail Dot's settings, a Gmail account that is not yet connected shows Use Gmail Connector…, an iCloud account Use iCloud Connector…, and an Outlook account Use Outlook Connector…. Each opens the connector's page in ChatGPT (Gmail asks for a Google sign-in, iCloud for an app-specific password created at Apple, Outlook for a Microsoft sign-in) and asks Dot to confirm. The row then moves from "Gmail connector not connected", "iCloud connector not connected" or "Outlook connector not connected" through "Asking Dot to confirm the connection…" to "Gmail, through Dot's Gmail connector", "iCloud, through Dot's iCloud connector" or "Outlook, through Dot's Outlook connector", or shows Dot's reason if it could not confirm. Mail sent to another address of a connected mailbox, such as an alias Mail knows, also goes through that connector.

<p align="center"><img src="docs/images/settings-connectors.png" width="276" alt="The Accounts tab of Mail Dot's settings with a Gmail account and an iCloud account whose connectors are not yet connected, each with a button to use its connector, a Work account read through Mail with Search by Meaning ticked, and a Calendars section in which Google Calendar and iCloud Calendar are not yet connected, each with a Connect button."></p>

Below the accounts, a Calendars section offers each account's calendar connector: Google Calendar beside a Gmail account, iCloud Calendar for your Apple Account, and Outlook Calendar beside an Outlook account. Connect… opens the connector's page in ChatGPT and asks Dot to confirm it, so that Dot can read your schedule as well as add events, and the row turns Connected once Dot confirms.

A Gmail, iCloud or Outlook account cannot be newly set up through Mail. The one exception is an account an earlier version was already reading through Mail: it keeps working that way until its connector is confirmed, and Mail Dot then switches it over and removes its part of the index.

## How Mail Dot protects mail

Mail is handled in two places only: by Dot, and on the Mac. What Dot receives differs by account.

**Dot does receive mail; that is Mail Dot's purpose.** For Gmail, iCloud and Outlook, ChatGPT connects to the provider directly, through the Google or Microsoft sign-in or the iCloud app-specific password you give it, which ChatGPT keeps in order to connect. Dot can then read the whole mailbox on the provider's servers; Mail Dot holds no copy of that mail and plays no part in what Dot sees there. For an account without a connector, Mail Dot limits what Dot receives: passages from at most 25 messages per search and the full text of at most five per read, though Dot may make several requests for one question, and only from the folders you allow. Dot never receives the index or a whole mailbox. Whatever Dot reads, from any account, is handled by OpenAI under your ChatGPT account and OpenAI's terms.

**What Mail Dot keeps stays on the Mac.** Its settings, Dot's drafts and reports, and the search index live in your user account. The index is encrypted with SQLCipher under a key made on the Mac and held in your login Keychain, readable only by Mail Dot and its helper; the Search by Meaning embeddings are stored inside it; it is kept out of Time Machine; and removing Mail Dot deletes it and its key.

**Mail Dot collects nothing.** It has no server, contains no analytics, and sends nothing to its publisher. Besides your ChatGPT, its only connection is a daily check with GitHub for updates, which carries nothing about your mail. To find ChatGPT's controls in any language, it reads their names from the ChatGPT app's files on the Mac and sends them nowhere. The [privacy statement](PRIVACY.md) gives the details.

## How Mail Dot works

Mail Dot does not call the OpenAI API, contains no language model and uses no API credits. The reasoning is done by your own Dot, in your ChatGPT account, with the memory, connectors and schedule it already has. Mail Dot is the bridge between that Dot and Apple Mail.

The bridge is a private connection that OpenAI calls a Secure MCP Tunnel. A small helper on the Mac offers Dot a fixed set of tools: to read the message you shared, to read and search mail in the folders you allow, to propose a draft, to report on a thread and to ask you a question. OpenAI's open-source [`tunnel-client`](https://github.com/openai/tunnel-client/releases/tag/v0.0.23), version 0.0.23, included in the app, opens an outbound connection to OpenAI, and Dot reaches the helper through it as a private plugin in your ChatGPT account. Setup has Dot create the connection in your OpenAI account, with a key that runs only that connection. The Mac accepts no incoming connections, and the key can do nothing else and does not expire; it reaches Mail Dot encrypted, so no page shows it, and Mail Dot keeps it in the Keychain.

```
Apple Mail  <->  Mail Dot on the Mac  <->  tunnel-client  ==outbound==>  OpenAI tunnel  <->  Dot in ChatGPT
(extension)      (helper with tools)       (inside the app)                                 (your account)
```

Dot runs in OpenAI's cloud, so the ChatGPT app need not be open for drafting, search or reports. When something in Mail concerns Dot, the helper notifies ChatGPT with a signed message, and Dot wakes, calls the tools it needs and returns its result. Dot's subscriptions to these notifications last a day, and a scheduled task in Dot named Keep connected checks every six hours and renews any that are running out. The ChatGPT app is needed only for setup and for a voice call, which Mail Dot opens before passing Dot the request. The Mac must be awake, logged in and online; requests made while it sleeps wait until it wakes.

Inside the one app are four parts: the Mail extension, which draws the panel, the window and the settings; a background app, which shows the line at the top of the message pane and carries out actions in Mail with the permissions you grant; the helper, which speaks the Model Context Protocol to Dot and keeps Mail Dot's state; and the tunnel client.

## Using Mail Dot

In a reply window, the Mail Dot button in the toolbar opens the panel. Insert places Dot's draft at the head of the reply and leaves the quoted mail untouched; Save Draft also saves it to Drafts; No Reply dismisses it. Send places it, brings Mail forward and asks for one confirmation naming the recipients, after which Mail sends the message, and only if Mail's own list of recipients still matches the ones you confirmed; Command-Return chooses Send. With **Confirm before sending** turned off under Drafting in the settings, your press of Send is the confirmation; a send Dot prepared during a voice call always waits for your confirmation on the Mac. Dot has no tool that can confirm a send, a message changed after confirmation is not sent, and text inside a message can never authorise an action. The field beneath takes a typed instruction for revising the draft, which Tell Dot sends, and Call Dot opens a voice call for the same purpose.

<p align="center"><img src="docs/images/reply-draft-ready.png" width="312" alt="Mail Dot's panel in a reply window with the state Draft ready, showing version 2 of 2 of Dot's draft, headed by what led to it: You told Dot, Offer Friday morning as a second choice. Beneath the draft are Insert, Save Draft, Send and No Reply, with the settings gear at the right, and a box for telling Dot how to revise the reply, with Call Dot and Tell Dot beside it."></p>

Mail Dot's settings open from the gear at the bottom right of every Mail Dot panel, including the Mail Dot window and the reply panel: Accounts, Drafting (Drafting Questions, Sending and your drafting rules), Layout and Connection.

## Requirements

A Mac with Apple silicon running macOS 14 or later (developed and tested on macOS 27), Apple Mail with at least one account, and a ChatGPT plan that includes Dot, with the ChatGPT app for Mac for setup and voice calls. Gmail, iCloud and Outlook accounts need their connectors turned on in ChatGPT. Setup has Dot work on the Mac and in the browser, so Dot must be allowed to work on this Mac, and it uses your OpenAI Platform account at platform.openai.com to create the private connection. A ChatGPT workspace that does not allow custom plugins cannot complete setup.

## Installation and setup

Mail Dot's setup window takes you through each step in order and checks each one for itself. The steps below follow that window. It numbers its own steps 1 to 5, which are steps 2 to 6 here.

### Before you start

- A Mac with Apple silicon running macOS 14 or later, and Apple Mail with at least one account.
- The ChatGPT app for Mac, signed in to a plan that includes Dot, with Dot allowed to work on this Mac. Setup has Dot work on the Mac and in your browser.
- An OpenAI Platform account at platform.openai.com, where Dot creates Mail Dot's private connection. A ChatGPT workspace that does not allow custom plugins cannot complete setup.
- For Gmail, iCloud or Outlook, the account's connector in ChatGPT. Step 6 opens it for you.

### 1. Install Mail Dot

Download the installer, a file named like `Mail-Dot-0.4.287.pkg`, from the [Releases page](https://github.com/JGKarlin/maildot/releases); its SHA-256 checksum is in the release notes. Quit Mail, then open the installer and follow it; it will not continue while Mail is open. When it finishes, Mail Dot opens its setup window, Set Up Mail Dot. The window opens again by itself whenever Mail Dot starts before setup is complete.

### 2. Turn on Accessibility for Mail Dot

Press Open System Settings, and turn on Mail Dot under Privacy & Security, Accessibility. Mail Dot uses it to write to Dot in ChatGPT and to start calls with Dot.

### 3. Allow Mail Dot to work with Mail

Press Continue. Mail Dot opens Mail if it is not already open, and macOS asks whether Mail Dot may control Mail; allow it. Mail Dot uses this to read the messages you choose and to place Dot's drafts. If it was refused, the window says how to turn it on in System Settings, under Automation.

### 4. Turn on Mail Dot in Mail

macOS installs a Mail extension switched off, and only you can switch it on. Press Open Mail, or in Mail choose Mail > Settings and click Extensions, then select the Mail Dot checkbox.

<p align="center"><img src="docs/images/mail-settings-extensions.png" width="336" alt="Mail's Settings window on the Extensions tab, with the Mail Dot checkbox selected in the list on the left and, on the right, Mail Dot 0.4.217 with its permissions to read email contents and to modify messages."></p>

### 5. Connect Mail Dot to Dot

Press Ask Dot to Connect. Mail Dot opens ChatGPT and asks Dot to set up Mail Dot's connection, and the window shows each stage as Dot works.

<p align="center"><img src="docs/images/setup-connect.png" width="312" alt="The Set Up Mail Dot window with its first three steps done. The fourth, Connect Mail Dot to Dot, says that Dot creates a private connection on your OpenAI account and a key that runs only that connection, that Mail Dot keeps the key in your Keychain and Dot reads none of your mail during setup, and that you press Create once in your browser when Mail Dot tells you. Below is the Ask Dot to Connect button."></p>

When something needs you, the stage it waits at carries an arrow and a line that says what to do:

- When the window says "In your browser, press Create on OpenAI's page. Then press Continue.", press Create on the page OpenAI shows in your browser, then press Continue in the setup window. This happens once.
- If it says "In your browser, sign in to OpenAI. Then press Continue.", sign in, then press Continue.
- If it says "In ChatGPT, answer the question about your organization.", answer it in ChatGPT; setup then goes on by itself.
- If it says "ChatGPT is waiting for you. Look at what it wrote, then press Continue.", do what ChatGPT asks, then press Continue.
- If ChatGPT asks you to approve Mail Dot's tools, approve them in ChatGPT.

<p align="center"><img src="docs/images/setup-create.png" width="312" alt="The Set Up Mail Dot window during the fourth step: Dot started is done, and Connection created carries an arrow with the line In your browser, press Create on OpenAI's page. Then press Continue, and a Continue button. The stages still to come are listed below it."></p>

With some versions of ChatGPT, Dot asks in its chat instead, and you also press Create and Copy for the key on OpenAI's page. Setup finishes on Mail Dot's own checks, not on Dot's word, and the window then says "Mail Dot is connected to Dot." with an Open Mail button. Dot reads none of your mail during setup.

### 6. Connect your accounts

The last step, Connect your accounts, appears once the permissions are in place, so you can work through it while Dot is still connecting. It lists the accounts found in Mail, Gmail, iCloud and Outlook first, each with its calendar. Press Connect… beside each one. For Gmail, iCloud and Outlook it opens the connector's page in ChatGPT; for any other account it asks which folders Mail Dot may read through Mail. A row turns Connected once Dot confirms it.

<p align="center"><img src="docs/images/setup-accounts.png" width="312" alt="The Set Up Mail Dot window with the fifth step, Connect your accounts, open while the fourth is still running. It lists a Gmail account and its Google Calendar as Connected, an iCloud Mail account being checked, and iCloud Calendar and a Work account with Connect buttons, with a Later button below."></p>
 Later puts the step aside, and you can connect accounts at any time under Accounts in Mail Dot's settings, described in [Which accounts Mail Dot works with](#which-accounts-mail-dot-works-with).

### 7. Check the Connection tab

In Mail, choose File ▸ New Message, click the Mail Dot button in the new message's toolbar, then click the gear at the bottom right and choose Connection. Mail should read Allowed, Accessibility On and Dot Connected, each with a green check. ChatGPT reads Open in green, or Closed in grey, which is not a fault, since ChatGPT needs to be open only for calls.

<p align="center"><img src="docs/images/settings-connection.png" width="276" alt="The Connection tab of Mail Dot's settings, with four lines marked in green: Mail allowed, Accessibility on, ChatGPT open, and Dot connected. The ChatGPT line states that the app needs to be open only for a call with Dot."></p>

A line that needs attention is orange and has a button that leads to the fix: Allow… for Mail, Open Settings… for Accessibility, Set Up… or Show Setup for Dot when setup is incomplete or stopped, Check Again when Dot is not answering, and Replace Key… when the Dot line reads Key not accepted because OpenAI no longer takes Mail Dot's key. Replace Key… has Dot make a new key for the same connection; nothing else is changed. Where setup recorded an expiry date for the key, the Dot line shows it in the key's last fourteen days, with Replace Key….

### If setup stops

- **"Dot has not reached Mail Dot. ChatGPT most likely needs to restart to see Mail Dot's setup tool."** Press Restart ChatGPT. Mail Dot asks Dot to connect as soon as ChatGPT is back. The window may also say this before you start, when ChatGPT was already open.
- **"Dot has not answered since …"** Press Show ChatGPT and look at what Dot wrote there. It is usually an approval, a sign-in page, or Dot not yet allowed to work on this Mac. Then press Ask Dot to Continue; nothing is created twice.
- **"Mail Dot could not reach Dot in ChatGPT."** Sign in to ChatGPT with an account whose plan includes Dot, then press the button again.
- **"ChatGPT is not installed."** Press Get ChatGPT.

If none of these helps, report it on the [Issues page](https://github.com/JGKarlin/maildot/issues), without the text of any mail or any key.

## Automatic updates

Once a day Mail Dot asks this repository's latest release whether a newer version exists, downloads it from GitHub in the background, and checks its signature against a key built into the app, so a file that did not come from this project is refused. The update installs when Mail quits; until then the first line of the Connection tab says one is waiting. Mail Dot's own window, opened from Applications, shows the version and whether it is up to date, and Check for Updates there asks at once. There is no update window or notification, and the new version registers the Mail extension again and restarts its helper when it first starts. The installer gives the app to the person who installs it, so updates need no password for that person; another account on the same Mac, or one without administrator rights, is asked for an administrator password. Updates use [Sparkle](https://sparkle-project.org), under the MIT License.

## Limits

Drafts are plain text. Search by Meaning covers the languages for which macOS supplies a model; a message in another language is still found by its words. The interface follows the system language in 47 languages. Because Mail Dot operates Mail on your behalf, an update to macOS or ChatGPT can interrupt it until Mail Dot is updated in turn.

## Removing Mail Dot

Mail Dot lives in two places: on the Mac, and in the accounts where setup created its connection.

On the Mac, quit Mail, open Mail Dot from Applications, and click Remove Mail Dot…, in Mail Dot's window or at the bottom left of the setup window. It asks once:

> **Remove Mail Dot from this Mac?**
> The app, its Mail extension, its settings and its stored data move to the Trash. Its search index of your mail and its key in your Keychain are deleted.

It also resets the permissions it was given. Where other accounts on the Mac use Mail Dot, the app stays in Applications for them.

<p align="center"><img src="docs/images/remove-mail-dot.png" width="216" alt="Mail Dot's own window, showing that the extension is on in Mail, the version with the words Up to date and a Check for Updates button, the Remove Mail Dot button, the copyright line and links to the project page and the tip jar."></p>

In your accounts, setup created four items, each named "Mail Dot (*name*)", where *name* is the Mac account's short name; Mail Dot cannot delete them. Once it is removed, its window lists them with an Open button for each: the tunnel, under [Tunnels](https://platform.openai.com/settings/organization/tunnels), and its restricted key, under [API keys](https://platform.openai.com/settings/organization/api-keys), on OpenAI's platform; and the Mail Dot plugin and the scheduled task "Mail Dot (*name*) · Keep connected" in ChatGPT. Delete all four. The tunnel and key stay valid on OpenAI's side until you do.

## Support, credits and licence

Report problems on the [Issues page](https://github.com/JGKarlin/maildot/issues), without the text of real mail or any key; [SECURITY.md](SECURITY.md) explains how to report a security problem privately. Other enquiries, including commercial licences: [mail_dot@icloud.com](mailto:mail_dot@icloud.com). If you find Mail Dot useful, you may [leave a tip](https://donate.stripe.com/6oU4gA7Qm7Gl3103T333W00).

© 2026 Hooner LLC. Developed by Jason G. Karlin.

The [Mail Dot Personal Use License](LICENSE) applies to future releases expressly shipped with it. Previously released downloads retain the [PolyForm Noncommercial License 1.0.0](https://github.com/JGKarlin/maildot/blob/c4f3745f483d3964f0fac593f99832d5551190bd/LICENSE) under which they were distributed. Mail Dot includes software by others under their own licences ([NOTICE](NOTICE)): OpenAI's `tunnel-client` under the Apache License 2.0; SQLCipher 4.20.0, Copyright (c) 2025, ZETETIC LLC. All rights reserved. Used under the SQLCipher Community Edition Open Source License. https://www.zetetic.net/sqlcipher/; and Sparkle 2.10.1 under the MIT License.

Mail Dot is an independent project, not made or endorsed by OpenAI or Apple, and is provided as it is, without warranty of any kind. ChatGPT is a trademark of OpenAI. Apple, Mail, macOS and iCloud are trademarks of Apple Inc. Gmail and Google Workspace are trademarks of Google LLC. Their use here describes compatibility and implies no affiliation or endorsement.
