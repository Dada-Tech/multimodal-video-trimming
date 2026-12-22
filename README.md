# MMVSkim: Multimodal Video Skimming

**A lightweight machine learning system that shortens lecture videos by finding the least important moments and cutting them.**

This is the code for my MSc thesis, *Multimodal Video Skimming in Low Production Educational Environments*.

[Read the thesis](https://www.proquest.com/openview/b2002ea63128f3ff3655d33c84797d22/1) · [Try the demo](https://huggingface.co/spaces/David-dono/mm-vtrim) · [Project page](https://daviddada.com/msc-thesis/) · [Open in Colab](https://colab.research.google.com/github/Dada-Tech/multimodal-video-trimming/blob/main/MultiModal_Video_Summarization.ipynb)

## The problem

Editing lecture recordings takes teachers hours, and unedited ones are full of filler, tangents and long pauses. Most video summarization looks for visual highlights, but in a simple classroom recording the important information is mostly *spoken*.

MMVSkim scores what is said first, uses the visuals as a second signal, and removes the lowest-scoring parts.

## How it works

```mermaid
flowchart TD
    A[Lecture video] --> B[Transcribe speech<br/>WhisperX]
    A --> C[Detect shots<br/>PySceneDetect]
    B --> D[Summarize the transcript<br/>Longformer LED]
    B --> E[Compare each sentence<br/>to the summary<br/>Instructor-XL embeddings]
    D --> E
    E -->|Text score, weight 1.0| F[Combined score<br/>for each sentence]
    C -->|Shot score, weight 0.3| F
    F --> G[Remove the lowest-scoring parts<br/>FFmpeg]
    G --> H[Shorter video]
```

1. **Transcribe:** WhisperX turns the audio into sentences with precise timestamps.
2. **Score the text:** a Longformer model summarizes the whole transcript, then each sentence is scored by how close its meaning is to that summary.
3. **Score the visuals:** shot detection splits the video into scenes. Longer scenes score higher, and each sentence takes the score of the scenes it falls in.
4. **Combine:** the two scores are merged as a weighted average. Pauses get a reduced version of the scores around them, so they aren't all cut automatically.
5. **Trim:** the lowest-scoring sentences are removed until the target length is reached, 20% of the words by default.

If a video has fewer than 50 spoken words, only the visual score is used.

## Results

I tested MMVSkim on [TVSum50](https://github.com/yalesong/tvsum), where 50 videos were rated by people for how important each moment is.

- **Lecture-style videos:** an average AUC-ROC of about **0.6**, compared with 0.5 for random selection.
- **Other categories:** it performs worse on them, as expected for a system built around speech.

<img src="assets/auc-vs-random.png" alt="Line chart of AUC-ROC by share of video removed for one news video. MMVSkim stays near 0.6 for most settings from 0.15 up, while two random baselines stay near 0.5." width="720"/>

<sub>One example: a 3-minute news segment. MMVSkim (labelled MMVTrim) against two random baselines. AUC-ROC isn't defined when nothing is removed, so the lines start at 0.</sub>

**Limitations:** 0.6 is a modest score. TVSum50 is a general video dataset, not an educational one, so a labelled set of real lectures would be a fairer test and the clearest next step.

## Usage

```bash
python multimodal_video_summarization.py -i lecture.mp4 -o lecture_skimmed.mp4
```

To cut more of the video:

```bash
python multimodal_video_summarization.py -i lecture.mp4 -o lecture_skimmed.mp4 --deletion_metric_threshold 0.4
```

| Option | Default | What it controls |
| :-- | :-- | :-- |
| `--deletion_metric_threshold` | `0.2` | Share of the spoken words to remove, from 0.05 to 0.5 |
| `--deletion_metric_smoothing` | `0.8` | How highly pauses score compared with the speech around them |
| `--metric_1_weight` | `1.0` | Weight of the text score |
| `--metric_2_weight` | `0.3` | Weight of the shot score |
| `--metric_2_threshold` | `25` | Shot detection sensitivity. Lower finds more cuts |
| `--export_trimmed_text` | off | Also save the trimmed transcript |

## Installation

You need Python 3.11 and [FFmpeg](https://ffmpeg.org/). The models are several GB and download on the first run.

```bash
conda create --name mmvskim python=3.11
conda activate mmvskim
pip install -r requirements.txt
```

To install FFmpeg, use `brew install ffmpeg` on macOS, `sudo apt install ffmpeg` on Ubuntu or Debian, or `choco install ffmpeg` on Windows.

`requirements.txt` installs the CPU version of PyTorch. A GPU is much faster, and also uses a larger WhisperX model: install the [CUDA build of PyTorch](https://pytorch.org/get-started/locally/) for your system first.

## What's in this repo

| File | What it is |
| :-- | :-- |
| `multimodal_video_summarization.py` | The full pipeline, run from the command line |
| `MultiModal_Video_Summarization.ipynb` | The same pipeline as a Colab notebook |
| `mmvskim-experiment-runner.ipynb` | Runs the pipeline over TVSum50 |
| `mmvskim-tvsum50-experiment-explorer.ipynb` | Evaluates the results against human ratings |

## License

[MIT](LICENSE)
