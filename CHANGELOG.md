# What's new in Mail Dot

Each release lists what it fixes, what it adds and what it changes, newest first. While Mail Dot is in development, each release replaces the one before it on the [Releases page](https://github.com/JGKarlin/maildot/releases), so this page keeps the record of them all.

## 0.4.287, 2 January 2027

### Changed

- The slider Dot asks before drafting, under Drafting in Mail Dot's settings, now sets how far Dot drafts on its own assumptions. Before it writes or asks, Dot looks for every point the reply depends on in the thread, your mail, your calendars, your files and every other source connected to it in ChatGPT, and it never asks about a point that one of them states. The slider decides only what Dot does about a point no source states. At Less it fills each such point with the likeliest answer and drafts. At Balanced it assumes what your sources clearly suggest and asks about the rest. At More it asks about every such point that changes what the reply says. The steps between also weigh what a wrong answer would cost you. Until now the steps followed the kind of reply, and the upper ones had Dot confirm a direction even where your own mail had already settled it.
- A question from Dot says what it found and where, and what it would assume. Points that belong together come in one question, whose first answer accepts them all.
- A draft for an arriving message that rests on an assumption of Dot's own says so: the summary line beside the draft ends with the word assuming and the assumption.

## 0.4.286, 31 December 2026

### Changed

- The slider Dot asks before drafting, under Drafting in Mail Dot's settings, now sets what Dot checks with you, and no longer only how readily it asks. At every step Dot first reads the thread, your earlier mail and your connected accounts and settles the direction of the reply. At Less it drafts without checking; each step towards More has it confirm more of that direction, and of what it takes to be true, before it drafts anything that is not routine. Every question now says what Dot found and what it would do, with its own choice first.
- When Dot asks a question about an arriving message, it sends a finished reply for each numbered answer with it. Pressing an answer shows that reply as the draft at once. Until now each answer went back to Dot and the draft came after a second wait. An answer in your own words still goes to Dot.
- A request you make yourself that Dot has not started is announced to ChatGPT again after one minute. Until now that took five minutes.
- Dot's report on a thread that records a dated decision shows at once, with its draft. Until now Mail Dot held such a report back while it asked Dot whether the thread holds a meeting. A meeting Dot then names is added to the report, with Add to Calendar.

### Fixed

- A question whose text or answers name a clock time, a price or a decimal, such as 4:30, shows its numbered answers to press. Until now such a question could appear as plain text with a box and no answers.
- When Dot asks a second question about a message, it receives your answer to its first again. Since 0.4.273 the earlier answer was not passed on, so Dot's next request carried only the newest one.

## 0.4.284, 24 December 2026

### Fixed

- While Dot works on a reply, the reply panel shows one line, such as “Dot is drafting your reply”, and nothing beneath it. Until now a second line beneath it could name a different step, such as “Dot is reading the message”, so the panel seemed to report two things at once. The two lines shown while a request still waits for Dot are unchanged. The step notes Dot sends while it works no longer appear in the panel.

## 0.4.283, 23 December 2026

### Changed

- When an update of Mail Dot changes what Dot keeps for it in ChatGPT (its two handlers and the Keep connected task), a Dot that does not take the change on its connection check is now asked a second way a day later, through a settings request. Mail Dot asks again at growing intervals, six times at most. Until now it only repeated the offer on every check, without end, and a connection set up before 17 November could stay on the old hourly check for weeks. The offer on the check is now spaced out: three times, then once a day for a week, then once a week.

## 0.4.282, 19 December 2026

### Fixed

- A message you have answered reads Replied again, in the inbox and beside your reply in Sent. Since 0.4.270 it could keep its earlier status, such as Draft ready, for example when the reply was sent from a draft made outside Mail or from another device. Mail Dot now reads Mail's own mark of a reply when you select the message.

## 0.4.279, 18 December 2026

### Fixed

- Mail Dot's line above a message no longer covers the list that opens under Mail's search field. While that list is open, also as you type a search, the line steps aside and Mail's own line shows; it comes back when the list has closed.

## 0.4.277, 17 December 2026

### Fixed

- A message that reaches this Mac already read, such as one you read on your phone while Mail was closed, is checked when you open it, and its status shows above it. Since 0.4.270 such a message showed no status and was never checked. Mail from before automatic replies were turned on is still not drafted automatically.

## 0.4.275, 16 December 2026

### Changed

- Mail Dot's status lines no longer say Dot is drafting, revising or checking before Dot has your request. Until then they say what Mail Dot is waiting for, such as "Waiting for ChatGPT to start Dot", and the line beneath says what comes next. This applies to the reply panel, the Mail Dot window, the line above the message and the Messages list in Settings.
- Status lines no longer end with "…".

## 0.4.274, 16 December 2026

### Fixed

- Mail Dot no longer makes Mail freeze while Mail downloads messages from the server again. When Mail Dot looks whether you replied to a message from another device, it no longer makes Mail fetch message headers from the server.

## 0.4.273, 16 December 2026

### New

- The Drafting Rules tab in Settings is now Drafting. It opens with Drafting Questions: a slider, "Dot asks before drafting", from Less through Balanced to More, sets how readily Dot asks you before it drafts. Balanced is the default. Sending comes next, and your drafting rules last.
- When connecting a missing plugin in ChatGPT, such as a calendar or a mail account, would have made a draft better, Dot may tell you so in ChatGPT, at most once for each plugin in 30 days.

### Changed

- The Ask Dot button in the line at the top of the message pane now opens and closes the Ask Dot pane.

## 0.4.271, 16 December 2026

### Fixed

- Pressing Summarize in the line at the top of the message pane while scrolled down now brings the message back to its top, so the summary is in view.

## 0.4.270, 16 December 2026

### Changed

- Mail Dot no longer puts a banner in the message or an icon in the message header. Its status and buttons now sit in the line at the top of the message pane, beside Mail's count of messages: the status, such as "Draft ready" or "Question for you", then Open Mail Dot, Ask Dot and Summarize. The line stays in place when the message scrolls.

### Fixed

- Messages with large attachments open quickly again. The banner had made Mail download each message in full every time it was shown.
- The status is never cut short with dots.

## 0.4.262, 14 December 2026

### Fixed

- Sending a reply from the Mail Dot panel no longer stops right after Dot's reply goes into the message. Mail Dot now gives Mail a few seconds to show the message's pictures and attachments for the check before sending.

## 0.4.261, 14 December 2026

### Fixed

- The reply panel shows the whole draft. The draft box grows with the draft and the panel scrolls, instead of cutting off the last lines.
- Opening the Mail Dot panel no longer opens a recipient's address menu in the message.
- Sending a reply from the Mail Dot panel no longer stops with a recipient's address menu open. Mail Dot no longer opens recipient menus at all; as the reply leaves, Mail's own list of recipients must match the ones you confirmed, or Mail does not send it.

### Added

- When your instruction for revising a draft can be read in clearly different ways, Dot asks you one question, shown above the draft with suggested answers, instead of guessing.
- Each version of a draft shows what led to it: your words to Dot, Dot's question and your answer. They change as you step through the versions.

## 0.4.256, 13 December 2026

### Fixed

- If you set up Mail Dot before 4 December, Dot's regular connection check could set the connection's key never to expire but could not tell Mail Dot so, because ChatGPT still held the list of Mail Dot's tools from your setup day. Dot now presses Refresh tools on your Mail Dot plugin's settings page in ChatGPT, and the check completes the next time.

### Changed

- Mail Dot includes OpenAI's tunnel client 0.0.23, in place of 0.0.22.

## 0.4.254, 9 December 2026

### Fixed

- Words you type for Dot are no longer lost when the reply panel closes or you switch to another app before sending them. They come back when the box opens again, until you send them, cancel or empty the box, and they stay on your Mac. This covers the boxes in the reply panel, Draft a Reply and the answer to Dot's question in Mail Dot's window, and Discuss with Dot in the Updates panel.
- Your own edits of a draft in the reply panel are kept until the draft goes into your message. If Dot writes a newer draft in the meantime, your edit stays as a version of its own.

## 0.4.252, 9 December 2026

### Fixed

- Mail Dot offers Add to Calendar for an appointment that a conversation agreed over several messages, also when the time given was approximate. When Dot's report lists something decided with a date in it and names no meeting, Mail Dot asks Dot once for the meeting before keeping the report.

## 0.4.250, 8 December 2026

### Fixed

- Mail from Proton Mail users is no longer set aside as mailing-list mail. A message that was set aside this way is checked again once when you open it.

## 0.4.249, 5 December 2026

### Fixed

- A message's status in a long conversation updates by itself, instead of staying at an old state such as "Checking · 4 ahead" until you click away.

### Changed

- Mail Dot includes OpenAI's tunnel client 0.0.22, in place of 0.0.20.

## 0.4.247, 5 December 2026

### New

- Setup makes a key that only runs Mail Dot's connection and never expires. You press Create once on OpenAI's page, then Continue, and the setup window tells you what to do at each step that needs you.
- Mail Dot warns before a recorded key expiry, and shows Key not accepted with Replace Key… when OpenAI refuses its key.

### Changed

- Existing installations switch their key to one that never expires.

## 0.4.246, 3 December 2026

### Fixed

- Setup no longer stops at step 4 with ChatGPT for Mac 26.1123 and later.

### Changed

- Drafts are pasted into Mail instead of typed, so they work with any keyboard layout; your clipboard is given back afterwards.

## 0.4.244, 3 December 2026

### Fixed

- Ask Dot lists its sources properly, and a source Dot read through a connector opens in Mail.

### New

- When a thread moves a meeting already on your calendar, the Mail Dot window offers Update Calendar.

## 0.4.242, 3 December 2026

### Fixed

- Setup works with ChatGPT for Mac 26.1123 and later, which refused Mail Dot's setup helper at step 4.

## 0.4.241, 2 December 2026

### Fixed

- A message is no longer marked Replied when you have only started a reply.

## 0.4.240, 1 December 2026

### Fixed

- Setup no longer stalls at step 4 when ChatGPT was already open or OpenAI asks for a sign-in.

## 0.4.239, 30 November 2026

### Fixed

- A reply's draft is no longer lost when a second reply window opens or a window closes.

### Changed

- Small revisions come back from Dot quickly.
- Dictate is removed from the panels inside Mail, where macOS dictation does not work; Ask Dot keeps it.

## 0.4.237, 27 November 2026

### Fixed

- Long replies are no longer refused with "Mail returned only part of this message's text."

## 0.4.236, 26 November 2026

### New

- Setup ends with a fifth step, Connect your accounts, which lists the accounts found in Mail with their calendars, each with Connect….
- Settings › Accounts has a Calendars section for Google Calendar, iCloud Calendar and Outlook Calendar.

### Changed

- Outlook.com and Microsoft 365 accounts work only through ChatGPT's Outlook Email connector, like Gmail and iCloud.

## 0.4.235, 26 November 2026

### Changed

- The reply panel labels its draft switcher Version ‹ n of N ›, and no longer shows "Not yet in your message".

## 0.4.234, 25 November 2026

### Fixed

- Long conversations in Mail no longer flicker and reload while Mail Dot is running.

## 0.4.233, 24 November 2026

### New

- Ask Dot remembers your filters between openings and restarts; Reset clears them.

## 0.4.232, 24 November 2026

### Changed

- Mail Dot's icon under a message's date now opens Ask Dot. Settings is the gear at the bottom right of every Mail Dot panel.

## 0.4.231, 24 November 2026

### Fixed

- Ask Dot always shows an answer it found, even when its list of searched accounts leaves one out.
- Tell Dot after you edit a draft revises your edited version.

### New

- After you tell Dot how to revise a draft, the new draft shows at once, and ‹ n of N › steps through the earlier drafts and your edits.
- Shift-Return adds a new line in every Tell Dot box; Return still sends.

## 0.4.230, 24 November 2026

### Fixed

- Open messages no longer flicker while Dot works on other mail: Mail Dot asks Mail to redraw only when a message you have open changes.

## 0.4.229, 24 November 2026

### Fixed

- A new message is read even when Mail has not yet supplied its subject; the sender and recipients must still be known.

## 0.4.228, 24 November 2026

### Fixed

- A message waiting its turn in Dot's queue is no longer given up on, and a late answer from Dot to an earlier request is still applied.

### New

- You can tell Dot how to write a reply while it is still checking or drafting the message.

## 0.4.226, 21 November 2026

### Changed

- The version number shows only in Mail Dot's settings.

## 0.4.225, 21 November 2026

### Changed

- The spoken mail report is removed.

## 0.4.224, 20 November 2026

### Fixed

- Dot's report panel widens to fit every language.

### Changed

- All Mail Dot panels share one layout: status and ⋯ menu at the top; actions, Call Dot and Settings at the bottom; one text box style with Dictate, Call Dot and Tell Dot.

## 0.4.223, 20 November 2026

### New

- When you reply to a message marked No reply needed, the panel asks how to reply before Dot drafts.
- The reply panel's bottom box has a Dictate button.

## 0.4.221, 19 November 2026

### Fixed

- The No reply needed status opens with a circled minus (⊖), so it no longer reads as a hyphen.

## 0.4.220, 19 November 2026

### New

- While Dot checks a received message, the Mail Dot pane and the banner show the message's place in Dot's queue, such as Checking · 4 ahead, and say when Dot is reading it.

## 0.4.219, 19 November 2026

### Changed

- The banner on a message opens with a plain symbol in the banner's own colour, such as ↻ Checking or ⊕ Cc only, instead of an emoji.
- Settings and the installer describe Dot as ChatGPT's always-on agent.

## 0.4.218, 18 November 2026

### Fixed

- A reply or draft window is found without asking the reader to close other windows.

### Changed

- Arriving mail is offered to Dot in batches of up to six, handed over one after another.
## 0.4.217, 18 November 2026: first release

The first installer published on the Releases page.

- Drafting in context, with a question from Dot where the context does not settle the reply, and the reader's answer kept so that Dot does not ask it again.
- Ask Dot: questions about the whole mailbox, answered with cited messages and a line for each account saying what was searched.
- Reports on each thread, with what is decided, what is open and who must act.
- Gmail and iCloud through their ChatGPT connectors only; other accounts through Mail, with an encrypted search index on the Mac and optional Search by Meaning.
- Requests the reader makes go ahead of automatic draft checks, and the reply panel says how many requests are ahead.
- Confirm before sending, on by default, under Sending in the Drafting Rules settings.
- Setup in four steps, ending on Mail Dot's own checks of the connection, with guidance when ChatGPT is signed out, a permission is refused or Dot stops; Remove Mail Dot in the app.
- A call from Mail opens first, and the request then goes into it.
- Setup and calls work whatever language the ChatGPT app is shown in.
- Automatic updates: a daily check of this repository's latest release, installed when Mail quits.
- Dot's subscriptions last a day, and Keep connected runs every six hours.

The installer is for Macs with Apple silicon running macOS 14 or later.

## Earlier source snapshots

The source was published as 0.4.168 and 0.4.189 on 15 November 2026, as 0.4.199 and 0.4.205 on 17 November 2026, and as 0.4.216 on 18 November 2026.
