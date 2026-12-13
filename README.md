# gita-vani

Audio for each of the 700 verses of the Bhagavad Gītā, for the recitation-practice page
**[stotrasamhita.github.io/gita/abhyasa/](https://stotrasamhita.github.io/gita/abhyasa/)**.

> AI-generated chant (laukika recitation, not Vedic) with Vāgdhenu, IISc, via Stotra Samhita Vani;
> śruti drone from [shanmukhapriya.com](https://shanmukhapriya.com/tambura-sruthi).

## Layout

- `audio/CC/CC.VVV.mp3`: chapter and verse, both zero-padded, e.g. `audio/02/02.047.mp3` is 2.47.
- `manifest.json`: maps `"2.47"` to `{"file", "duration", "bytes", "flag"}` for all 700 verses.
  `duration` is in seconds, measured on the final MP3. `flag` is empty, or says why the verse's
  melody deserves a listen: `UNDETECTED,FALLBACK` (no metre was detected, so the nearest-length
  reference metre was used; mostly chapter 11) or `HYPERMETRIC` (11.1 and 17.23).

## Audio

- MP3, mono, 24 kHz, 64 kbps. Each clip is the chanted verse over a śruti drone (Sa 172.85 Hz),
  with about 0.4 s of drone fading in before the voice and about 1.0 s fading out after it.
  Every clip is loudness-normalised to the same level as the Stotra Samhita Vani videos (about −14 LUFS).
- Each file holds the verse text only: the "X uvāca" lines are not included, except in 1.21 and 1.28.
  Those two are the half-verse before them, the Arjuna uvāca line, and the verse, joined with 0.8 s gaps.
- Numbering follows the 700-verse convention, so 13.1 is "idaṃ śarīraṃ kaunteya…".

Verse texts and the chant sources are in [stotrasamhita/gita](https://github.com/stotrasamhita/gita)
and [stotrasamhita/vani](https://github.com/stotrasamhita/vani).

## Acknowledgements

- **[Vāgdhenu](https://github.com/prathoshap/vagdhenu)**, the Sanskrit chant text-to-speech system that
  chants each verse in its own metre, by **Prof. Prathosh**, Indian Institute of Science, Bengaluru
  ([@prathoshap](https://github.com/prathoshap)). Vāgdhenu is built on AI4Bharat IndicF5, NVIDIA
  BigVGAN-v2 and F5-TTS. See the [project page](https://prathosh.in/vagdhenu/) and the
  [model on Hugging Face](https://huggingface.co/prathoshap/vagdhenu). Its voice is the author's own.
  With our thanks.
- **Śruti drone:** [shanmukhapriya.com, Tambura/Sruthi](https://shanmukhapriya.com/tambura-sruthi) (4 kaṭṭai / F).
- **Texts:** [Stotra Samhita](https://stotrasamhita.github.io).
- **Production:** [Stotra Samhita Vani](https://github.com/stotrasamhita/vani), also on
  [YouTube](https://www.youtube.com/@stotrasamhita-vani).

The chant is AI-generated and may have occasional slips in pronunciation or metre. Corrections are welcome.
