# Live Show Desktop feature walkthrough

Version 0.10.5 · December 2026

Live Show Desktop is a Windows app for watching Whatnot live shows in a bigger, cleaner window, with clips, live card prices, chat announcements and giveaway alerts. This guide covers version 0.10.5.

It is an unofficial app, not made by Whatnot. It runs the real whatnot.com site inside its own window, so everything you can do on the website still works, and the app adds its tools around it. Giveaways are still entered in the Whatnot app on your phone: this app tells you when one is live.

## Installing and signing in

Setup takes three short steps, and you sign in on Whatnot's own page, so the app never sees your password or codes.

1. **Install.** Download the latest installer from [Releases](https://github.com/justindgray/live-show-desktop-releases/releases/latest) and run it. It isn't signed yet, so Windows SmartScreen may warn you: click **More info**, then **Run anyway**.
2. **Welcome.** Read the notes about giveaways, your sign-in and the unofficial status, tick **I understand**, then click **Continue**.
3. **Website sign-in.** Click **Open whatnot.com sign-in** and log in the same way you do in your browser. If your account uses two-step verification, approve it the way you normally do, for example on your phone. Then click **Done signing in**. If you're already signed in, click **I'm already signed in**.
4. **Done.** Click **Start watching**.

Your sign-in is kept, so you only do this once. To go through it again, open **⚙ ▾ > Run setup again…** or the same button in Settings.

Updates install themselves. The app checks when it starts and every few hours, downloads new versions in the background, and shows a **⟳ Restart to update** button in the toolbar. Click it when you're ready, or the update installs the next time you close the app.

## Watching a show

Open any live show and the video takes all the spare room, with the toolbar along the top. Each tab is a whatnot.com page: **＋** opens a new one, **×** on a tab closes it, and a dot marks a tab with a live show. Your tabs come back the next time you start the app. Links outside whatnot.com open in your normal browser.

| Toolbar button | What it does |
| --- | --- |
| ← → ⟳ ⌂ | Back, forward, reload, Whatnot home |
| ✂ Clip | Saves the last minute of the show as a video (see Clips) |
| 📣 Auto ▾ | Announcements: post a saved message, or turn automatic posting on or off |
| 🏆 Wins | Counts a viewer's giveaway wins in this show and posts it to chat |
| 💲 Prices ▾ | Checks the card on screen, or watches for cards and shows their prices |
| 🎁 chip | Shows while a giveaway is live |
| Theater | Video and chat fill the window; the site header is hidden |
| Shop | Shows or hides the Shop column |
| Chat | Shows or hides chat |
| A− / A+ | Smaller or bigger chat text |
| ⛶ | Full screen (or press F11; Esc leaves it) |
| ⚙ ▾ | All options and Settings |

The switched-on 📣 and 💲 buttons turn yellow, and their label says what is on, such as **Auto: On** or **Prices: Auto + chat**.

**Chat.** Drag the left edge of the chat column to make it wider or narrower. **⚙ ▾ > Pop out chat** puts chat in its own window with its own text size and style, and **Dock chat** brings it back. In theater mode and small windows, chat is drawn over the video, and **Chat style over video** picks how it looks: Phone, Outline, Strong or Off. **Dark chat** gives the docked chat column a dark theme.

**For moderators.** In Settings, **Hide muted messages** hides the messages Whatnot marks in red (they still show in the Muted tab), and **Hide moderator-only messages** hides the ones with a dashed outline. Both change only your own view.

**Auto "Let's Go"** closes the site's Welcome dialog when a show opens. It is on by default.

## Giveaways

The app alerts you the moment a giveaway goes live, and you enter it in the Whatnot app on your phone, because Whatnot only takes giveaway entries there.

- **Chime:** a short sound when a giveaway starts.
- **Banner:** a banner at the top of the show that closes by itself after 5 seconds.
- **🎁 chip:** stays in the toolbar while the giveaway is live, with the item's name. It reads **🎁 Entered ✓** or **🎁 Not eligible** when the site shows that.

Turn the chime and the banner on or off under **Settings > Giveaways**.

**🏆 Wins** counts how many giveaways a viewer has won in the show you have open. Click it, type a username or click one of tonight's winners in the list, then post. The app posts a line such as "*name* has won 3 giveaways tonight. W *name*" to chat from your account. Wins are counted while the show is open in the app, and moderators and co-hosts also get the show's Activity list. A restart during the show doesn't lose the count.

## Card prices

The app reads the Pokémon card shown on the show's video, works out which card it is, and shows what it sells for in the corner of the show. Out of the box the price is **TCGplayer's market price** for the card, not eBay sales.

**How to use it,** from **💲 Prices ▾** or **Settings > Card prices**:

- **Check the card on screen now:** one look at the card that is showing right now.
- **Watch for cards automatically:** looks at the video every few seconds and updates the price box when a new card appears.
- **Reply in chat with the prices automatically:** posts a found card's prices to the show's chat from your account, once per card. It only posts when it is sure which card it is.
- **When the host says "Scan":** listens to the show's sound for the word "scan", then checks the card and posts its price. When it isn't sure, it shows the closest cards in the corner instead of posting.

**More than one version.** Many cards come in several versions, such as normal, reverse holo, holo, or a Poké Ball or Master Ball pattern, each with its own price. The price box lists every version with its own price and its own **Post this version** button, plus **Post all versions**. The app can't yet tell from the video which version is being shown, so it never posts one by itself: you pick it.

**How it reads the card.** It uses the name, HP, attacks, and the card number at the bottom left when the picture is sharp. The video is read on your computer, and only the card's name and number go out to the price services.

**Optional price keys,** under Settings, each kept on your computer only:

| Key | What it adds |
| --- | --- |
| TCG API key (tcgapi.dev) | eBay sold prices, raw and PSA 10, last sale and averages. eBay prices need its paid Pro plan; without it you still get the TCGplayer market price |
| eBay developer keys (developer.ebay.com, free) | What Chinese cards are listed for right now, raw and PSA 10. These are asking prices, not sold prices |
| PikaQian key (pikaqian.com) | Names the exact Simplified Chinese card and links to its prices. Prices in the app need its Hobby plan (raw) or Pro plan (PSA 10) |

## Announcements and spoken phrases

Announcements are saved chat messages, mainly for moderators, that the app posts to the show's chat from your account, either when you click or when a trigger happens.

**Set them up** in **Settings > Announcements**, or **📣 ▾ > Edit announcements…**. Click **+ Add announcement**, then give it:

- an optional nickname, such as "Shop plug"
- the message, up to 200 characters
- a trigger: **When a giveaway starts**, **When I open a live show**, **Every few minutes** (1 to 240), **When I hear a phrase**, or **Only when I click Post**

Each one has its own on/off switch, ↑ ↓ to reorder, **Post now**, and ✕ to delete.

**In the message,** write `{item}` to put in the giveaway's item name, and emoji codes like `:fire:` become the emoji. Start with `/announce` to post it as a pinned announcement, or `/hide` so only hosts and mods see it.

**Posting.** **Post automatically** (in Settings or 📣 ▾) turns the triggers on. Several messages on the same trigger take turns. Posts are at least 15 seconds apart, never while you're typing in chat, and never while an announcement is already showing. To post one by hand, pick it from **📣 ▾** while a show is open.

**Spoken phrases.** Turn on **Listen for spoken phrases** to post the announcements set to **When I hear a phrase**, even with Post automatically off. **Listen to** picks **The show** (hears the host) or **My microphone** (hears you). Separate several phrases with commas. A drawn-out sound such as "ehhh" or "ahhh" counts only when it is held. Settings shows what it is doing and the last thing it heard.

The speech recognizer runs inside the app and listens only for your phrases. Nothing is recorded or sent anywhere. It only knows English dictionary words, so for slang write a sound-alike next to it, for example "choppas, choppers".

## Clips

**✂ Clip** saves the last 55 seconds of the show plus the next 5 as a video on your PC, with the live chat drawn over the video.

When the clip is ready, a card pops up with:

- **Drag to share:** drag it straight into Discord, a message or a folder
- **Copy clip:** copies the video file, ready to paste
- **Copy Discord size:** a smaller copy that fits Discord's 10 MB limit
- **Play with sound**, **Edit length** and **Show in folder**

**Editing a clip.** Open **⚙ ▾ > My clips… (edit length)** or **Edit length** on the card. Pick a clip on the left, then set the start and end with **\[ Start here** and **End here \]** (or the \[ and \] keys). The arrow keys move 0.1 second, or 1 second with Shift, and Space plays the part you keep. **Save trimmed clip** saves it, with an option to replace the original (which goes to the Recycle Bin).

**Clip settings,** under **Settings > Clips**:

- **Chat in the clip:** on by default
- **Clip quality:** 1080p is the show's full quality, about 60 MB a clip; 720p is about half that
- **Save clips to:** pick or open the clips folder
- **Keep extra footage:** also saves 30 seconds before and after each clip, so you can make it longer later in the editor. It takes about 60 MB more per clip. **Delete extra footage** in the editor frees that space.

## Settings and help

Every option lives in **⚙ ▾ > Settings…**, grouped as Layout & video, Chat, Clips, Giveaways, Card prices, Announcements, Behavior, and Setup & help. The quick ones (theater mode, pop-out chat, chat text size, chat style, dark chat, full screen) are also right in the ⚙ ▾ menu.

Under **Setup & help**:

- **Run setup again:** the welcome and website sign-in steps.
- **Report a problem:** saves a small zip to your Desktop with the app's log, version and PC info, and no sign-ins or codes. Send that zip along when you report a problem.
- **Diagnostics log:** opens the log folder. The log stays on your computer.
- **Version:** shows which version you have.

If you used a version before 0.10.0, Settings may offer to remove the old virtual phone files, which take several GB and aren't used any more.

## Known limits

- **Giveaways are alert-only.** The app can't enter them; enter in the Whatnot app on your phone.
- **Card prices are TCGplayer market prices,** not eBay sales. eBay sold prices need a paid TCG API Pro key.
- **Card versions aren't recognized from the video yet.** Every version is listed with its own price, and you pick the one to post.
- **Card reading needs a clear view.** A blurry or partly hidden card may give a few close matches instead of one answer, and nothing is posted then.
- **Spoken phrases only know English dictionary words.** Write a sound-alike for slang, such as "choppas, choppers".
- **Windows only, and unsigned.** SmartScreen may warn on install.
- **Unofficial.** Whatnot can change its site at any time, which may break a feature until the next update.
