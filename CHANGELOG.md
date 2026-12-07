# Changelog

What changed in each Snowy release, newest first. The installers are on the [Releases](https://github.com/snowballmoney/snowy-releases/releases) page.

## 0.1.0-rc29 · 2026-12-07

Snowy Meet now puts names on the transcript by itself.

- Names from the call window: in Google Meet (Chrome or Edge) and the Zoom app on Windows, Snowy Meet reads who is in the call and who is talking, and writes their names next to what they say as the meeting goes. Zoom is read in English for now; Microsoft Teams and macOS aren't read yet.
- Voices told apart, out of beta: Snowy Meet recognises each voice on your computer, so a name stays with its voice while the call window can't be read. Nothing of a voice is kept after the meeting. The voice model (380 MB) downloads by itself on Apple Silicon Macs and Windows; Intel Macs don't have it.
- Your AI names who is left, carefully: after a meeting it names a voice only when the transcript shows who it is, and never overrides a name you gave. A voice nobody could name is asked about in the recap, with the names seen in the call and the people invited first. One switch, Name speakers automatically, covers all of this and is on by default.
- Fixes for Google Meet without an update: if Google changes the Meet page, Snowy Meet can pick up a small signed file within a day. Nothing about you is sent to fetch it.
- Your Google Calendar data never goes to an AI service on the internet: events, guests and titles from your calendar go only to a model on your computer, with Ollama or LM Studio.
- On Windows, recording starts by itself only once you've joined the call, even while another app uses the microphone, and the end of a call is noticed within seconds.
- Memory brings back only related meetings: the same calendar series, the same title, or the same people.
- Settings has two new sections, Meetings and Data, and Settings › About › What's new lists each version's changes in plain words.
- A new name: the windows, the tray, setup and updates say Snowy Meet. The installer, the install folder and the download files still say Snowy for now.
- The follow-up email uses your name where the recap says "You", and its footer says who makes Snowy Meet.
- On a Mac, Snowy Meet no longer asks for your keychain password after a restart.
- Fixed: a card you close on the bar stays closed, and the bar's cards show all their text at every size; "Open meeting links in" no longer stays on another account's profile; a meeting cut off by a crash keeps its true length; signing in is sturdier. A library Snowy Meet uses to read replies from online services was updated for a security fix.
- Known limits: until Google has verified Snowy Meet, connecting your calendar or Gmail first shows "Google hasn't verified this app": choose Advanced, then Go to Snowy Meet. On a Mac, a Meet join screen can still start a meeting.

## 0.1.0-rc28 · 2026-11-23

A small release with two fixes.

- The calendar card in a narrow window: its lines no longer sit on top of each other while you connect Google Calendar, or on the Connect again card shown once after the update to rc27.
- Join & start in the Snowy bar opens the call in the browser profile signed in to your calendar's account, as Join does everywhere else in Snowy.
- Two libraries Snowy is built with were updated for security fixes. Snowy did not use the affected parts.
- Known limits: if your calendar's account is only an added account in a Chrome or Edge profile, Snowy can't tell which profile has it and the link opens in your default browser; choose the profile once in Connected apps, under "Open meeting links in". Until Google has verified Snowy, connecting your calendar or Gmail first shows "Google hasn't verified this app": choose Advanced, then Go to Snowy Meet.

## 0.1.0-rc27 · 2026-11-19

Snowy looks right at every text size, and stops recording when your call ends.

- Fits its window at every text size: at Large and Larger text in a smaller window, the sidebar folds to its icons sooner, the follow-up page turns to one column before anything is cut, and From stays on one line. If your text size grew a step in an earlier version, Snowy asks once whether to keep it.
- Stops when your call ends: with End when the call ends (Settings › General, on), a minute after the Zoom or Teams app goes quiet the bar counts down 60 seconds, with Keep recording and End now; then the meeting ends and its recap is written. Ten minutes with no one speaking gets the same countdown first.
- Updates in one card, in the bar and the main window: Update now downloads and installs in one press and shows how far it has got; if it fails, the card says why, with Try again. During a meeting a small chip waits beside the bar's state, and Update after this meeting installs once the recap is written. Snowy never restarts during a meeting.
- Send follow-up from your own Gmail: connect Gmail in Connected apps or on the follow-up page, and From starts on your address; Send sends Snowy's designed email from it, and the recap's button says Follow-up sent. On Google's page, tick "Send email on your behalf", or Snowy can't send. Your mail app is still in From's menu.
- Knowledge says what happened to every file you drop: added, or left out and why (an old .doc or .ppt, a picture, a folder, a recording, one already there), and a document Snowy couldn't read says what to do next. The newest document comes first, and a filter finds one by name.
- Answers read as plain text. Show sources in answers, in the bar's ••• menu, a meeting's … menu or Settings › AI, adds numbered sources that name each document and its pages.
- Recaps of meetings from 15 minutes include the main topics.
- Snowy has its own Google sign-in: a calendar you connected asks for one new Connect, and nothing is lost. Settings › About says which Google sign-in your copy carries.
- Fixed: a meeting's row gives its text the row's width; a document Snowy couldn't read says why under its whole row; Settings in a narrow window puts its sections across the top; a tooltip goes once you click.
- Known limits: until Google has verified Snowy, connecting your calendar or Gmail first shows "Google hasn't verified this app": choose Advanced, then Go to Snowy Meet. Snowy can't read scans yet.

## 0.1.0-rc26 · 2026-11-18

A new look for the main window, and the bar always one action away: collapsed, it is a tab on the edge of your screen.

- A new look: a sidebar for Meetings, People, Knowledge and Connected apps, one type scale with icons that grow with the text, and Snowy's own font, Inter, on every computer. Settings has one layout, and speaker labels are in Settings › AI.
- Home puts the meeting that's on first, with Join and Join & start (open the call and transcribe it in one click), and what's coming up today and tomorrow beside it.
- A meeting opens on its recap, with the transcript one press away and Ask as a tab beside Recap and Recordings.
- Send follow-up, a page of its own: Snowy builds a designed email from your recap (the overview, the decisions, the action items with who and by when) in one of three looks, with your note on top. Open a draft in your mail app and paste it in with its design, or copy it, styled or as plain text. The AI no longer writes it.
- People shows the list and the person side by side, with what's still open with them, their meetings and your notes. Knowledge and Connected apps have pages of their own.
- Collapsed, the bar is a tab on the edge of your screen, in Snowy's colours: hover it for Start meeting, click it to open the bar, drag it to another edge (on Windows, slide it along its edge or throw it).
- The bar is always one action away: the tray or menu-bar icon, the Dock, Show Snowy bar and the shortcut bring it to the screen your mouse is on and never hide it. On a Mac it shows over a full-screen app. While a meeting runs, the tray shows Recording with its time, Pause or Resume, and End meeting.
- Windows: the installer and the app are code-signed; the publisher is Snowball Finance, Inc. Windows may still show "Windows protected your PC" for a while, until it knows the new publisher; the box now names it.
- Fixed: no frame round the bar on Windows after a click or a drag, and Alt+F4 no longer closes it for good; a question naming a person and a meeting reads that meeting; Screen or Web on Off is never overruled; a person named by the start of their first name is found; Join finds the browser profile signed in to your Google account, in Chrome or Edge.
- Known limits: the tab attaches to the left, right and bottom edges, not the top; a question about a topic across several meetings may miss some of them.

## 0.1.0-rc25 · 2026-11-12

Snowy works out which of your meetings a question means before it asks your AI, and one button in the bar says what it may use: your past meetings, your screen and the web.

- Memory, Screen and Web in one button: without a TypeSafe key, one button after Say Next holds what Snowy can use, each Auto (Snowy decides), Always or Off. A source on Always or Off shows its small icon in the button.
- Every answer says what it used: chips under your question name your screen, this meeting or how many meetings, the web, or nothing of yours.
- The right meeting: "yesterday's meeting", "last week's sync" or "the retro" is worked out from your own meeting list, in English, Spanish and German, and the answer reads that meeting's passages that match your words, best first. A question about one meeting sends about half the text it did.
- With no meeting running, a question gets your screen (its switch on) unless it plainly has nothing to do with it. A Claude plan sees your screen too, in the request only.
- Optional: TypeSafe (beta, your own key) has a card in Settings › AI, a row under Connected apps, a step in setup and a banner that offers it. Only the text of your questions, and whether a meeting is running, go to it.
- Fixed: a ChatGPT plan's usage limit is said plainly, and signing in at the limit still connects your account; answers keep your question's language; a window you picked for Screen is never swapped for a whole screen; a slow connection no longer waits two minutes for an answer; Join opens the call in the browser profile signed in to your calendar's account, or the one you choose.
- Known limits: a question about a topic across several meetings may miss some of them; questions naming a meeting, a day or a person are the most reliable.

## 0.1.0-rc24 · 2026-11-09

Move Snowy to a new computer, let it start recording by itself, and get faster answers that read only what each question needs.

- Move to another computer: Settings › Privacy › Export all data writes one file, with a password if you like; on the new computer, setup offers Import from another computer. Sign-ins and keys never travel in the file.
- Start recording by itself (off by default): with Settings › General › Start recording automatically on, a call with your microphone on for 10 seconds starts the meeting, with Discard for its first minute, and it ends a minute after the call goes quiet.
- Prompts only while the call is live: a meeting window left open after the call no longer asks to start, and once the call goes quiet the bar offers to end the meeting.
- Faster answers: live help on a ChatGPT plan and Snowy Brain on a Claude plan answer in a few seconds, and a question plainly about the world right now (a price, the weather, a release) goes straight to your AI's web search with nothing from your meetings or your screen.
- Snowy Brain is always on, and the web and picture icons are gone: two switches in Settings › Privacy, on by default, and Snowy looks at your screen only for a question plainly about it.
- Optional: TypeSafe (beta, off, your own key) picks the right context for a question in under a second; only the text of your questions goes to it.
- Transcribe a recording: Import recording is back on the Meetings page, for an audio or video file.
- Recap length Auto, the new default: Brief under 45 minutes, Standard from 45.
- A one-to-one call names the other side by itself, with Undo.
- Snowy Local is the new name of the server your AI apps search; five switches under it, all off by default, say what they may read. Your connected apps now show on the Meetings page, and OpenClaw connects in one click.
- Connecting a Claude plan is explained step by step, with the window and the command each step needs, and the dialog connects by itself once Claude Code is installed and signed in.
- Larger text by default, and everything grows with the text size: icons, menus, choice fields, the bar and the dock.
- Fixed: the first meeting on a new computer no longer ends while the speech model downloads; the accurate speech model comes back after one slow moment; speaker labels no longer stop on Apple Silicon Macs; deleted meetings are wiped from the search index and storage; the bar's answer cards are solid and a sentence's many citation chips wrap.

## 0.1.0-rc23 · 2026-11-03

Your meetings' recaps in your other AI apps, if you turn that on, and a clearer recap that starts with its action items.

- Snowy in other AI apps (off by default): connect ChatGPT (Codex), Claude Desktop, VS Code, Cursor, LM Studio or Hermes with one click in Settings › Connected apps, and they can search your recaps.
- It only reads, on this computer, and never shares transcripts, documents, your notes about people, email addresses or phone numbers.
- Recaps start with their action items, each with its owner's initials and a due-date chip, and links under the recap's head jump to each section.
- Assign or change an action item's owner; your choice stays when the recap is written again.
- One tap names a voice after a meeting, with Undo.
- While speaker labels (beta) are off, a line under the title bar offers them, with what they cost.
- Meetings recorded while your calendar couldn't be reached get their invitees afterwards.
- Settings › Privacy opens with six short lines on what Snowy shares, and Connected apps lists every app in one tidy row.
- Fixed: Google Calendar asks to be connected again when its sign-in ends, a recap missing a part no longer blanks the window, and the first meeting after changing speaker labels starts.

## 0.1.0-rc22 · 2026-10-29

Ask about your meetings in plain words, and name who spoke after a meeting so the recap knows who decided what.

- With Snowy Brain on, ask about a meeting by its day or title, what a person said, what you owe or were promised, where something stands, or for a short brief before your next meeting.
- After a meeting, name each unknown voice, with a sample to listen to. The recap then says who decided what and gives each follow-up to the right person.
- Earlier meetings can be named too, and their recaps written again with the names.
- People has a page of its own: search, a card for each person with company, role and links, and your notes about them, which never go to your AI.
- The Meetings page shows your day beside the list, with Join and Start.
- A clearer meeting page, with follow-ups you can tick off and a pencil to edit any recap line.
- An optional role and what you work on help live suggestions fit your work.
- Fixed: ending a meeting shows Saving… instead of looking stuck, and Problem says what the problem is.
- Fixed: after a display change, the bar no longer lets clicks through to the window behind it.
- Fixed: invitees' email addresses no longer reach your AI, long histories stay quick, and search finds every word you type.

## 0.1.0-rc21 · 2026-10-27

A small release: a greeting by name, and fixes for some Claude answers and some PDFs. Everything else is as in rc20.

- The title bar greets you by name; click it to change the name. It isn't an account.
- Fixed: with a Claude plan or an Anthropic key, an answer Snowy couldn't read is asked for once more, and if that fails too you get a plain message instead of a technical error.
- Fixed: a PDF the reader couldn't handle is now read page by page another way, and Snowy says what it couldn't read.
- The knowledge base is marked as a beta in Settings › Snowy Brain. Documents stay on your computer.

## 0.1.0-rc20 · 2026-10-26

Snowy Brain gets a knowledge base, recaps are shorter by default, the follow-up email proposes the people invited, and Snowy tells you when an update is ready.

- Knowledge base: add PDF, Word, PowerPoint, text or Markdown documents in Settings › Snowy Brain. Answers can draw on them and cite the page or slide. Documents stay on your computer.
- Web research for typed questions with OpenRouter or a ChatGPT plan, off by default. Only search words go to the search, never the meeting.
- Ask the assistant questions before a meeting starts.
- With Snowy Brain on, questions know your meetings and your calendar for the coming week.
- People in Snowy Brain keeps one name per email address, learned from invitations or given by you.
- Recaps are Brief by default, with Standard and Detailed in Settings › AI › Recaps.
- Share › Email participants proposes the people invited, signed with the name you give in setup; check it, then send it from your mail app.
- Stop any answer while it is being written.
- An update notice at the foot of the main window; nothing restarts during a meeting.
- Speaker labels (beta, off by default) tell the voices on the other side apart as Speaker 1, 2, 3, and you can name them.

## 0.1.0-rc19 · 2026-10-20

Setup and the first meeting explain themselves, Snowy has one mark everywhere, and meeting memory now helps every action.

- The dock says Listening, Paused or Problem in words, and the status card says whether the audio is being saved.
- When a meeting ends, a Meeting saved card shows how the recap stands, with Open recap or Set up AI.
- Your first meeting opens on a short checklist that ticks as you go.
- Setup shows accounts and keys first, then offers to connect Google Calendar.
- One Snowy mark everywhere: in the app, the window, taskbar and tray icons, the installer and the macOS app icon.
- What Snowy writes after a meeting is called a recap everywhere.
- With the brain icon on, Say Next and Assist draw on your other meetings too, citing each one by title and date.
- A browser sign-in can be cancelled, and the page the browser shows says what is really happening.
- The main window's meeting button reads Open current meeting while one is running.

## 0.1.0-rc18 · 2026-10-15

A ChatGPT or Claude plan can now pay for Snowy's answers with no API key to copy, and live help brings its own expertise.

- Sign in with ChatGPT: a Plus or Pro plan runs answers, suggestions and recaps. Snowy tells you when the plan's limit is reached and stops; nothing is billed elsewhere.
- Use a Claude plan: a Claude Pro or Max plan works through Claude Code, Anthropic's own program, installed and signed in on your computer. Snowy never sees your Claude sign-in, and screen context is off on this connection.
- Cloud AI comes first in setup and Settings › AI, as the recommended choice.
- Live help can add what the model knows, marked as its own ("From experience: …") and kept apart from what was said in the meeting.
- Recaps report where the meeting ended up: a corrected number or a moved deadline shows in its final state.
- Say Next is shorter, and it can recall facts from earlier in the meeting.
- Speed and quality now changes how long the models think, on every provider; Save uses GPT-6 Luna on OpenAI and ChatGPT.
- Fixed: GPT-5.6 and GPT-6 on an OpenAI key work for live help again.
- Fixed: deleting a meeting stops a file import into it, and Reset also forgets the Google Calendar sign-in.

## 0.1.0-rc17 · 2026-10-12

rc17 replaces rc16, which was withdrawn: its Windows build could open with a blank assistant window, and its Mac build quit a second after launch. It carries everything rc16 brought.

- The app starts on every platform, every time, and a window that can't start says so in Snowy's log instead of staying blank.
- Includes all of rc16: the newest AI models, Join & start from the calendar, a cleaner follow-up email, the Back button, the silent meeting audio notice, Parakeet on more computers, and the Mac freeze fixes.
- Install over rc15 or rc16 by hand, or take the update when rc15 offers it; your meetings and settings stay. An installed rc16 isn't offered the update.

## 0.1.0-rc16 · 2026-10-09

The newest AI models, a one-button start from the calendar, and fixes for a Mac window that could freeze.

- Newer AI models: Claude Sonnet 5.5 and Opus 5.5, GPT-6.1 Sol, and the latest Gemini, Grok and DeepSeek. Model settings go back to Automatic once, and later models arrive by themselves.
- Settings › AI › Models has Reset to defaults.
- Join & start: two minutes before a calendar meeting, one button opens the call and starts Snowy with the meeting's title and people. Snowy still never starts on its own.
- The follow-up email reads right: no raw formatting and no transcript references.
- A Back button in the title bar, and the mouse's back button works too.
- A notice when meeting audio stays silent while the microphone hears speech, naming what to check.
- Every computer with 8 GB of memory now gets the more accurate Parakeet speech model.
- Mac: no frozen window from a stuck sound system or a permission prompt, microphones are listed again, and live text keeps up behind the call window.
- Windows: no white rectangle after start-up.

## 0.1.0-rc15 · 2026-10-08

Fixes for the first problems found in rc14, plus a log you can send with a bug report.

- The right speech model: setup now starts in English and names the model each language choice gets. A copy still set to detect the language automatically is asked once to run setup again; your meetings and settings stay.
- Detect automatically now uses Parakeet European, which tells 25 languages apart as people speak.
- When the language changes, the model already on your computer keeps transcribing while the new one downloads.
- Long recaps finish: a reply that is cut off or repeats itself is asked for again, shorter, and Snowy says so plainly if that fails too.
- Mac: with Hide from screen sharing on, the window's outline no longer shows in the shared picture.
- A log for bug reports, kept 15 days. Keep a detailed log adds what Snowy did, never what was said in a meeting.
- This version looks for updates on the public downloads page.

## 0.1.0-rc14 · 2026-10-07

Snowy now knows your Google Calendar, works with the AI of your choice, turns recordings into meetings, and writes recaps that fit the kind of meeting.

- Google Calendar (read-only): see today's and tomorrow's meetings, and from 15 minutes before, Join the call and Start transcribing. The meeting takes the event's title and guests.
- Choose any AI: sign in with OpenRouter, paste a key for OpenAI, Claude, Gemini, Grok, Mistral, Groq or DeepSeek, or run a free model on your own computer through Ollama.
- Until an AI is set up, meetings are still recorded and transcribed, and Summarize now writes the recap later.
- Import a recording (MP3, M4A, WAV, MP4, MOV and more) to transcribe it on your computer and recap it.
- Recaps fit the meeting: General, Sales call, 1:1, Interview, Stand-up or Lecture, plus types of your own.
- Share a recap: copy it, save it as a file, print it or save a PDF, or draft the follow-up email.
- A meeting that ends offline is summarized once the connection is back.
- Hide Snowy from screen sharing with the eye icon (off by default).
- Resize the assistant, and choose a larger text size in Settings.

## 0.1.0-rc13 · 2026-10-01

This release is about the AI during and after a meeting: recaps by topic, questions that see the whole meeting, and a quicker Say Next.

- Summaries become recaps by topic: where each topic stands, decisions with their reasons, blockers and risks, follow-ups with owner and due date, and open questions.
- Questions see the whole meeting (up to about two hours) and understand follow-ups such as "and who is doing that?".
- Say Next and Assist respond to the last 90 seconds, so a suggestion answers what was just asked.
- The first Say Next of a meeting is as quick as the later ones.
- The live transcript breaks into paragraphs instead of one long block.
- A simpler Command Bar; meeting detection always asks before anything starts.
- Settings › AI › Models offers a list of recommended models with plain names and what each is good at.
- Setup offers to open Snowy when you sign in to your computer.
- Install this version by hand: rc12 doesn't offer it as an update.

## 0.1.0-rc12 · 2026-09-30

Better speech recognition, no more echo without headphones, and updates that install themselves.

- English and 24 other European languages use NVIDIA Parakeet on computers that transcribe on the processor; words appear about 1.5 seconds after they are spoken instead of 7 to 20.
- No more echo: without headphones, what the other side said no longer shows up again under "You" (Settings › Audio, on by default).
- The live transcript grows in place instead of retyping itself every second or two.
- Meetings no longer freeze or drift, and a stalled speech recognizer restarts itself.
- Updates download in the background and install when you choose Restart and update, never during a meeting.
- Settings › Audio shows which speech model is in use and why; download, pause, resume or delete models there.
- If your AI provider refuses a model, Snowy moves to the next one and Settings › AI says which.
- Smaller fixes: the Windows installer has the Snowy icon, and no grey squares around the Command Bar on light backgrounds.

## 0.1.0-rc11 · 2026-09-28

rc11 is the first build of the rebuilt Snowy app, and the first that runs on a Mac as well as on Windows.

- A meeting companion with a small dock, a Command Bar, a live transcript, Say Next, Assist, questions with citations, automatic summaries and titles, follow-up email drafts and memory across your meetings.
- Transcription runs on your computer. The speech model (about 630 MB on most computers) is downloaded and checked at first start; English uses NVIDIA Parakeet.
- A Meetings window with search, and each meeting's Summary, Transcript, Recordings and Usage, with export, delete and resume.
- Bring your own AI: OpenRouter (browser sign-in or key) or an OpenAI key.
- Meeting detection for Zoom, Teams, Google Meet and Webex, which always asks and never starts on its own.
- Screen context for typed questions, opt-in per session.
- Settings for audio devices with live level bars, shortcuts, launch at login and running setup again.
- Fixed before release: a freeze a few minutes into a meeting, and transcript text that arrived 7 to 20 seconds late.
- On a Mac, meeting audio needs macOS 14.2 or later. This build has no automatic updates.

## 0.1.0-rc10 · 2026-09-23

The bar becomes the Snowy dot, one AI model runs everything, the cue card can search the web, and local AI models return.

- A small dot floats over your calls: click to start recording, click again to end, right-click for the menu.
- The cue card (the meeting panel) is its own window beside the dot, and can be resized.
- A silent meeting ends itself after 10 minutes by default; choose 5, 20, 30 or never in Settings.
- One AI model for chat, the cue card, notes, titles and the follow-up email, picked from the chip in the chat bar.
- The cue card can search the web through your provider. It is off at the start of each meeting, and sources appear under the answer.
- Local AI models are back, each labelled with the memory it needs and what it gives up.
- New checks: Test microphone, Test system audio and Test transcription.
- Speech setup tells the truth: a missing key or model reads "Needs key" or "Needs download" instead of "Active".
- Fixed: the transcript of a meeting started from the dot is saved every 30 seconds, and a provider's error shows its own message.

## 0.1.0-rc9 · 2026-09-15

The meeting panel answers like an advisor, transcripts get a second careful pass, meeting audio is kept with its note, and updates are found again.

- Asked what to say, the panel gives two or three sentences in your own voice first, then the reasons, each tied to something said in the meeting.
- Setup asks your language first and downloads the right speech models for it; English speakers had been given the multilingual ones.
- After a meeting transcribed on your computer, a slower, more accurate model goes over the whole recording and replaces the live captions (on by default).
- Each meeting's audio is saved as one MP3 with its note, with playback, Download and Show in folder; a switch in Settings turns it off.
- The provider card in Settings is the switch: click one that has a key to use it. OpenRouter is now a provider like the others.
- Chat and write-ups use cloud AI only; speech recognition still runs on your computer.
- Updates find the next release again, and a banner offers Download, then Restart to update. Install rc9 by hand once.
- Fixed: notes on gpt-5.5 no longer fail.

## 0.1.0-rc8 · 2026-09-11

The meeting panel is rebuilt to see every screen and answer in one clear shape, and the app learns to update itself.

- With the eye on, answers can read every display (up to three), and the panel hides itself from that picture.
- One answer shape: a direct line, up to four key facts, and the exact words to say, with a copy button.
- A simpler panel: the ask bar with quick actions, the answer thread, and one toolbar.
- Fast answers give up after 30 seconds and Thinking answers after 90, instead of spinning.
- Cmd/Ctrl+Shift+K shows and hides the bar out of the box, and the bar can be made wider or narrower.
- Automatic updates: Snowy checks at launch and every four hours and installs on your click. Mac builds can check but not install yet.
- Search finds a note from a question in plain words, and untitled meetings are named by date and time.
- macOS: the Globe key shows the bar only on a tap, so Fn shortcuts work again.
- Fixed: notes failing on GPT-5.6, and light text on the light theme.

## 0.1.0-rc7 · 2026-09-02

Answers come at two speeds, the bar and meeting panel turn to dark glass, and setup comes down to a single API key.

- Entering a provider key sets up every feature with a suitable model; a choice you made yourself is kept.
- A model chip where each model is used (chat, the meeting panel, the follow-up email) replaces the model settings pages.
- The meeting panel has a Fast or Thinking switch, and Think deeper refines a fast answer.
- Answers appear as formatted cards and stay as a thread you can scroll back through.
- An eye toggle lets a question look at your screen too (off by default).
- Resume meeting records another session into the same note, with one write-up.
- Ask the chat to change a shortcut or open a Settings page, and it does.
- Shortcuts are one list: click one and press the new keys. Setup lets you pick a text size.
- Fixed: Back to notes works at larger text sizes.

## 0.1.0-rc6 · 2026-09-01

The assistant bar becomes the front door: daily use starts and ends at the small bar on top of your screen.

- After setup, the bar appears at every launch, one click from recording. The main window opens when you ask for it, or when a meeting ends with a write-up to read.
- Clicking the tray icon shows the bar.
- The bar is visible in screen shares by default; a new Hide from screen sharing switch hides the bar and the meeting panel.
- While a meeting records, the bar turns into the meeting panel in place.
- Listen is now called Start meeting.
- A warning icon on the bar lists what's left to set up, and speech model downloads show their progress there.
- Settings has a cleaner look, and Replay onboarding runs setup again while your notes, keys and history stay.

## 0.1.0-rc5 · 2026-08-31

A big simplification: Snowy is rebuilt around one loop, start a meeting and get the write-up.

- Setup asks one plain question (private on this computer, or an online service) and downloads the right speech model for you, without making you wait.
- The assistant shortcut opens a compact bar: type a question, or press Listen to start a meeting.
- A redesigned live meeting panel with quick actions: What should I say?, Recap so far and What's still open?
- The transcript is hidden by default during a meeting; one click shows the last few lines.
- Home is your meeting history by day, with search in the window header.
- A meeting opens on its Summary, with a new Follow-up email button that drafts the email for you to edit and send yourself. Snowy never sends anything.
- Removed: creating notes by hand (notes you already typed still open), write-up templates, and the extra default folders.
- Calendar sync and audio-file upload are hidden for now.

## 0.1.0-rc4 · 2026-08-26

Snowy learns that meetings repeat: a recurring meeting starts already briefed on last time, and long meetings hold up better.

- A recurring meeting shows when it last met and how many items are still open, with a one-click What's still open?
- The assistant is briefed before anyone speaks with the last meeting's decisions and commitments, and where they stand now.
- Write-up templates: 1:1, Standup, Sales call, Interview, Planning or standard notes, remembered for the next meeting of the same series.
- Copy recap for sharing pastes cleanly into Slack or an email.
- Note search finds meaning, not just matching words, and shows the passage that matched.
- The meeting assistant gets ready as the meeting starts, not at the first question.
- Meeting audio that stops mid-meeting (often after the laptop sleeps) restarts itself; if it can't, the panel says "Microphone only".
- Fixed on Windows: a damaged download no longer looks like a success.

## 0.1.0-rc3 · 2026-08-24

The meeting assistant gets two speeds, and each chat knows what it should, including facts that changed after a note was written.

- Fast answers come straight from the meeting; Thinking takes longer and also searches your past notes, naming the ones it used.
- A Fast answer offers Check past notes, which asks the same question again in Thinking mode.
- A note's chat knows when something in it was changed in a later meeting, and says so instead of quoting the old fact.
- The main chat knows both what you owe people and what they promised you.
- A space or folder chat focuses on the open items in its own notes.
- Chatting in a very long meeting note no longer resends the whole transcript with every message.
- Fixed on macOS: the window buttons no longer cover the section title.
- Fixed: buttons that open Settings on a particular page land on that page.

## 0.1.0-rc2 · 2026-08-21

The meeting panel becomes the place where the meeting happens, local captions get much faster, and Home says plainly what Snowy can do.

- Starting a meeting opens a side panel with a suggested line, a short live transcript and a question box. It stays out of screen shares.
- Suggestions are ready when the other side stops talking, drawn from the meeting so far and your past notes.
- Ask during the call: answers come from the live meeting first, then your notes, and name the notes they used.
- Local captions now arrive word by word instead of a sentence at a time, labelled You and Others.
- Transcription setup has a Basic mode that picks and downloads the right model for your computer.
- A card on Home says what works now and what still needs an AI model.
- "Note Formatting" in Settings is now called Actions.
- Fixed: discarding a meeting no longer writes it up first, and saving without an AI model no longer interrupts you with a setup prompt.
- Fixed: buttons that open a Settings page land on that page, and the transcript no longer scrolls away from what you were reading.

## 0.1.0-rc1 · 2026-08-19

The first release candidate carrying the Snowy name. This was the first version of the app, which was later rebuilt from rc11 on.

- Records your microphone and the computer's sound separately, so both sides of a call are captured without a bot joining the meeting.
- Notices meetings when Zoom, Teams, Webex or FaceTime opens, when the microphone goes live for a browser call, or from your calendar, and asks before recording.
- Keeps the 45 seconds before you accept, so a meeting doesn't start mid-sentence.
- Transcribes on your computer by default, in 58 languages; cloud transcription is optional, with your own API key.
- Writes notes when you stop recording: a summary, decisions and action items.
- Search finds meetings by meaning, not only by exact words, and a chat assistant answers across your notes with links to its sources.
- Remembers decisions, commitments and people across meetings, and keeps them up to date as they change.
- Works with Google, Microsoft and Apple calendars, with notes linked to their events.
- No account and no telemetry; your API keys are stored securely on your computer.
- Builds are not signed yet, so Windows and macOS warn on first launch.

## 0.1.0-rc.6 · 2026-08-14

The same app as rc.5, published again so it could be tested on Intel Macs as a release of its own.

- Installers for Windows and for Apple Silicon and Intel Macs.
- No changes to the app since rc.5.

## 0.1.0-rc.5 · 2026-08-13

A test build with an installer for each kind of computer.

- Installers for Windows and for Apple Silicon and Intel Macs, all from the same build.
- The installers are not signed yet.

## 0.1.0-rc.4 · 2026-08-13

This was a test build of Snowy's first version (then called Snowi), and the first one to include a Mac installer.

- A Mac installer alongside the Windows one, for testing only.
- The installers are not signed yet.
