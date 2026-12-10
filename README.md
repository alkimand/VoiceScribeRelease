# VoiceScribe

**Free, offline speech-to-text for Windows.**

VoiceScribe turns speech into text right on your PC. It can listen to your **microphone**, to **system audio** (anything playing on your speakers: a call, a video, a podcast), or to **both at once**, and it types the text wherever your cursor is.

> **VoiceScribe is free.** Recording, speech recognition, file transcription, history and all models run locally on your computer: no account, no card, no trial, no time limits.
> The only paid part is optional: **Pro** adds unlimited AI text processing (Summary, Clean text, Translate). Everything else stays free whether you buy Pro or not.

---

## Contents

- [Free vs Pro](#free-vs-pro)
- [Quick start](#quick-start)
- [Recording](#recording)
- [Live dialog](#live-dialog)
- [History](#history)
- [Transcribing files and Zoom recordings](#transcribing-files-and-zoom-recordings)
- [Models](#models)
- [AI text processing](#ai-text-processing)
- [Settings overview](#settings-overview)
- [Privacy](#privacy)
- [System requirements](#system-requirements)
- [FAQ](#faq)
- [Feedback and support](#feedback-and-support)

---

## Free vs Pro

| | **Free** | **Pro** (optional) |
|---|---|---|
| Real-time transcription, no limits | ✅ | ✅ |
| Microphone, system audio, or both | ✅ | ✅ |
| Audio and video file transcription | ✅ | ✅ |
| All speech models (Zipformer, Whisper) | ✅ | ✅ |
| History, search, playback, re-transcribe, speaker separation | ✅ | ✅ |
| Works fully offline | ✅ | ✅ |
| AI text processing (Summary, Clean text, Translate) | 10 requests a day | Unlimited |
| Custom titles for recordings | — | ✅ |

Speech recognition never needs internet or a license. Only AI text processing goes online, because it runs on the VoiceScribe server.

---

## Quick start

1. Download `VoiceScribe_Setup.exe` from the [Releases](../../releases) page and run it. You don't need admin rights.
2. Open **Settings → Models** and download a model for your language. See [Which model should I choose?](#which-model-should-i-choose)
3. Go back to **Dashboard**, pick a source (**Microphone**, **System** or **Both**) and press **Start Recording**, or press the global hotkey `Win + Ctrl` in any app.
4. Speak. When you stop, the text is typed at your cursor and saved to **History**.

![Dashboard](screenshots/dashboard.png)

---

## Recording

### Audio sources

Pick the source on the Dashboard or in **Settings → Audio**:

| Source | What it records | Good for |
|---|---|---|
| **Microphone** | Your voice | Dictation, notes, messages |
| **System** | Everything your PC plays (speakers or headphones) | Videos, podcasts, webinars, the other side of a call |
| **Both** | Microphone and system audio as two separate tracks | Calls and meetings: you and the other side, as a dialog |

System audio uses Windows' built-in loopback capture, so you don't need a virtual audio cable or any extra software.

With **Both**, the transcript is built as a dialog. Each line comes from either your microphone or the system audio. To label the lines with `Mic:` / `Speaker:`, turn on **Settings → Audio → Label speakers in transcript**. The setting applies to new transcriptions; existing recordings are not changed.

### Checking your devices

**Settings → Audio** has a card for each device with a live level meter and a status (*Signal detected*, *No signal*, *Device disconnected*). Say something or play a sound to check that the right device is picked. If a device has disappeared, press **Rescan**.

While you are recording, the Dashboard shows a level bar for each channel. If a channel stays silent for a few seconds, VoiceScribe warns you, for example when the microphone is muted or nothing is playing.

### Hotkey

The default hotkey is `Win + Ctrl`. It starts and stops recording from any app, and VoiceScribe doesn't need to be in focus. To change it, click the shortcut on the Dashboard, or open **Settings → Hotkeys**, click the field and press the new combination.

### Where the text goes

In **Settings → Text Behavior** you choose how the result is inserted:

- **Insert at cursor** (default): types the text where the cursor is.
- **Append to end**: always adds the text at the end of the document.
- **Replace selection**: replaces the selected text, or inserts at the cursor if nothing is selected.

You can also turn on **Auto-copy to clipboard**, and set the **pause duration** after which a new paragraph starts.

---

## Live dialog

Turn on **Live dialog** on the Dashboard to follow the conversation in a separate window while you record. With the **Both** source, lines are split into *Me* (microphone) and *Speaker* (system audio). The window can stay on top of other windows, and you can copy everything with one click.

---

## History

Every recording is saved in **History**, along with the audio unless you turn audio saving off.

- **Search** across all recordings. Filter by **Today**, **This Week**, **Favorites** and more.
- **Two-panel view**: the list on the left, the selected recording on the right. You can switch to a simple list view.
- **Listen**: click any line in the transcript to play from that moment. Recordings made with **Both** let you listen to *Both*, *Me · microphone* or *Other side · system audio*.
- **Edit** the transcript text, or **Copy** it.
- **Re-transcribe**: run the saved audio again with the model that is active now. For **Both** recordings you can redo both tracks or only one of them.
- **Diarize**: split a recording into speakers (*Speaker 1*, *Speaker 2*, …). *Auto* works best for 2–4 people with distinct voices; you can also set the number of speakers yourself.
- **Save audio as…** exports the recording. For **Both** recordings you can export the full stereo file (left channel: microphone, right channel: system audio) or one track.
- **Favorites**: star a recording to find it quickly later.
- **Titles** *(Pro)*: give a recording a name, for example *"Team sync with Anna"*. Titles are searchable too.

To keep only the text, turn off **Settings → General → Save audio recording**. Saved audio takes about 1 MB per minute, and without it you can't play back or re-transcribe a recording.

---

## Transcribing files and Zoom recordings

### Audio and video files

Open **History** and click the import button in the toolbar. The button is labelled *"Import audio file (WAV)"*, but it accepts many formats:

| Type | Formats |
|---|---|
| Audio | WAV, MP3, M4A, OGG, FLAC, AAC, WMA, OPUS |
| Video | MP4, MKV, WEBM |

![History: Import button](screenshots/history_import.png)

The file is transcribed offline with the active model and appears in History like any other recording, with playback, search, re-transcribe and AI processing.

> **Tip:** Try a fast model first. If the result isn't good enough, switch to a larger model in **Settings → Models** and press **Re-transcribe** on the recording. The audio is kept, so you don't need to import the file again.

### Zoom: a transcript per participant

Zoom can save a separate audio file for each participant. VoiceScribe turns those files into a dialog with the participants' names.

1. In Zoom: **Settings → Recording**, turn on *"Record a separate audio file for each participant who speaks"*.
2. Record the meeting locally (**Record → Record on this computer**).
3. In VoiceScribe, either:
   - turn on **Settings → General → Calls → After a Zoom call — transcript by participant** and set the Zoom recordings folder. After the call, VoiceScribe waits for Zoom to finish converting and adds the dialog to History automatically; or
   - use **History → Import a Zoom recording (transcript by participant)…** and pick the meeting folder.

---

## Models

VoiceScribe needs a speech recognition model. You download a model once and keep it on your PC; after that it works offline.

Open **Settings → Models**:

- **Active Model** at the top shows the model in use. Switch between installed models here, no restart needed.
- **Available models** lists models by language. Click **Download** next to a model; when it's installed, click **Set as Current**.

You can keep several models installed and switch between them at any time.

### Which model should I choose?

| Model type | Languages | Speed | Accuracy | RAM |
|---|---|---|---|---|
| **Zipformer** | One language | ⚡ Very fast | Excellent for that language | Low |
| **Whisper** | 99 languages | Slower | Good across languages | Higher |

**Recommendation:** if you mostly speak one language, choose a **Zipformer** model for it. It's faster and more accurate than Whisper for that language. Use **Whisper** if you switch languages often or transcribe mixed-language audio.

| Model size | Quality | Use case |
|---|---|---|
| ~60–100 MB | Decent | Quick tests, low RAM |
| **200–300 MB** | **Best** | **Everyday use** |

### Whisper: set the speech language

Whisper models show a **Speech Language** option. If you know the language you speak, select it instead of *Auto*. Whisper is then faster, more accurate and less likely to produce random text during silence.

> This is the language you **speak**, not the language you want the text in. To translate, use AI text processing (see below).

---

## AI text processing

AI features are **optional** and are the only part of VoiceScribe that needs internet: the text, not the audio, is sent to the VoiceScribe server. They are off until you turn on **Settings → AI Engine → Enable cloud AI processing**.

**After each dictation** (**Settings → AI Text Processing**), AI can automatically:

- remove filler words (*"um"*, *"uh"*);
- fix sentence boundaries, capitalization and punctuation;
- group sentences into paragraphs and format lists;
- translate the result into another language (**Output language**).

**For any saved recording**, open it in History and switch to the **AI Processing** tab:

| Action | Result |
|---|---|
| **Summary** | A short summary with key topics and action items |
| **Clean text** | The transcript without filler words, with punctuation and paragraphs fixed |
| **Translate** | The transcript in the language you pick |

The original transcript is never changed. You can run an action again with **Regenerate**.

The free plan includes **10 AI requests a day**. **Pro** removes the limit (**Settings → License**).

---

## Settings overview

| Section | What's there |
|---|---|
| **General** | Start with Windows, tray behaviour, notifications, saving to history and saving audio, Zoom calls, crash reports |
| **Appearance** | Theme (dark or light), interface language, UI scale, text size |
| **Hotkeys** | The recording hotkey |
| **Audio** | Source, devices, level meters, speaker labels |
| **Models** | Download and switch speech models, speech language |
| **Text Behavior** | Insertion mode, clipboard, pauses and paragraphs |
| **AI Engine** | Turn cloud AI processing on or off |
| **AI Text Processing** | Automatic cleanup and translation after dictation |
| **License** | Activate or manage Pro |
| **Updates** / **About** | Version, updates, feedback |

---

## Privacy

- Speech recognition runs **100% on your PC**. Your audio never leaves your computer.
- Recordings and history are stored locally.
- The only data sent over the internet is the **text** of a recording, and only when you use an AI feature. With AI turned off, VoiceScribe works fully offline.
- If VoiceScribe crashes, it offers to send a crash report. The report doesn't contain your history or recordings, and you choose whether to send it.

---

## System requirements

- Windows 10 or 11, 64-bit
- 4 GB RAM (8 GB recommended for large Whisper models)
- About 300–600 MB of disk space for the app and one model

---

## FAQ

**Is VoiceScribe really free?**
Yes. Recording, transcription, file import, history and all models are free with no time limits. Pro is an optional subscription that only adds unlimited AI processing and recording titles.

**Does it work without internet?**
Yes. Internet is needed only to download models and to use the optional AI features.

**The transcript has mistakes. What can I do?**
Use a larger model or a Zipformer model for your language. For Whisper, set the **Speech Language** instead of *Auto*. Then press **Re-transcribe** on the recording.

**Nothing is recorded from system audio.**
Make sure something is actually playing, and check **Settings → Audio**: the System audio card should show *Signal detected* while sound plays.

**How do I transcribe a call with both sides?**
Choose **Both** as the source. Your microphone and the call audio are recorded as separate tracks and transcribed as a dialog.

---

## Feedback and support

Questions, bugs or ideas: write to **noreply.voicescribe@gmail.com**, or use **Send Feedback** in **Settings → About**.

---

## License

VoiceScribe is free to download and use. An optional paid **Pro** subscription unlocks additional AI features. Manage it in **Settings → License**.
