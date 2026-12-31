# Live Show Desktop feature walkthrough

Version 0.10.30 · December 2026

Live Show Desktop is a Windows app for watching Whatnot live shows in a bigger, cleaner window, with clips, live card prices, chat announcements and giveaway alerts. This guide covers version 0.10.30.

It is an unofficial app, not made by Whatnot. It runs the real whatnot.com site inside its own window, so everything you can do on the website still works, and the app adds its tools around it. Giveaways are still entered in the Whatnot app on your phone: this app tells you when one is live.

## Installing and signing in

Setup takes three short steps, and you sign in on Whatnot's own page, so the app never sees your password or codes.

1. **Install.** Download the latest installer from [Releases](https://github.com/justindgray/live-show-desktop-releases/releases/latest) and run it. It isn't signed yet, so Windows SmartScreen may warn you: click **More info**, then **Run anyway**.
2. **Welcome.** Read the notes about giveaways, your sign-in and the unofficial status, tick **I understand**, then click **Continue**.
3. **Website sign-in.** Click **Open whatnot.com sign-in** and log in the same way you do in your browser. If your account uses two-step verification, approve it the way you normally do, for example on your phone. Then click **Done signing in**. If you're already signed in, click **I'm already signed in**.
4. **Done.** Click **Start watching**.

Your sign-in is kept, so you only do this once. To go through it again, open **⚙ ▾ > Run setup again…** or the same button in Settings.

Updates install themselves. The app checks when it starts, every 30 minutes, and whenever you come back to its window. It downloads new versions in the background, and the toolbar shows while one is downloading. Then a popup asks **Restart now** or **Later**. If you pick Later, the update installs the next time you close the app. To check right away, use **Check for updates** in **Settings > Help**.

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
| ⊞ Multiview | Watches two open shows at once (see Multiview) |
| ⚙ ▾ | All options and Settings |

The switched-on 📣 and 💲 buttons turn yellow, and their label says what is on, such as **Auto: On** or **Prices: Auto + chat**.

**Chat.** Drag the left edge of the chat column to make it wider or narrower. **⚙ ▾ > Pop out chat** puts chat in its own window with its own text size and style, and **Dock chat** brings it back. In theater mode and small windows, chat is drawn over the video, and **Chat style over video** picks how it looks: Phone, Outline, Strong or Off. **Dark chat** gives the docked chat column a dark theme.

**For moderators.** In Settings, **Hide muted messages** hides the messages Whatnot marks in red (they still show in the Muted tab), and **Hide moderator-only messages** hides the ones with a dashed outline. Both change only your own view.

**Auto "Let's Go"** closes the site's Welcome dialog when a show opens. It is on by default.

## Multiview: two shows at once

Multiview puts two live shows on screen together, each with its own chat and sound.

1. Open two shows in tabs.
2. Click **⊞ Multiview**. The shows sit side by side on a wide window and stacked on a tall one.
3. Drag the bar between them to give one more room. The **⊞** menu changes the layout and swaps the two shows.

**Each show has its own chat:** beside the video when there's room, under it in tall narrow spaces, and over the video when space is tight. Each show also has its own chat text size and its own **Theater**, **Shop** and **Chat** buttons.

**The active show.** Click a show to make it active; it gets a yellow frame. **✂ Clip**, **📣**, **🏆**, **💲** and spoken phrases work on the active show. Nothing switches it by itself.

**Sound.** Each show has its own volume slider, and the active show is louder by default. The **⊞** menu offers **Follow the action** (the louder show is turned up) or **Both the same**, and sets how quiet the other show gets.

**Pop a show out.** **⧉** on a show's bar opens it in its own window that you can resize and that stays on top of other windows (**📌** turns that off). Its chat fits the window, and you can type in it. To make it the active show, click its video (that also turns it up) or **Make this the active show** on its bar. Clicking or typing in its chat doesn't switch it. Closing the window puts the show back next to the other one.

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

**More than one version.** Many cards come in several versions, such as normal, reverse holo, holo, or a Poké Ball or Master Ball pattern, each with its own price. The price box lists every version with its own price and its own **Post this version** button, plus **Post all versions**.

- **Pattern versions are spotted from the video.** For Poké Ball, Master Ball and other pattern printings, the app compares the video with each version's picture and marks the one it sees with ★. "Scan" and automatic replies then post only that version's price. When it isn't sure, nothing is starred and you pick.
- **Plain and reverse holo can't be told apart yet,** so both stay listed for you to pick.
- **A regular card and its Illustration rare** are told apart by picture.
- **More cards:** Trainer Gallery, Galarian Gallery and other subset cards are priced too, and older printings the catalog leaves out are added to the list.

**"Scan" details.** Said while a check is already running, it posts what that check finds. If it can't read a card right then, it uses the card found in the last 15 seconds. It follows the **How sure before replying** setting (see Spoken phrases).

**If cards stop being found** after a long show: older versions ran out of memory after 15 to 60 minutes. From 0.10.21 the card reader stays working, and restarts itself if it ever gets stuck.

**How it reads the card.** It looks at the card's picture as well as its text: the name, HP, attacks, and the card number at the bottom left when the picture is sharp. The video is read on your computer, and only the card's name and number go out to the price services.

**Pack openings.** Reading the picture finds cards more often, especially when cards are flipped by quickly in a pack opening. A card the picture is sure of is shown even if it's gone before the app would normally settle on it, and cards from the set already seen in the show are preferred. Packs and cards sitting in the background are ignored. This happens by itself; there is nothing to switch on.

**Optional price keys,** under Settings, each kept on your computer only:

| Key | What it adds |
| --- | --- |
| PokeInvest key (free) | Sold prices for the recognized version, raw and PSA 10 (medians), next to TCGplayer's price. The price box says why when they're missing (no key, daily limit reached, or no recent sales) |
| CompSniper key (compsniper.com, free) | eBay sold prices, raw and graded (PSA 10 and PSA 9), in the price box and in chat replies: the average of up to 5 sales within 30 days of the newest sale, or the last sale with its date. Rare cards look back up to 3 years. A free account gives 100 lookups a month; each new card uses 1-2, and a card is remembered for 6 hours. Saving the key switches it on (added in 0.10.38, improved in 0.10.39) |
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

**Spoken phrases.** Turn on **Listen for spoken phrases** to post the announcements set to **When I hear a phrase**, even with Post automatically off. **Listen to** picks **The show** (hears the host) or **My microphone** (hears you). Separate several phrases with commas. A drawn-out sound such as "ehhh" or "ahhh" counts only when it is held, and stretched words like "thaaaat" don't count. If one thing the host says holds several of your phrases, each one gets its reply. Settings shows what it is doing and the last thing it heard.

**Fewer false replies.** **How sure before replying** (Relaxed, Normal or Strict; Normal by default) sets how close a match must be. Stricter skips more misheard words from music or chatter, but may miss a quiet or fast one. A phrase must also show up in a full transcript of what was said, and a reply that would go out more than 10 seconds late is dropped instead.

The speech recognizer runs inside the app and listens only for your phrases. Nothing is recorded or sent anywhere. It only knows English dictionary words, so for slang write a sound-alike next to it, for example "choppas, choppers".

**Raids.** Under **Settings > Announcements > Raids**, **Announce raids** posts a message to the show's chat from your account when another host raids the show. The basic message is `/announce Follow @{raider} for the raid!!`, using the raider's name from the chat. Change it to anything you like: write `{raider}` for the raider's name and `{party}` for how many people came with them, and **Reset** puts the basic message back. It's off until you turn it on, and it works separately from Post automatically. Each raider is announced once, and with two shows open the message goes only to the show that was raided. If another announcement is still pinned, it waits for that one to go away.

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

Every option lives in **⚙ ▾ > Settings…**, in tabs: **Show & chat**, **Card prices**, **Announcements**, **Giveaways**, **Clips** and **Help**. Settings remembers the last tab you used, and the menus open the right one. The quick ones (theater mode, pop-out chat, chat text size, chat style, dark chat, full screen) are also right in the ⚙ ▾ menu.

Under **Help**:

- **Run setup again:** the welcome and website sign-in steps.
- **Report a problem:** opens a short form. Optionally write what went wrong, then click **Send report**: it goes straight to the developer with the app's log, version and PC info, and no sign-ins, passwords or codes. You get a report code back. **Save to Desktop instead** saves the same thing as a zip.
- **Send error reports automatically:** on by default. When the app notices a problem itself, such as a crash or the card reader failing, it sends a report on its own (at most once every 6 hours for each kind). Turn it off here if you'd rather not.
- **Diagnostics log:** opens the log folder. The log leaves your computer only in a report.
- **Version:** shows which version you have.
- **Check for updates:** looks for a new version now. When one is downloaded, **Restart now** installs it.

If you used a version before 0.10.0, Settings may offer to remove the old virtual phone files, which take several GB and aren't used any more.

## Known limits

- **Giveaways are alert-only.** The app can't enter them; enter in the Whatnot app on your phone.
- **Raw card prices are TCGplayer market prices,** not eBay sales. eBay sold prices for raw cards need a paid TCG API Pro key; raw and graded (PSA 10 and PSA 9) eBay sold prices come from your own free CompSniper key.
- **Plain vs reverse holo isn't recognized from the video yet.** Pattern versions (Poké Ball, Master Ball) are; for the rest, every version is listed with its own price and you pick.
- **Card reading needs a clear view.** A blurry or partly hidden card may give a few close matches instead of one answer, and nothing is posted then.
- **Spoken phrases only know English dictionary words.** Write a sound-alike for slang, such as "choppas, choppers".
- **Windows only, and unsigned.** SmartScreen may warn on install.
- **Unofficial.** Whatnot can change its site at any time, which may break a feature until the next update.
