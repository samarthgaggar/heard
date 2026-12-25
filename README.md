# Heard
*Speech, Stuttering, and the Machines That Listen* · Samarth Gaggar

A phone can transcribe every call it places correctly and still hang up on half the people who try to use it. [Chapter 13](13-timeouts.ipynb) shows how that happens in eight requests.

Each notebook stands on its own. The chapter links open a readable copy with an explanation of the result. The Colab links open the same code in a browser. Chapters 1 and 9 are prose chapters.

## How machines read

Chapter | Example | Run online
:---:|:---|:---
2 | [How units change a prediction](02-nearest-neighbors.ipynb) | [Colab](https://colab.research.google.com/github/samarthgaggar/heard/blob/main/02-nearest-neighbors.ipynb)
3 | [Spaces and token boundaries](03-tokenization.ipynb) | [Colab](https://colab.research.google.com/github/samarthgaggar/heard/blob/main/03-tokenization.ipynb)
4 | [Attention weights and values](04-attention.ipynb) | [Colab](https://colab.research.google.com/github/samarthgaggar/heard/blob/main/04-attention.ipynb)
5 | [Temperature and word choice](05-temperature.ipynb) | [Colab](https://colab.research.google.com/github/samarthgaggar/heard/blob/main/05-temperature.ipynb)

## How machines listen

Chapter | Example | Run online
:---:|:---|:---
6 | [Two tones and a rising pitch](06-fourier-transform.ipynb) | [Colab](https://colab.research.google.com/github/samarthgaggar/heard/blob/main/06-fourier-transform.ipynb)
7 | [From sound to letters](07-speech-recognition.ipynb) | [Colab](https://colab.research.google.com/github/samarthgaggar/heard/blob/main/07-speech-recognition.ipynb)
8 | [What averaging leaves out](08-speech-embeddings.ipynb) | [Colab](https://colab.research.google.com/github/samarthgaggar/heard/blob/main/08-speech-embeddings.ipynb)

## When speech is different

Chapter | Example | Run online
:---:|:---|:---
10 | [How transcript editing changes a score](10-word-error-rate.ipynb) | [Colab](https://colab.research.google.com/github/samarthgaggar/heard/blob/main/10-word-error-rate.ipynb)
11 | [Counting sounds and comparing detectors](11-sound-detection.ipynb) | [Colab](https://colab.research.google.com/github/samarthgaggar/heard/blob/main/11-sound-detection.ipynb)
12 | [Confidence and the cost of confirmation](12-confidence.ipynb) | [Colab](https://colab.research.google.com/github/samarthgaggar/heard/blob/main/12-confidence.ipynb)
13 | [How long a phone waits](13-timeouts.ipynb) | [Colab](https://colab.research.google.com/github/samarthgaggar/heard/blob/main/13-timeouts.ipynb)

## Reading the results

The prose and figures in the book stand on their own. In Colab, **Runtime → Run all** runs a complete example. The first cell installs any required libraries. Local runs used Python 3.12. [Download all eleven notebooks](https://github.com/samarthgaggar/heard/archive/refs/heads/main.zip) for Jupyter.

Chapter 3 downloads a tokenizer vocabulary. Chapters 7 and 8 download the [speech model](https://huggingface.co/facebook/wav2vec2-base-960h) and a public recording. The first run transfers about 400 MB of weights in addition to the software. No microphone or personal recording is needed.

The recording is Garth Comira reading *The Ashiel Mystery*, LibriSpeech 5703-47212-0000, provided by [librosa](https://librosa.org/data/audio/5703-47212-0000.txt) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Both examples use mono audio at 16 kHz.

The detector scores, phone calls and speaker groups are invented examples. Chapter 11 counts bursts in a synthetic tone. It cannot diagnose stuttering.
