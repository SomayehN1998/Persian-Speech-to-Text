# Persian Speech-to-Text System

## Project Overview

This project implements a Persian Speech-to-Text system using Python and Google Speech Recognition.

The system captures speech through a microphone, converts Persian audio into text, and saves both the recognized text and recorded audio.

It also analyzes audio file properties and evaluates speech recognition performance using Word Error Rate (WER) and Character Error Rate (CER).

## Technologies and Libraries

- Python
- SpeechRecognition
- PyAudio
- Google Speech Recognition API
- Wave
- Regular Expressions (re)
- Pathlib

## Project Workflow

The project consists of four main steps:

1. Recording Persian speech through a microphone.
2. Converting speech into text using Google Speech Recognition.
3. Analyzing the recorded audio file.
4. Evaluating recognition accuracy and analyzing potential errors.

## Code Explanation

### Cell 1: Single Speech Recording and Recognition

This section initializes the speech recognition system and records audio through the computer's microphone.

Main operations:

- Initialize the Recognizer object.
- Adjust the microphone for ambient noise.
- Capture audio using the microphone.
- Set a maximum recording duration.
- Recognize Persian speech using the `fa-IR` language setting.
- Save the recognized text in a TXT file.
- Save the recorded audio in WAV format.

Output files:

- `speech.txt`: Contains the recognized Persian text.
- `recording.wav`: Contains the recorded audio.

### Cell 2: Audio File Information and Analysis

This section extracts technical information from the recorded WAV file.

The following audio properties are analyzed:

- File name
- Recording duration
- Sample rate
- Number of audio channels
- Audio type (Mono or Stereo)
- Sample width
- File size

The Python `wave` module is used to read the audio file properties.

### Cell 3: Speech Recognition Evaluation

This section evaluates the accuracy of the speech recognition system by comparing the recognized text with the manually provided reference text.

First, Persian text normalization is performed to reduce differences caused by character variations and punctuation.

The Levenshtein Distance algorithm is implemented to calculate the minimum number of editing operations required to transform one text into another.

Two evaluation metrics are calculated:

**Word Error Rate (WER)**

WER measures the percentage of word-level errors between the reference text and the recognized text.

Formula:

WER = (S + D + I) / N × 100

Where:

- S: Number of substitutions
- D: Number of deletions
- I: Number of insertions
- N: Total number of words in the reference text

**Character Error Rate (CER)**

CER measures the percentage of character-level errors between the reference text and the recognized text.

Formula:

CER = (Character Edit Distance / Total Reference Characters) × 100

Lower WER and CER values indicate better recognition performance.

### Cell 4: Error Analysis and Improvement Suggestions

This section analyzes the speech recognition process and provides information about potential recognition errors.

It includes:

- Recognition performance information
- Potential recognition errors
- Suggestions for improving recognition accuracy
- System limitations
- Final evaluation results

Potential sources of recognition errors include background noise, microphone quality, speaking speed, pronunciation, and network connectivity.

The improvement suggestions include noise reduction, better recording conditions, clear pronunciation, and the use of Persian-optimized speech recognition models.

## Evaluation Results

The system was tested using a Persian speech sample.

The recognized text was compared with the manually provided reference text.

| Evaluation Metric | Result |
|---|---|
| Word Error Rate (WER) | 0.00% |
| Character Error Rate (CER) | 0.00% |

Audio file specifications:

| Property | Value |
|---|---|
| Audio Format | WAV |
| Sample Rate | 44,100 Hz |
| Channels | 1 (Mono) |
| Sample Width | 2 bytes |
| Recording Duration | 12.35 seconds |

The evaluation results show that the recognized text exactly matched the reference text in the tested sample.

## Requirements

The project requires the following Python libraries:

- SpeechRecognition
- PyAudio

Install the dependencies using:

```bash
pip install -r requirements.txt
```

## Execution

Run the notebook cells sequentially, starting from Cell 1.

An active internet connection and a working microphone are required for speech recognition.

## Limitations

- An internet connection is required to use Google Speech Recognition.
- Recognition accuracy depends on audio quality and pronunciation.
- Performance may vary across speakers and recording conditions.
- The internal recognition model of Google Speech Recognition is not directly accessible.
