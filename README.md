<div align="center">

# ClassScript: Lecture Transcription and Study Assistant

Turns lecture recordings into searchable, timestamped transcripts with a fine-tuned Wav2Vec 2.0 model, then builds summaries, quizzes and flashcards from them.

<img src="https://skillicons.dev/icons?i=py,pytorch,flask,fastapi,html,css,js" alt="Python, PyTorch, Flask, FastAPI, HTML, CSS, JavaScript" />

[Live demo](https://siddiqrossli-classscript-app.hf.space) · [Model weights](https://huggingface.co/siddiqrossli/asr-lecture-model) · [Hugging Face Space](https://huggingface.co/spaces/siddiqrossli/classscript-app) · [Architecture report](docs/SYSTEMS_ARCHITECTURE_AND_POST_MORTEM.md)

</div>

## Overview

University lectures are long, fast and often mix Malay and English, and students rarely have a written record to revise from. ClassScript is my Final Year Project at Universiti Teknologi MARA (UiTM). It transcribes a lecture recording with a fine-tuned speech recognition model and turns the transcript into study material.

The system has three parts:

1. **Speech recognition:** a fine-tuned Wav2Vec 2.0 acoustic model with CTC decoding, optionally rescored by a 3-gram KenLM language model through beam search (`pyctcdecode`).
2. **Study tools:** Google Gemini generates summaries, quizzes, glossaries and flashcards, and answers questions about the lecture.
3. **Web app:** a custom Flask interface with an audio player, sentence highlighting in time with playback, a transcript library and exports.

It runs on Hugging Face Spaces with ZeroGPU, so the live demo uses a GPU only while a transcription is running.

## Features

### Transcription

- Upload audio or video. FFmpeg converts it to 16 kHz mono WAV first.
- Two decoding modes: KenLM beam search for accuracy, or greedy CTC for speed.
- Long recordings are split into chunks so long lectures run without running out of memory. The live demo accepts clips of up to about 30 minutes.
- On the live demo, falls back to CPU if a GPU cannot be leased. Local runs use the CPU.

### Reading and revision

- Sentence-by-sentence highlighting that follows the audio, with click-to-seek.
- Timeline view with timestamps, or a continuous reading view.
- Light and dark themes.
- Personal notes saved against each transcript.
- Export to DOCX, PDF, TXT and JSON.
- Translate a transcript into another language.

### AI study tools (Google Gemini)

- Lecture summary with key points.
- Multiple-choice quiz with answers and explanations.
- Glossary of technical terms.
- Flip-card flashcards.
- Q&A chat grounded in the lecture transcript.

### Library (local mode)

- Transcripts saved to disk and listed in a library, with bulk delete.
- TF-IDF search across all saved lectures, and questions answered from them.

## Tech stack

| Area | Tools |
| :--- | :--- |
| Speech model | PyTorch, Hugging Face Transformers (Wav2Vec 2.0), pyctcdecode, KenLM |
| Audio | FFmpeg, soundfile |
| Web app | Flask, Jinja2, HTML, CSS, JavaScript |
| Cloud gateway | FastAPI, a2wsgi, Gradio client, Hugging Face `spaces` (ZeroGPU) |
| AI study tools | Google Gemini API |
| Exports | python-docx, fpdf2 |
| Hosting | Hugging Face Spaces (model on Hugging Face Hub) |

## How it is deployed

ZeroGPU only grants a GPU to requests that come through Gradio's event queue. To keep the custom Flask interface, `app.py` runs a FastAPI gateway that serves the Flask app at `/` and a hidden Gradio endpoint for transcription. When a user uploads a recording, Flask passes the visitor's token to that endpoint, so the GPU is leased only for the forward pass. Language model decoding and the Gemini calls run on the CPU.

```text
Browser
   │
   ▼
FastAPI gateway (app.py, port 7860)
   ├── /             → Flask web app (via a2wsgi)
   └── /gradio_api   → Gradio queue → ZeroGPU (Wav2Vec 2.0 forward pass)
                                        │
                                        ▼
                          CPU: KenLM beam search → Gemini study tools
```

The full write-up, including four deployment issues and how each was fixed, is in [`docs/SYSTEMS_ARCHITECTURE_AND_POST_MORTEM.md`](docs/SYSTEMS_ARCHITECTURE_AND_POST_MORTEM.md). Deployment steps are in [`docs/deploy_huggingface_spaces.md`](docs/deploy_huggingface_spaces.md).

## Evaluation

Results of the fine-tuned model on held-out lecture speech:

| Decoding | Word error rate | Character error rate |
| :--- | :---: | :---: |
| Greedy CTC | ~17.4% | ~7.2% |
| Wav2Vec 2.0 + KenLM 3-gram | **~11.8%** | **~4.9%** |

Adding the language model reduced the word error rate by about 32% in relative terms.

## Getting started

### Prerequisites

- Python 3.10 or 3.11
- FFmpeg on your `PATH`

### Install

```bash
git clone https://github.com/siddiqrossli/Wav2Vec2-Transformer-ASR-Lecture-Transcription-System.git
cd Wav2Vec2-Transformer-ASR-Lecture-Transcription-System

python -m venv venv
# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate

pip install -r requirements.txt
```

The model weights download from the Hugging Face Hub (`siddiqrossli/asr-lecture-model`) on first run.

### Enable the AI study tools (optional)

Copy `src/web/.env.example` to `src/web/.env` and add a Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey):

```env
GEMINI_API_KEY=your_key_here
```

### Run

```bash
python src/web/serve.py
```

Open `http://localhost:5000`. Locally, transcripts are saved to `src/web/data/transcripts/` and appear in the Library.

## Project structure

```text
.
├── app.py                    # FastAPI gateway and ZeroGPU runner for Hugging Face Spaces
├── requirements.txt
├── packages.txt              # System packages for the Space (FFmpeg, build tools for KenLM)
├── docs/                     # Architecture report and deployment guide
├── scripts/                  # Deploy to the Space, upload the model to the Hub
└── src/
    ├── pipeline/             # Model, preprocessing, data loading, training, evaluation, inference
    ├── web/                  # Flask app, Gemini service, exports, library, search, templates, static files
    ├── train_main_stable.py  # Training entry point
    ├── evaluate_pipeline.py  # WER and CER evaluation
    ├── normalize_text.py
    └── postprocess_corrections.py
```

## Licence

Released under the [MIT Licence](LICENSE).

## Author

**Muhamad Siddiq Rossli** · [Portfolio](https://siddiqrossli.vercel.app/) · [GitHub](https://github.com/siddiqrossli)
