# Accessibility For All

**Complete use of your computer without ever having to click!**

This is designed specifically for those who are disabled, suffer from chronic pain, or have conditions such as repetitive stress injury or carpal tunnel syndrome that make it difficult to click or use the keyboard.

I initially made this for myself. As someone who can no longer type on a regular keyboard and has extreme difficulty clicking a mouse, I've been cycling through the best programs for over a decade, grateful every time a new tool pops up. I believe this tool surpasses them all (at least for my needs).

The best part is that this app was designed from the ground up to be completely click-free.

The keyboard, toolbar, and game mode all have a move button which you hover over to move, instead of having to switch to the click and drag mode, saving hundreds of annoying, repetitive motions throughout the day. Every button and setting on the toolbar is designed to operate without clicking, so it's really intuitive and easy to constantly switch settings according to need. The mouse automatically doesn't register over the keyboard, so there are no annoying double clicks. And there are many more quality-of-life efficiencies that make using the mouse fun again!

**It's free, and you have complete privacy.** Everything happens locally on your PC, so the app sends nothing over the internet.

## What it does

- **Clicking by resting the pointer**: left, right, double, middle, drag and scroll, each for one click or locked on. A ring counts down before every click, and you choose how long to rest, from 0.2 to 2 seconds.
- **Auto-clicker**: choose Auto on the toolbar, then rest the pointer for rapid clicking, up to 50 clicks a second, with optional random position and timing. Move away to stop.
- **On-screen keyboard**: word suggestions that learn your words, custom keys, and a layer of function keys, shortcuts, volume and window controls. Keys press when you rest on them, with their own hover time.
- **Dictation** (in the version with dictation): speak, and your words are typed into any text box, with punctuation and capital letters added for you. Your words can appear each time you pause (like Google and Siri), or all at once when you finish (like Wispr Flow). Spoken commands such as "new line", "delete that" and "copy that" do what they say.
  - **Accuracy:** it runs on NVIDIA's Parakeet speech model, which was ranked **#1 on Hugging Face's Open ASR Leaderboard** when it came out in May 2025. On the leaderboard's English tests it gets about 94 of every 100 words right, and more than 98 of every 100 on clear recordings of read speech. That's fewer mistakes than OpenAI's well-known Whisper large-v3, and fewer than paid cloud speech services from Google and AssemblyAI on the same tests.[^asr]
  - **Privacy:** it all happens on your PC. Unlike cloud dictation apps such as Wispr Flow, your voice never leaves your computer.
- **Macros**: record your clicks, typing and scrolling, and play them back at the speed you choose, as many times as you like or until you stop them.
- **Game pad**: keys that stay held down, a WASD or arrow-key direction block, and help for games where the mouse turns the camera, so games made for the keyboard can be played with only a mouse.
- **A toolbar you can arrange**: move it, make it vertical or bigger, hide it while unused, and keep only the buttons you use.

## My setup: first steps after downloading

The first steps I would take after downloading are to emulate my personal setup:

1. Hover over **Settings** and change **Hover time before a click** to whatever is optimal for you. I use 0.3 seconds. It even allows me to play bullet chess!
2. Change **Countdown ring size** (on the same tab) to whatever percentage envelops the pointer.
3. On the **Toolbar** tab, turn on **Vertical toolbar** (less annoying for my workflow). You can also turn on **Hide the toolbar while I am not using it**, so that the toolbar collapses after a few seconds (or however long you choose) if you want to watch a movie or something.
4. Also on the **Toolbar** tab, remove the buttons you won't need, so the toolbar doesn't get clogged.

I hope this helps!

<!-- STORE LINK: when the Microsoft Store listing is public, put this section here (keep it before Download):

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
| **Without dictation** | about 3.7 MB | You don't need to type by speaking, or you're short on disk space. Everything else is the same. |

**[Download from the latest release](https://github.com/sukritdhir/accessibility-for-all/releases/latest)**: under *Assets*, choose `AccessibilityForAll-1.0.0-with-dictation.zip` or `AccessibilityForAll-1.0.0-without-dictation.zip`.

### Installing

1. Download one of the two zip files.
2. Right-click the zip file, choose **Extract All**, then **Extract**. You get a folder called **Accessibility For All**. The app runs from that folder, so keep it somewhere it can stay, such as your Documents folder.
3. Open **AccessibilityForAll.exe** in that folder.
4. The first time, Windows may say **"Windows protected your PC"**, because the app is new to Windows. Choose **More info**, then **Run anyway**. Windows asks only once.
5. The first time, the app shows its **terms of use**. Rest the pointer on **Next** to read them page by page, then on **I agree**.

The app starts **Paused**. Rest the pointer on the Paused button until it says On, then rest anywhere to click.

Two guides come with the app, in its folder and in Settings, About: the **GitHub Quick Guide**, the basics on one page, and the **GitHub Full Guide**, every button and setting step by step, with pictures. Both open in your web browser.

If Windows says **Smart App Control** blocked the app, that PC only runs programs Windows already trusts, and Windows can't make an exception for one program.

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

The app is free to use. The first time it opens, it asks you to accept its [terms of use](LICENSE.txt); you can read them again at any time in Settings, About.

## Credits

Accessibility For All is built on the work of these open-source projects and openly licensed data. Thank you to everyone who made them.

- **Speech recognition model:** [Parakeet TDT 0.6B v2](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v2) by NVIDIA, under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), in the ONNX version quantized to 8-bit integers by the k2-fsa project.
- **Speech engine:** [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) by the k2-fsa project (Next-gen Kaldi), Apache 2.0, which includes kaldi-native-fbank (with [KISS FFT](https://github.com/mborgerding/kissfft) by Mark Borgerding, BSD 3-Clause), kaldi-decoder, kaldifst and OpenFst, simple-sentencepiece (with [darts-clone](https://github.com/s-yata/darts-clone) by Susumu Yata, BSD 2-Clause, and [ThreadPool](https://github.com/progschj/ThreadPool) by Jakob Progsch and Václav Zeman, zlib), [hclust-cpp](https://github.com/csukuangfj/hclust-cpp), the C++ version of fastcluster by Daniel Müllner and Christoph Dalitz (BSD 2-Clause), JSON for Modern C++ by Niels Lohmann, and utf8proc.
- **Voice activity detection:** [Silero VAD](https://github.com/snakers4/silero-vad) by the Silero Team, MIT.
- **[ONNX Runtime](https://github.com/microsoft/onnxruntime)** by Microsoft, MIT. It and the speech engine both include [Eigen](https://gitlab.com/libeigen/eigen), under the Mozilla Public License 2.0, whose source code is available at that link.
- **Word suggestions:** [wordfreq](https://github.com/rspeer/wordfreq) by Robyn Speer, data under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). It includes the freely available [SUBTLEX](http://crr.ugent.be/programs-data/subtitle-frequencies) word lists by Marc Brysbaert and colleagues, data from OpenSubtitles, [Google Books Ngram Viewer](http://books.google.com/ngrams) data and other sources. The app keeps the 40,000 most common English words, minus a short list of offensive ones, and shares that list under the same CC BY-SA 4.0 license.
- **The [Go](https://go.dev) programming language** and its libraries, by the Go Authors, BSD 3-Clause, and the Go fonts by Bigelow & Holmes.
- **The guides' pictures** are lettered in [Selawik](https://github.com/microsoft/Selawik) by Microsoft, SIL Open Font License 1.1.

The speech model, speech engine, voice activity detection and ONNX Runtime are only in the download with dictation. Each download has the full credits in *Credits and licenses.txt* and every license text in its *Licenses* folder.

## About this repository

Accessibility For All is **entirely free**. This repository holds the downloads and these pages, not the app's source code. The *Source code* files that GitHub adds to every release contain only these pages, so download one of the two zip files instead.

## Questions and problems

Please use the **Issues** tab at the top of this page to report a problem or ask a question. Issues are public, so please leave out personal information. Replies may take a while.

[^asr]: Word error rates, lower is better. Parakeet TDT 0.6B v2: 6.05% averaged over the leaderboard's eight English test sets, and 1.69% on LibriSpeech test-clean ([NVIDIA's model card](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v2)). Ranked #1 at release: [NVIDIA](https://developer.nvidia.com/blog/nvidia-speech-ai-models-deliver-industry-leading-accuracy-and-performance/). Same tests: AssemblyAI Universal 3 Pro 6.21%, Google Chirp v2 6.42%, OpenAI Whisper large-v3 7.44% ([Open ASR Leaderboard paper, results as of March 2026](https://arxiv.org/abs/2510.06961v4)). These figures are for NVIDIA's full model; the app uses a compact 8-bit version of it.