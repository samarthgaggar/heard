# Heard
*Speech, Stuttering, and the Machines That Listen* · Samarth Gaggar

A phone can transcribe every call it places correctly and still hang up on half the people who try to use it. [Chapter 13](13.ipynb) shows how that happens in eight requests.

Each notebook stands on its own. The chapter links open a readable copy with an explanation of the result. The Colab links open the same code in a browser. Chapters 1 and 9 are prose chapters.

## How machines read

Chapter | Example | Run online
:---:|:---|:---
2 | [How units change a prediction](02.ipynb) | [Colab](https://colab.research.google.com/github/samarthgaggar/heard/blob/main/02.ipynb)
3 | [Spaces and token boundaries](03.ipynb) | [Colab](https://colab.research.google.com/github/samarthgaggar/heard/blob/main/03.ipynb)
4 | [Attention weights and values](04.ipynb) | [Colab](https://colab.research.google.com/github/samarthgaggar/heard/blob/main/04.ipynb)
5 | [Temperature and word choice](05.ipynb) | [Colab](https://colab.research.google.com/github/samarthgaggar/heard/blob/main/05.ipynb)

## How machines listen

Chapter | Example | Run online
:---:|:---|:---
6 | [Two tones and a rising pitch](06.ipynb) | [Colab](https://colab.research.google.com/github/samarthgaggar/heard/blob/main/06.ipynb)
7 | [From sound to letters](07.ipynb) | [Colab](https://colab.research.google.com/github/samarthgaggar/heard/blob/main/07.ipynb)
8 | [What averaging leaves out](08.ipynb) | [Colab](https://colab.research.google.com/github/samarthgaggar/heard/blob/main/08.ipynb)

## When speech is different

Chapter | Example | Run online
:---:|:---|:---
10 | [How transcript editing changes a score](10.ipynb) | [Colab](https://colab.research.google.com/github/samarthgaggar/heard/blob/main/10.ipynb)
11 | [Counting sounds and comparing detectors](11.ipynb) | [Colab](https://colab.research.google.com/github/samarthgaggar/heard/blob/main/11.ipynb)
12 | [Confidence and the cost of confirmation](12.ipynb) | [Colab](https://colab.research.google.com/github/samarthgaggar/heard/blob/main/12.ipynb)
13 | [How long a phone waits](13.ipynb) | [Colab](https://colab.research.google.com/github/samarthgaggar/heard/blob/main/13.ipynb)

## Reading the results

The prose and figures in the book stand on their own. In Colab, **Runtime → Run all** runs a complete example. The first cell installs any required libraries. Local runs used Python 3.12. [Download all eleven notebooks](https://github.com/samarthgaggar/heard/archive/refs/heads/main.zip) for Jupyter.

Chapter 3 downloads a tokenizer vocabulary. Chapters 7 and 8 download the [speech model](https://huggingface.co/facebook/wav2vec2-base-960h) and a public recording. The first run transfers about 400 MB of weights in addition to the software. No microphone or personal recording is needed.

The recording is Garth Comira reading *The Ashiel Mystery*, LibriSpeech 5703-47212-0000, provided by [librosa](https://librosa.org/data/audio/5703-47212-0000.txt) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Both examples use mono audio at 16 kHz.

The detector scores, phone calls and speaker groups are invented examples. Chapter 11 counts bursts in a synthetic tone. It cannot diagnose stuttering.
