# Xenoglot

Invent spoken alien languages that sound unique and real, entirely in your browser. A wireframe creature speaks them.

**Live:** https://xenoglot.jas.black

![Xenoglot](og.jpg)

- **Speak**: type English and press **speak**. The creature says it in its language, shown in Latin letters, in its own script and as pronunciation (IPA). It tells you how long the speech will be, can **fit to a length** you choose (half to double speed), and saves the audio as a small **.mp3** for sharing or a full-quality **.wav**. **New language** gives the same creature a different language; **new creature** gives the language a different head and voice.
- **Voice**: who is speaking and how. Pick the **built-in** synthesizer (instant, the most alien) or one of eleven recorded voices trained on different languages, then a character (ten presets from a plain voice to a giant, a whispering spirit or a hive choir). Every language also has its own **accent**: where the stress falls, long and short vowels, a falling, rising, sing-song, tonal, level or stepping melody, how tightly words run together, and its pace. Choose the language's sounds from 37 (vowels, stops, hisses, clicks, rolled r…), or replace any sound with your own voice.
- **Words**: every English word gets a permanent new word built from your sounds. Grammar stays English: same word order, and plural, past tense, *-ing*, possessive, *n't* and *-ly* become fixed endings. Edit any word in the dictionary.
- **Audio**: drop in a recording of English speech. Xenoglot listens to it and writes down what is said, phrase by phrase with timings (speech-to-text runs in your browser), then speaks it again in your language, each phrase landing where the original was. You can edit the words first, and the new track uses whichever voice you chose.
- **Script**: generate an alphabet (23 styles, 4 pens, weirdness and slant), redraw any letter by hand, and download it as an installable font (.otf, with capitals and basic punctuation) or an alphabet chart (.svg).

### The speaking head

Every language grows its own alien, a glowing see-through creature on black: starfield skin over a head, neck and body of its own shape, clay-white teeth, spine and ribs showing inside, and black star-filled eyes. Each has its own skull, eyes (one, a row, a spider cluster, a ring right round the head, or on stalks), nose, mouth, colours and extras such as antennae, horns, fins, mandibles or tentacles. You can see inside it: a brain (six kinds), nerves from every eye, teeth, tongue, bones, windpipes of different sizes, air sacs and a diaphragm that breathes. Each head has its own temperament and habits, so it blinks, glances, tilts, yawns or twitches in its own way, and it watches your pointer. Most are drawn with a loose, broken, glowing line, as if sketched by hand. It speaks whatever is playing. The jaw, lips and the glowing vocal tract inside it follow the sounds actually being made, with subtitles (English on top, the language's own script under it, the word being spoken lit up, kept clear of the edges for social video), plus the JAS.BLACK eye in the corner, alive and moving with the voice. Drag to turn it, press **new creature** for a different head and voice, and **video** to record it speaking with sound.

### Speaking English

Under the English box, **it speaks** switches the creature between its own language and English. English uses the [CMU Pronouncing Dictionary](http://www.speech.cs.cmu.edu/cgi-bin/cmudict) (124,000 words, BSD licence, vendored in `vendor/cmudict/`, a 0.8 MB download the first time). It sounds best with a recorded voice and a plain character; very deep or growling characters, and the built-in **origin** voice, are much harder to understand.

### Subtitles for your own video

Made a video somewhere else from Xenoglot's speech (with Seedance, for example)? In the speak section, **add your video** and the monitor shows it with the subtitles over it; **save video** records the two together, with a slider for when the speech starts and an option to keep the clip's own sound. You can also **save subtitles on black** (lay it over your video in an editor with the Screen blend mode) or **save subtitles (.srt)** in English, the alien words, or both. Install the language's font and set it as the subtitle font, and the alien line shows in its own script.

### How many sounds does a language need?

English uses about 44 distinct sounds (phonemes). The smallest known set is about 11 (Rotokas), the largest well over 100 (Taa), and most languages use 20 to 40. Fewer sounds just means longer words. The app shows how many words your sounds can make.

## Saving and sharing

- Languages save automatically in your browser. **My languages** keeps them all; switch, duplicate or delete.
- **Share link** copies a link that holds the whole language (sounds, voice, words, alphabet). Anyone who opens it gets a copy. Nothing goes to a server. Recorded voices aren't included, because they're too big for a link.
- **Save ↓** downloads a `.json` file with everything, including your recordings. **Open**, or drop the file anywhere on the page, to load it.
- **Examples** load ready-made languages from `examples/`.

## Run it locally

No build step. Serve the folder with any static server:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000. Opening `index.html` straight from disk also works, except that the example languages need a server.

## Test

```bash
npm install
npx playwright install chromium
npm test
```

`npm test` runs offline. `npm run test:models` also checks speech-to-text, the natural voices and audio conversion with the real models, and downloads about 200 MB from Hugging Face the first time.

## The natural voice

There are two kinds of neural voice, both running in the browser with [onnxruntime-web](https://onnxruntime.ai), in a background worker so the page stays responsive:

- **Quick voices** ([Piper](https://github.com/rhasspy/piper), about 63 MB each, a few seconds of work for a paragraph): **clarity** and **gravity** (American woman and man, `en_US-kristin`, `en_US-norman`), **patience** (Finnish man, `fi_FI-harri`), **grace** (Hungarian woman, `hu_HU-anna`) and **haste** (Vietnamese woman, `vi_VN-vais1000`).
- **Lifelike voices**, marked + ([Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M), Apache 2.0): **wonder** and **resolve** (American woman and man), **reverie** (Japanese woman), **valour** (Mandarin man), **devotion** (Hindi woman) and **longing** (Italian man). One 92 MB model shared by all six, and slower: roughly 1.5–2× the length of the speech to make it, depending on your computer.

They read your language's sounds directly, so they pronounce invented words as written. A voice trained on Finnish or Vietnamese says the same sounds with a different mouth than one trained on English, which is what makes two languages sound unlike each other. Each downloads once from Hugging Face when you pick it, and then works offline from the browser cache. Pitch, speed, roughness, warble, many voices, metallic and space apply to them, and so does the language's accent. Every character works with every voice; only your own recordings need **origin**, the built-in synthesizer.

## Speech-to-text

The audio step uses [Whisper](https://github.com/openai/whisper) tiny.en (Apache 2.0 weights from [onnx-community/whisper-tiny.en](https://huggingface.co/onnx-community/whisper-tiny.en)) in a background worker, on the same onnxruntime-web as the voices. It is a 40 MB download the first time you use it, then it works offline. It is English-only, which is all Xenoglot needs: the words become your language anyway, so timing matters more than perfect spelling.

## Privacy

Everything runs in the browser: synthesis (Web Audio API and onnxruntime-web), word generation, audio analysis and font building (opentype.js). No uploads, no accounts, no tracking. The only outside requests are model downloads from Hugging Face (a natural voice, or speech-to-text), and only if you use them. Your audio is never uploaded. The microphone is used only while you record, and only after you allow it.

## Credits

- [opentype.js](https://github.com/opentypejs/opentype.js) (MIT), vendored in `vendor/`
- [onnxruntime-web](https://github.com/microsoft/onnxruntime) 1.20.1 (MIT), vendored in `vendor/ort/`
- [Whisper](https://github.com/openai/whisper) tiny.en (Apache 2.0), via [onnx-community/whisper-tiny.en](https://huggingface.co/onnx-community/whisper-tiny.en)
- [lamejs](https://github.com/zhuker/lamejs) 1.2.1 (LGPL-3.0), the .mp3 encoder, vendored unmodified as a separate file in `vendor/lame/` and loaded only when saving an .mp3
- [Piper](https://github.com/rhasspy/piper) voices from [rhasspy/piper-voices](https://huggingface.co/rhasspy/piper-voices): kristin and norman (public-domain LibriVox recordings), harri and anna (CC0), and vais1000, trained on the [VAIS-1000 Vietnamese speech corpus](https://ieee-dataport.org/documents/vais-1000-vietnamese-speech-synthesis-corpus) (CC BY 4.0)
- [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) (Apache 2.0), via [onnx-community/Kokoro-82M-v1.0-ONNX](https://huggingface.co/onnx-community/Kokoro-82M-v1.0-ONNX): voices af_heart, am_michael, jf_alpha, zm_yunjian, hf_alpha and im_nicola
- Fonts: IBM Plex Mono, Archivo and Charis SIL (SIL Open Font License), loaded from Google Fonts

## Licence

[MIT with the Commons Clause](LICENSE) © Jas Black: free to use, including on commercial work, but not to be sold or built into a paid product.
