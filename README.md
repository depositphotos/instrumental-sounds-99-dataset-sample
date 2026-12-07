# DepositPhotos 99 Musical Instrument Sounds Dataset (Sample)

> [!NOTE]
> This is a free sample of a larger commercially licensed dataset. Need the full dataset or a custom collection?
> [Get the full dataset](https://depositphotos.com/ai-training-data/audio-datasets/?utm_source=github&utm_medium=dataset_sample&utm_campaign=instrumental-sounds-99-dataset-sample) or contact us at datasets@vista.com.

## Overview

A curated sample of 99 short musical instrument sounds and musical sound effects from the DepositPhotos library: percussion and drums, electric and acoustic guitars, brass, woodwinds, strings, piano and organ, bells and gongs, and instruments such as the didgeridoo, banjo and harmonica. About a fifth of the clips are comedy-style sound effects. Every file is a 10-second WAV excerpt (44.1 kHz, 16-bit, mostly stereo) of an original recording from the DepositPhotos catalogue and comes with its description, keywords, tempo and audio properties.

All assets are reviewed by DepositPhotos moderation.

**Use cases:**

- Musical instrument recognition and audio classification
- Sound event detection and audio tagging
- Audio captioning and audio-to-text models
- Text-to-audio and sound effect generation
- Audio embedding and retrieval

## Dataset structure

```
.
├── README.md
├── LICENSE.md
├── metadata.csv
└── data/
    └── <deposit_item_id>.wav    # 99 instrument sounds
```

- Number of files: 99
- Total size: 174 MB

> [!NOTE]
> Each file is a 10-second excerpt of the original recording. `length_in_seconds` is the length of the file in this sample, `original_length_in_seconds` the length of the full recording in the DepositPhotos library.

## Metadata fields

`metadata.csv` has one row per audio file.

| Column | Description |
|---|---|
| `file_name` | Path to the audio file relative to `metadata.csv`, e.g. `data/123456789.wav` |
| `deposit_item_id` | DepositPhotos item ID |
| `description` | Item description |
| `title` | Item title (empty for this sample) |
| `keywords` | Keywords describing the item |
| `type` | Item type (`audio`) |
| `height` | Not applicable to audio (empty) |
| `width` | Not applicable to audio (empty) |
| `extension` | File extension (`wav`) |
| `available_for_ai_training` | Whether the item is licensed for AI training |
| `user_id` | DepositPhotos contributor ID |
| `length_in_seconds` | Length of the audio file in seconds |
| `original_length_in_seconds` | Length of the full original recording in the DepositPhotos library, in seconds |
| `channels` | Number of channels: `1` (mono) or `2` (stereo) |
| `sampling_frequency_hz` | Sample rate in Hz, e.g. `44100` |
| `precision_bits` | Bit depth, e.g. `16` |
| `bitrate_kbs` | Bitrate in kbit/s (uncompressed PCM), e.g. `1411` |
| `bpm` | Tempo in beats per minute from the DepositPhotos catalogue |

## Explore the sample

See LICENSE.md for permitted use.

With pandas and [soundfile](https://github.com/bastibe/python-soundfile):

```python
import pandas as pd
import soundfile as sf

df = pd.read_csv("metadata.csv")
print(df.head())

row = df.iloc[0]
audio, sample_rate = sf.read(row["file_name"])
print(row["description"], audio.shape, sample_rate)
```

With Hugging Face `datasets`:

```python
from datasets import load_dataset

ds = load_dataset("audiofolder", data_dir=".")
print(ds["train"][0])
```

## Also available on

- Hugging Face: https://huggingface.co/datasets/Depositphotos/Audio_99_instrumental_sounds

## License

See [LICENSE.md](LICENSE.md).

## About DepositPhotos

DepositPhotos provides commercially licensed AI training data, including image, video, audio and multimodal datasets with detailed metadata. Every dataset is built from licensed content with relevant model and property releases where applicable.

Learn more: [DepositPhotos AI training data](https://depositphotos.com/ai-training-data.html)
