# Speech Dataset Mining

Python tools for building speech datasets from YouTube audio and captions. The core workflow downloads WAV audio and WebVTT captions, uses caption timestamps to segment the audio, and writes text and JSONL metadata for each clip. The repository also includes Hindi romanisation, dataset packaging, and tokenisation utilities.

## Quick start

Clone the repository, then run these commands from its root. You’ll need Python 3 and FFmpeg available on your `PATH`.

```sh
python -m venv .venv
. .venv/bin/activate
python -m pip install yt-dlp pydub
```

Use only audio and captions you have permission to download and use.

### 1. Download audio and captions

Set `CHANNEL_URL` to the YouTube channel you want to process.

```sh
CHANNEL_URL='https://www.youtube.com/@your-channel/videos'
python Download/download.py "$CHANNEL_URL" downloads/audio downloads/subtitles
```

The downloader requests Hindi captions (`hi`), including automatic captions when available. Change `subtitleslangs` in [Download/downloadutils.py](Download/downloadutils.py) to request another language. Videos without a matching VTT file cannot contribute clips to the next step.

### 2. Match filenames and generate clips

The chunker pairs files by their full stem. For example, copy `VIDEO_ID.hi.vtt` to `downloads/aligned-subtitles/VIDEO_ID.vtt` to match `downloads/audio/VIDEO_ID.wav`. Prepare one VTT per video in the input directory before running the chunker. If you already have matching WAV and VTT files, you can start here.

```sh
python Chunking/jsonl.gen_final.py downloads/aligned-subtitles downloads/audio downloads/chunks \
  --channel my-channel --language hi --subtitles auto --category general
```

Set `--subtitles` to describe the source of the captions, such as `auto` or `uploaded`. The four options label the output and the channel also contributes to clip IDs.

### 3. Read the output

`downloads/chunks/chunks_metadata.jsonl` contains one record per clip. Each record includes:

- `chunk_id`, `text`, and `audio`, the clip filename, transcript, and WAV path relative to the output directory.
- `begin_time` and `end_time`, the boundaries in milliseconds on the source audio.
- `audio_id`, `source`, `language`, `subtitles`, and `category`, which identify and label the source. The current exporter leaves `url` blank.

Each video gets an `audio_chunks/` directory containing WAV clips and a `subtitle_chunks/` directory containing text files with timestamps and a copy of the input VTT. The chunker uses caption punctuation and timing to decide where to split, skips clips shorter than two seconds, and logs unmatched input files. Rerunning in the same output directory rewrites the manifest and log.

## Optional workflows

| Location | What it does |
| --- | --- |
| [MetaData/](MetaData/) | Collects YouTube video metadata into CSV files. Includes existing channel inventories and a script also available as [metadata.py](metadata.py) at the root. |
| [Download/](Download/) | Includes the YouTube downloader, FFmpeg audio compression, and a Vaani manifest downloader. |
| [Chunking/](Chunking/) | Includes the JSONL exporter, an earlier WAV chunker, and VTT helpers. `sub_mod.py` modifies input VTT files in place for a specific caption format. |
| [Romanisation/](Romanisation/) | Builds OpenAI Batch requests from Hindi VTT files and applies the results to subtitles. See below for the script sequence. |
| [Conversion/](Conversion/) | Packages audio, annotations, and token files as tar archives for Hugging Face datasets. Tokenisation helpers cover HuBERT semantic tokens, EnCodec acoustic tokens, and text tokens. |
| [MovieSubtitles/](MovieSubtitles/) | Looks up English movie subtitle archives through SubDL using a Python runner and a Node.js script. |
| [scraping.ipynb](scraping.ipynb) | Exploratory notebook for media retrieval, audio segmentation, and caption processing. |

### Romanise Hindi captions

Install the `openai` Python package and set `OPENAI_API_KEY` before submitting a batch. Generate a fresh request file with `python Romanisation/requests.py <vtt-dir> <requests.jsonl>`. This script appends to its output, so use a new filename for a new batch.

Submit with `python Romanisation/batch_romanize.py <requests.jsonl>`. It records the job ID in `batch_details.json`. Once the job completes, retrieve the output JSONL from OpenAI and run `transliterate.py` with that file from the directory containing the original `*.hi.vtt` files. The script matches each response to a VTT by its batch `custom_id`.

### Package a Hugging Face dataset

[Conversion/datalib.py](Conversion/datalib.py) defines the local dataset structure and archive upload/download methods. [Conversion/hf.py](Conversion/hf.py) shows how to read a chunk manifest and resample audio to 16 kHz mono. Review its hard-coded input paths and target dataset before running it, since it attempts to upload on execution. The upload helper targets the `cmeraki` namespace and reads `HF_TOKEN_CMERAKI`.

## Additional documentation

- [Download guide](Download.md)
- [Chunking guide](Chunking.md)
- [Romanisation guide](Romanization.md)
- [Workflow walkthrough](BLOG.md)
