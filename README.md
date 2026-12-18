# Open Voice Library

A free library of **synthetic voices** for zero-shot voice cloning with [Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS) (and other TTS models that clone a voice from a short reference clip and its transcript).

- **32 voices** (30 adults, a boy and a girl), each with a written description of who it sounds like.
- **Two languages:** Russian (`ru-RU`) and American English (`en-US`) versions of every voice.
- **Emotion references:** anger, sadness, joy, fear and tenderness clips for many voices, so a character can shout or whisper and still sound like the same person.
- **Open license:** [CC BY 4.0](LICENSE). Use the voices in any project, including commercial audiobooks, games and videos, with attribution.
- **Community-maintained:** report a voice that sounds wrong, or send a better take, through a pull request (see [CONTRIBUTING.md](CONTRIBUTING.md)).

No voice here belongs to a real person. Every clip was generated from a text description by the Qwen3-TTS *VoiceDesign* model; nobody was recorded and nobody's voice was cloned.

## Quick start

Each voice is a reference clip plus its exact transcript. Pass both to the model:

```python
# Apple Silicon, mlx-audio
from mlx_audio.tts.utils import load_model
model = load_model("mlx-community/Qwen3-TTS-12Hz-1.7B-Base-bf16")
ref = "voices/charon/en/reference.flac"
ref_text = open("voices/charon/en/reference.txt").read().strip()
for chunk in model.generate(text="The door swung open without a knock.",
                            ref_audio=ref, ref_text=ref_text, lang_code="english"):
    ...  # chunk.audio, chunk.sample_rate
```

```python
# CUDA / CPU, official qwen-tts package
from qwen_tts import Qwen3TTSModel
tts = Qwen3TTSModel.from_pretrained("Qwen/Qwen3-TTS-12Hz-1.7B-Base")
wavs, sr = tts.generate_voice_clone(text="The door swung open without a knock.", language="English",
                                    ref_audio="voices/charon/en/reference.flac",
                                    ref_text=open("voices/charon/en/reference.txt").read().strip())
```

Tips:
- Use the reference in the **same language** as the text you synthesize: a Russian reference reading English text carries a Russian accent.
- For an emotional line, clone from `emotions/<emotion>.flac` with its `emotions/<emotion>.txt` instead of the neutral reference.
- For Russian with correct word stress, the community fine-tune [qwen3-tts-12hz-1.7b-ru-stress-cf](https://huggingface.co/siriusfreak/qwen3-tts-12hz-1.7b-ru-stress-cf) reads stress marks (U+0301) placed by [RUAccent](https://github.com/Den4ikAI/ruaccent); the references here work with it unchanged.

## Layout

```
voices.json                       machine-readable catalog of every voice
voices/<voice>/<lang>/
    reference.flac                neutral reference, 24 kHz mono, ~10-15 s
    reference.txt                 exact transcript of reference.flac
    voice.json                    description, gender, median pitch, emotions
    emotions/<emotion>.flac       emotional reference (when available)
    emotions/<emotion>.txt        its transcript
```

`<lang>` is `ru` or `en`. Emotions: `anger`, `sadness`, `joy`, `fear`, `tenderness`.

## Voices

| Voice | Gender | Description | Pitch | EN emotions | RU emotions |
|---|---|---|---|---|---|
| **Achernar** | female | A soft and warm voice of an adult woman, high pitch. | 273 Hz | anger, fear, joy, sadness, tenderness | anger, fear, joy, sadness, tenderness |
| **Achird** | male | A friendly and kind voice of an adult man, lower-medium pitch. | 130 Hz | anger, fear, joy, tenderness | anger, fear, joy, sadness, tenderness |
| **Algenib** | male | A gravelly and textured voice of an adult man, low pitch. | 114 Hz | anger, fear, joy, sadness, tenderness | anger, fear, joy, sadness, tenderness |
| **Algieba** | male | A smooth and flowing voice of an adult man, low pitch. | 104 Hz | anger, fear, joy, sadness, tenderness | anger, fear, joy, sadness, tenderness |
| **Alnilam** | male | A confident and firm voice of an adult man, lower-medium pitch. | 119 Hz | anger, fear, joy, sadness, tenderness | anger, fear, joy, sadness, tenderness |
| **Aoede** | female | A relaxed, natural, breezy voice of an adult woman, medium pitch. | 207 Hz | anger, fear, joy, sadness, tenderness | anger, fear, joy, sadness, tenderness |
| **Autonoe** | female | A bright and cheerful voice of an adult woman, medium pitch. | 271 Hz | anger, fear, joy, sadness, tenderness | anger, fear, joy, sadness, tenderness |
| **Callirrhoe** | female | A friendly and easy-going voice of an adult woman, medium pitch. | 200 Hz | anger, fear, joy, sadness, tenderness | anger, fear, joy, sadness, tenderness |
| **Castor** | male | A bright, cheeky and energetic voice of a ten-year-old boy, high pitch, clearly a child. | 286 Hz | anger, fear, joy, sadness, tenderness | anger, fear, joy, sadness, tenderness |
| **Charon** | male | A calm, professional, informative voice of an adult man, low pitch. | 100 Hz | anger, fear, joy, sadness, tenderness | anger, fear, joy, sadness, tenderness |
| **Despina** | female | A smooth and gentle voice of an adult woman, medium pitch. | 183 Hz | anger, fear, joy, sadness, tenderness | anger, fear, joy, sadness, tenderness |
| **Enceladus** | male | A soft and breathy voice of an adult man, low pitch. | 104 Hz | anger, fear, joy, sadness, tenderness | anger, fear, joy, sadness, tenderness |
| **Erinome** | female | A clear and articulate voice of an adult woman, medium pitch. | 220 Hz | anger, fear, joy, tenderness | anger, fear, joy, sadness, tenderness |
| **Fenrir** | male | A passionate, energetic, excitable voice of an adult man, lower-medium pitch. Deep adult male voice, clearly a man. | 140 Hz | anger, fear, joy, sadness, tenderness | anger, fear, joy, sadness, tenderness |
| **Gacrux** | female | A mature and steady voice of an adult woman, medium pitch. | 185 Hz | anger, fear, joy, sadness, tenderness | anger, fear, joy, sadness, tenderness |
| **Iapetus** | male | A clear and clean voice of an adult man, lower-medium pitch. | 117 Hz | anger, fear, joy, sadness, tenderness | anger, fear, joy, sadness, tenderness |
| **Kore** | female | A strong and firm voice of an adult woman, medium pitch. | 222 Hz | anger, fear, joy, sadness, tenderness | anger, fear, joy, sadness, tenderness |
| **Laomedeia** | female | A positive and upbeat voice of an adult woman, high pitch. | 255 Hz | anger, fear, joy, sadness, tenderness | anger, fear, joy, sadness, tenderness |
| **Leda** | female | A youthful and energetic voice of an adult woman, high pitch. | 324 Hz | anger, fear, joy, sadness, tenderness | anger, fear, joy, sadness, tenderness |
| **Lyra** | female | A clear, lively and curious voice of a nine-year-old girl, high pitch, clearly a child. | 270 Hz | anger, fear, joy, sadness, tenderness | anger, fear, joy, sadness, tenderness |
| **Orus** | male | A calm and firm voice of an adult man, lower-medium pitch. | 105 Hz | anger, fear, joy, sadness, tenderness | anger, fear, joy, sadness, tenderness |
| **Puck** | male | An upbeat and lively voice of an adult man, medium pitch. | 154 Hz | anger, fear, joy, sadness, tenderness | anger, fear, joy, sadness, tenderness |
| **Pulcherrima** | male | A forward and enterprising voice of an adult man, medium pitch. | 130 Hz | anger, fear, joy | anger, fear, joy, sadness, tenderness |
| **Rasalgethi** | male | A professional narrator, informative voice of an adult man, medium pitch. | 135 Hz | anger, joy | anger, fear, joy, sadness, tenderness |
| **Sadachbia** | male | A lively and vivid voice of an adult man, low pitch. | 105 Hz | anger, fear, joy, sadness, tenderness | anger, fear, joy, sadness, tenderness |
| **Sadaltager** | male | A knowledgeable and learned voice of an adult man, medium pitch. | 106 Hz | anger, fear, joy, sadness, tenderness | anger, fear, joy, sadness, tenderness |
| **Schedar** | male | An even and steady voice of an adult man, lower-medium pitch. | 125 Hz | anger, joy, tenderness | anger, fear, joy, sadness, tenderness |
| **Sulafat** | female | A warm and approachable voice of an adult woman, medium pitch. | 183 Hz | anger, fear, joy, sadness, tenderness | anger, fear, joy, sadness, tenderness |
| **Umbriel** | male | A relaxed and easy-going voice of an adult man, lower-medium pitch. | 117 Hz | anger, fear, joy, sadness, tenderness | anger, fear, joy, sadness, tenderness |
| **Vindemiatrix** | female | A gentle and delicate voice of an adult woman, medium pitch. | 188 Hz | anger, fear, joy, sadness, tenderness | anger, fear, joy, sadness, tenderness |
| **Zephyr** | female | A bright and clear voice of an adult woman, high pitch. | 304 Hz | anger, fear, joy, sadness, tenderness | anger, fear, joy, sadness, tenderness |
| **Zubenelgenubi** | male | A casual and relaxed voice of an adult man, lower-medium pitch. | 103 Hz | anger, fear, joy, sadness, tenderness | anger, fear, joy, sadness, tenderness |

Pitch is the median fundamental frequency of the neutral English reference (Russian if there is no English one). Emotion columns show which emotional references exist for the English (EN) and Russian (RU) versions.

## How the voices were made

1. **Description.** Each voice starts from a short English description: age, gender, timbre, manner, for example *"A calm, professional, informative voice of an adult man, low pitch."* The language and accent are added per version ("native Russian speaker" or "native American English speaker, General American accent").
2. **Candidates.** Qwen3-TTS 1.7B VoiceDesign generated several candidates per description. Candidates whose pitch did not match the described gender were discarded automatically (median F0 below or above 165 Hz).
3. **Checks.** Every candidate was transcribed with Whisper large-v3-turbo; the recommended take has the lowest character error rate and a pitch typical for its gender. The Russian versions were then chosen by ear.
4. **Emotions.** For each emotion the description was extended with a manner ("in a fury, loud and sharp", "with grief, quiet and broken, close to tears", ...). Out of five takes, the one whose timbre is closest to the neutral reference (ECAPA speaker embedding, cosine similarity) was kept. If no take reaches the threshold, more takes are made with a medium and then a mild manner (for example sadness "sadly, with a heavy heart", then "sadly, in a low, quiet, tired voice"), up to 25 takes per manner, and the best is kept. Takes below the threshold were dropped, which is why some voices have no reference for some emotions. Thresholds: anger 0.25, joy 0.30, others 0.45. Loud emotions score lower even when listeners hear the same person.

Similarity scores for each emotion are stored in `voice.json`.

## Known gaps

- Some voices lack some emotions (see the table). Better takes are welcome.
- The English versions were selected automatically and have not all been reviewed by ear. Reports of accents, artifacts or a wrong age/gender are the most useful contribution.

## Contributing

Pull requests only: the `main` branch is protected and accepts no direct pushes. See [CONTRIBUTING.md](CONTRIBUTING.md) for how to report a problem or submit a new take.

## License

The audio, transcripts and descriptions are licensed under [Creative Commons Attribution 4.0 International](LICENSE) (CC BY 4.0).
Attribution example: *"Voices: Open Voice Library (CC BY 4.0), https://github.com/Stajor/open-voice-library"*.

The voices were synthesized with Qwen3-TTS (Apache-2.0). You are responsible for how you use synthetic voices: do not present them as a real person, and follow the rules of the platform where you publish.

---

## Кратко по-русски

Бесплатная библиотека синтетических голосов для клонирования в Qwen3-TTS: 32 голоса (30 взрослых, мальчик и девочка), русские и английские версии, эталоны эмоций, лицензия CC BY 4.0. Голоса созданы моделью по текстовому описанию, живых людей никто не записывал и не клонировал. Исправления — только через pull request, см. [CONTRIBUTING.md](CONTRIBUTING.md).
