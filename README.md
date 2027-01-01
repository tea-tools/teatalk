# TeaTalk

*Say it in your language. They read it in theirs.*

**Real-time speech translation for VRChat.** You talk normally; the people around you read it in their language, right in the in-game chatbox — while you keep talking.

![Status: Beta](https://img.shields.io/badge/status-beta-blue)
![Platform: Windows x64](https://img.shields.io/badge/platform-Windows%20x64-blue)
![App license: PolyForm Noncommercial 1.0.0](https://img.shields.io/badge/app%20license-PolyForm%20Noncommercial%201.0.0-lightgrey)
![Latest release](https://img.shields.io/github/v/release/tea-tools/teatalk?include_prereleases)

`Free to use · No account · Windows`

---

## What it feels like

You join a world, someone says hi in a language you don't speak, and you just... answer. You speak normally into your mic. A beat later, your words land in the VRChat chatbox in their language — no menus, no stopping mid-sentence, no copy-pasting into another window. Flip to transcribe mode and it captions your own voice instead, clean and live.

The local speech-recognition path needs no account or API key. Enable TeaTalk, select your microphone, and approve the local model download when prompted before you start listening.

---

## Why you'll like it

- 🗣️ **Speak, don't type.** Your voice becomes chatbox text in another language while you keep talking — live, no menus, no stopping mid-sentence.
- 🆓 **Free out of the box.** Speech recognition runs on your PC (local Whisper); translation is built in (Microsoft Edge or Google, and each can back the other up). No account, no API key.
- 🔇 **Mute players are first-class here.** Switch on **Ignore mute** and TeaTalk turns your speech into chatbox text even while your VRChat mic is muted — so you're always in the conversation.
- 🧠 **Translation that follows the conversation.** Bring your own OpenRouter key and TeaTalk carries context between lines — pronouns, follow-ups, and names stay consistent instead of each sentence being translated cold. (The free path needs no key.)
- 🎨 **Actually designed.** A soft "Pastel Glass" interface, light and dark themes, and one consistent style across every module — an OSC tool that feels like it belongs in VRChat.
- 🔀 **Translate or transcribe.** Post your words in another language, or caption your own speech as-is. One click to switch.
- 💬 **Live captions.** Watch your words appear in the chatbox as you speak, before the finished translation lands. On by default — you can turn it off in **Chatbox** settings. Early text is a best guess and can change.
- 🌐 **Auto-detects your language.** Just talk — TeaTalk figures out what you're speaking. Prefer to pin one language? Pick it, and local recognition gets faster.
- 📝 **Reads the way you want.** Show the original first, the translation first, or translation only.

---

## Download

**[Download TeaTools v0.1.0-beta.5 for Windows x64](https://github.com/tea-tools/teatalk/releases/download/v0.1.0-beta.5/TeaTools-win-Setup.exe)** — digitally signed installer. [Release notes](https://github.com/tea-tools/teatalk/releases/tag/v0.1.0-beta.5).

1. Download **TeaTools-win-Setup.exe**.
2. Close an older running copy, then run the installer.
3. In VRChat, enable OSC: **Action Menu (R) → Options → OSC → Enabled.** TeaTalk finds VRChat automatically once OSC is on.

The installed app checks for new releases and asks before downloading and installing an update. Choose **Install and restart** to update, or **Not now** to keep using your current version. See [Updating TeaTools](docs/updating.md).

> **First launch:** a new signed build can still receive a Windows reputation warning. Download only from the official release page and check the publisher before deciding whether to run it.

**You'll need:** Windows (64-bit) · VRChat with OSC enabled · a microphone.

---

## How it works (and what's free)

The **default path is free and runs on your machine:**

- **Speech → text** happens **on your PC** with local Whisper. Your voice audio isn't sent to a server on this path.
- **Translation** uses free, keyless engines: Microsoft Edge by default, or Google if you pick it. If one has trouble, TeaTalk tries the other where your languages allow. If neither can translate a line, TeaTalk tells you it wasn't sent.

That's the whole free path. No account, no key, no catch.

### Optional power-user mode: bring your own OpenRouter key

Add your own [OpenRouter](https://openrouter.ai/) API key and translation stops working line-by-line and starts working like a conversation:

- **Conversation memory** — hands the model your recent back-and-forth (0–10 messages, 4 by default) so pronouns, follow-ups, and the running topic carry from one line to the next instead of each sentence being translated cold.
- **Your glossary** — pin names, jargon, and in-game terms so they come out the same way every time; no more your friend's handle getting "translated."
- **Links and @mentions survive** — URLs and @handles are set aside before translation and restored after, so they always come through intact.
- **Your model, your settings** — choose any OpenRouter model and tune how literal it is (deterministic by default).

API keys are sent to their selected provider when making authenticated requests. They're **encrypted there** with Windows' own protection (DPAPI) — or saved as plain text when Windows can't encrypt them, which TeaTools does rather than lose your key ([what that means](docs/teatalk/settings-reference.md#notes-on-storage)). You never need a key to use TeaTalk.

*Provider names (Whisper, Microsoft Edge, Google, OpenRouter, VRChat) describe what TeaTalk connects to — not endorsements or partnerships.*

---

## Docs

| If you want to… | Read |
|---|---|
| Install it, connect it to VRChat, get your first line into the chatbox | [Getting started](docs/getting-started.md) |
| Understand the Home screen — appearance, audio, ambient, OSC, modules, privacy | [The hub](docs/the-hub.md) |
| Fix the app not starting, OSC not connecting, or a mic that isn't heard | [Troubleshooting](docs/troubleshooting.md) |
| Know exactly what leaves your PC and what doesn't | [Privacy](docs/PRIVACY.md) |

**TeaTalk** — the translation module, in depth:
[start here](docs/teatalk/getting-started.md) · [full guide](docs/teatalk/guide.md) · [every setting](docs/teatalk/settings-reference.md) · [talking while muted](docs/teatalk/staying-muted.md) · [troubleshooting](docs/teatalk/troubleshooting.md)

Something unclear or plain wrong? Say so on [Discord](https://discord.gg/GUdBNfXfbe) — the docs are beta too.

---

## Privacy, honestly

- On the **default path, your voice is turned into text on your own PC** and isn't shipped to a server. (If you opt into a cloud speech engine, audio does leave your PC — that's your choice.)
- **Translation** text goes to the engine you've picked, and to its backup if that engine fails or is slow. Microsoft Edge and Google back each other up. If you bring an OpenRouter key, Google is the backup unless you turn that off.
- **Respect-VRChat-mute is on by default:** TeaTalk follows its configured mute policy; see the [mute guide](docs/teatalk/staying-muted.md) for capture and output behavior.
- **Diagnostics are available in this beta:** automatic crash uploads follow your consent setting; sending a problem report is an explicit action. Reports may contain diagnostic logs, settings and file paths. See the [privacy guide](docs/PRIVACY.md).

---

## This is a beta 🌱

TeaTalk is early and built in the open. Expect rough edges, expect things to change, and expect the occasional bug — "early and honest" is the point, not "flawless." The current version is always the newest one on the [releases page](https://github.com/tea-tools/teatalk/releases).

**Built in the open on [Discord](https://discord.gg/GUdBNfXfbe).** It's just getting started — so the feedback you leave now is the feedback that steers what ships. Come say hi.

If something breaks, collect the app log and the steps that reproduce it. Check logs before sharing them.

---

## License

TeaTalk is part of **TeaTools** (TeaTalk is the translation module; the app is the hub). The TeaTools app is released under the **PolyForm Noncommercial 1.0.0** license — free to use, not open-source-for-commercial-use. The module SDK and UI kit are Apache-2.0, so a module you build against them stays yours to license and sell. See [`LICENSE`](LICENSE) for details.
