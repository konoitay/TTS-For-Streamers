# TTS-For-Streamers (Voicebox)

A text-to-speech overlay for streamers, in English and Hebrew, that works with Twitch and Kick. It's a single file, `voicebox.html`, with no install, account or API key.

## What it does

- Reads chat aloud with an animated caption card. Each word lights up as it's spoken.
- You choose who gets read: anyone using `!tts`, only mods and VIPs (plus people you pick), or every message. Settings, then "Who and what", has per-group control.
- Reads Kick subs, gifted subs and Kicks, and Twitch bits and subs, automatically. StreamElements and Streamlabs tips are optional.
- Detects Hebrew automatically: Hebrew messages switch to a Hebrew voice and show right to left.
- **Free AI voices (default):** natural voices that run on your own computer, in any browser (Brave, Chrome, Edge, Firefox) and inside OBS, with no account or key. Hebrew: Omer and Liat, studio voices made from real Israeli speakers, plus Shaul and Noa, lighter voices for slower computers. English: 12 voices with American, British, Scottish, Irish, Australian and Indian accents. Mixed Hebrew and English messages use both voices. Speech starts within a moment: each line plays piece by piece while the rest is still being made.
- **Your own Hebrew voices:** in Settings, Voice, "Make your own Hebrew voice", record about 15 seconds of someone talking (yourself, or a friend or mod who agreed) and the studio engine reads chat in their voice and accent. The recording stays on your computer. Own voices play from the page; an OBS browser source uses Omer instead.
- Other voice providers: classic stream voices (no setup), browser voices (Edge has natural Hebrew Avri and Hila), Microsoft Azure (natural Hebrew, free key), Google Cloud (about 30 natural Hebrew voices, free key) and ElevenLabs (most human-sounding, key).
- 10 card themes (Studio, Paper, Caption, Bubble, Lower third, Arcade, Holo, Sticker, Kick, Neon), 6 entrance animations, 6 positions, size, accent colour and a voice visualizer (bars, wave, line, dots, orb).
- Reads subs, gifted subs, Kicks, bits, tips and Kick channel point rewards out loud. Voicebox is TTS-only by default: its own alert pop-ups, confetti and sounds are off, since most streamers already have alerts. Turn them on under Settings, Overlay if you want them.
- Works next to BotRix and other chat bots: bots (BotRix, KickBot, Kicklet, Nightbot, StreamElements and more) are never read, other bots' commands like `!points` are skipped, and a bot can still trigger the voice if its message starts with a prefix you choose (for example `TTS: name: message`).
- A hands-on guided tour: press **How to use** and do each step in the real app.
- Safety options: approve messages first, set a cooldown, cap the length, skip links and block words. Mods can type `!skip` in chat.

## Setup

1. Download `voicebox.html` and open it in any browser on your streaming PC. The first time, each free AI voice downloads once (about 60 to 75 MB).
2. Press **Settings**, then **Connect**. Type your Kick (or Twitch) channel name and press **Connect**. The dot at the top turns green when it's working.
3. Under **Who gets read**, pick an option. Most streamers use **Anyone using !tts**: a viewer types `!tts hello` and it says "hello".
4. In **Settings**, then **Voice**, pick your English and Hebrew voices and press **Test English** and **Test Hebrew**.

Press **How to use** in the app at any time to see a 5-step tutorial.

## Add it to OBS

**Option A: browser source (recommended)**

1. In Voicebox, keep **Free AI voices** (or pick **Classic stream voices**) under Settings, then Voice.
2. Press **Copy OBS link**.
3. In OBS, add a **Browser** source, paste the link as the URL, set 1920 × 1080, and tick **Control audio via OBS**.
4. If you change settings later, copy the link again and paste it into the source.

The link contains your settings, including any tips token. Never show it on stream.

**Option B: window capture**

Use this when you want browser voices, such as Edge's natural Hebrew voices Avri and Hila.

1. Keep Voicebox open in Edge or Chrome.
2. Under **Look**, set the preview background to **Green screen** and press **Full screen** on the preview.
3. In OBS, add a **Window Capture** of that window with a **Chroma Key** filter. Audio comes through desktop audio, or add an Application Audio Capture for the browser.

## Notes

- **Kick:** Voicebox asks Kick for its current chat key each time (Kick rotated it in October 2026). If the chatroom can't be found automatically, the app shows a link to your channel's info page; copy the number after `"chatroom":{"id":` into the Chatroom ID box. If Kick refuses or can't be reached, the reason shows under the Kick row. In Brave, turn Shields off for the page if chat won't connect.
- **Free AI voices:** they're [Piper](https://github.com/rhasspy/piper) voices run in the browser with onnxruntime-web. Hebrew text gets its vowels from the ReNikud model (`models/renikud.onnx`). Voices download once and are kept in the browser's storage (IndexedDB), also when the page is opened as a local file. Speech is streamed: each line starts playing as soon as its first piece is ready. Omer and Liat are [Pocket TTS](https://github.com/thewh1teagle/pocket-tts-onnx) Hebrew voices (CC BY 4.0), which also power "make your own voice". Credits and licences are in `models/README.md`.
- **Classic stream voices:** they use the free StreamElements voices (Brian, Amy and others) and Google's voices (other accents and Hebrew). These are unofficial public endpoints and could change.
- **Chat permissions:** roles come only from Twitch and Kick badges, never from names. Chosen people are matched by login name, the command must start the message, hidden characters are stripped, and banned words are also caught when disguised (spaced out or with numbers for letters). With "Approve messages first" on, messages attached to subs, bits and Kicks wait for approval too. At most 25 chat messages wait in the queue at once, so a raid can't bury everything.
- **Keyboard:** in the browser window, Esc leaves full screen, S skips and P pauses.
