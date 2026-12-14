# Accessibility For All

**Use your whole Windows PC by moving the pointer: clicking, typing and dictation without a click.**

Rest the pointer and Accessibility For All clicks for you. It can also scroll, drag, type with an on-screen keyboard, type what you say, hold down keys for games, and replay what you did. Someone who can move a mouse, trackball or touchpad, but can't click or use a keyboard, can use the whole computer with it.

It's free, and everything happens on your PC: the app sends nothing over the internet.

<!-- STORE LINK: when the Microsoft Store listing is public, put this section here (and keep it first):

## Get it from the Microsoft Store (recommended)

The Microsoft Store version installs with one click, updates itself, and Windows shows no warnings for it.

[Get Accessibility For All from the Microsoft Store](STORE LINK)

If you can't use the Microsoft Store, the downloads below are the same app.
-->

## Download

Two downloads of the same app. Pick one:

| Download | Size | Choose it if |
|---|---|---|
| **With dictation** | about 450 MB (about 660 MB unpacked) | You want to type by speaking. Speech is turned into text on your PC, so this download includes the speech files. It needs about 1 GB of memory while you dictate. |
| **Without dictation** | about 3.5 MB | You don't need to type by speaking, or you're short on disk space. Everything else is the same. |

**[Download from the latest release](https://github.com/sukritdhir/accessibility-for-all/releases/latest)**: under *Assets*, choose `AccessibilityForAll-1.0.0-with-dictation.zip` or `AccessibilityForAll-1.0.0-without-dictation.zip`.

### Installing

1. Download one of the two zip files.
2. Right-click the zip file, choose **Extract All**, then **Extract**. You get a folder called **Accessibility For All**. The app runs from that folder, so keep it somewhere it can stay, such as your Documents folder.
3. Open **AccessibilityForAll.exe** in that folder.
4. The first time, Windows may say **"Windows protected your PC"**, because the app is new to Windows. Choose **More info**, then **Run anyway**. Windows asks only once.

The app starts **Paused**. Rest the pointer on the Paused button until it says On, then rest anywhere to click.

Two guides come with the app, in its folder and in Settings, About: the **GitHub Quick Guide**, the basics on one page, and the **GitHub Full Guide**, every button and setting step by step, with pictures. Both open in your web browser.

If Windows says **Smart App Control** blocked the app, that PC only runs programs Windows already trusts, and Windows can't make an exception for one program.

## What it does

- **Clicking by resting the pointer**: left, right, double, middle, drag and scroll, each for one click or locked on, plus rapid auto-clicking. A ring counts down before every click.
- **On-screen keyboard**: word suggestions that learn your words, custom keys, and a layer of function keys, shortcuts, volume and window controls. It learns nothing typed into password boxes.
- **Dictation** (in the download with dictation): speak, and your words are typed, by a speech model running on your PC. Spoken commands such as "new line" and "delete that".
- **Game pad**: keys that stay held down, a direction block, and help for games where the mouse turns the camera.
- **Macros**: record what you do and play it back.
- **A toolbar you can arrange**: move it, make it vertical or bigger, hide it while unused, and keep only the buttons you use.
- **Opens when you sign in to Windows**, if you want.

## What it can't do

- It doesn't work on the Windows sign-in screen, the lock screen, or "Do you want to allow this app to make changes to your device?" prompts.
- It can't click or type in programs running as administrator, or in the Windows Security passcode window (the one Chrome shows before filling in saved passwords).
- Games with anti-cheat protection may ignore it, and online games may forbid auto-clickers and macros.
- Dictation is English only.

## Requirements

- Windows 11, 64-bit.
- A mouse, trackball, touchpad or other pointing device.
- For dictation: a microphone, about 700 MB of disk space, and about 1 GB of free memory while dictating. No graphics card is needed.

## Updating

The download doesn't update itself. To update, download the new version, exit the app (Exit on the toolbar, twice), and replace the **Accessibility For All** folder with the new one. Your settings, learned words, custom keys and macros stay, because they're kept elsewhere.

## Uninstalling

1. If "Open when I sign in" is on, switch it off (Settings, Start-up tab).
2. To remove your settings and learned words too, open Settings, About, **Show**: File Explorer opens the folder where they're kept.
3. Exit the app (Exit, twice) and delete the **Accessibility For All** folder you unpacked. If you did step 2, also go up one level in that File Explorer window and delete the **Accessibility For All** folder there.

## Privacy

Accessibility For All works on your PC alone and sends nothing over the internet. Your settings, learned words, custom keys and macros stay on your PC, and the learned words, custom keys and macros are kept encrypted. Recordings of your voice are never saved. The full statement is in [PRIVACY.md](PRIVACY.md).

## Terms of use

The app is free to use: see the [terms of use](LICENSE.txt).

## Credits

Accessibility For All is built on the work of these open-source projects and openly licensed data. Thank you to everyone who made them.

- **Speech recognition model:** [Parakeet TDT 0.6B v2](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v2) by NVIDIA, under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), in the ONNX version quantized to 8-bit integers by the k2-fsa project.
- **Speech engine:** [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) by the k2-fsa project (Next-gen Kaldi), Apache 2.0, which includes kaldi-native-fbank, kaldi-decoder, kaldifst and OpenFst, simple-sentencepiece, JSON for Modern C++ by Niels Lohmann, and utf8proc.
- **Voice activity detection:** [Silero VAD](https://github.com/snakers4/silero-vad) by the Silero Team, MIT.
- **[ONNX Runtime](https://github.com/microsoft/onnxruntime)** by Microsoft, MIT.
- **Word suggestions:** [wordfreq](https://github.com/rspeer/wordfreq) by Robyn Speer, data under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). It includes the SUBTLEX word lists by Marc Brysbaert and colleagues, data from OpenSubtitles, Google Books Ngram data and other sources.
- **The [Go](https://go.dev) programming language** and its libraries, by the Go Authors, BSD 3-Clause, and the Go fonts by Bigelow & Holmes.
- **The guides' pictures** are lettered in [Selawik](https://github.com/microsoft/Selawik) by Microsoft, SIL Open Font License 1.1.

The speech model, speech engine, voice activity detection and ONNX Runtime are only in the download with dictation. Each download has the full credits in *Credits and licenses.txt* and every license text in its *Licenses* folder.

## About this repository

Accessibility For All is **free, but not open source**. This repository holds only these pages and the downloads; the app's source code is private. The *Source code* files that GitHub adds to every release contain only these pages, not the app.

## Questions and problems

Please use the **Issues** tab at the top of this page to report a problem or ask a question. Issues are public, so please leave out personal information. Replies may take a while.
