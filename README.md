# **AUDIO TO TEXT TRANSCRIPTION**

## **OVERVIEW :**

This project performs automatic speech recognition (ASR) using the Facebook Wav2Vec2-Large-960h pretrained model imported from transformer.
It converts any spoken audio file (URL-based) into text transcription automatically.

## **FEATURES :**

* Utilizes Facebook’s Wav2Vec2 Large 960h pretrained model.
* Transcribes spoken audio from URL to text format.
* Handles resampling automatically to 16kHz for model compatibility.
* Returns accurate word-level transcription for clear speech input.

## **REQUIRED LIBRARIES :**

installed  the following Python libraries before running the project:

* torch
* requests
* soundfile as sf
* librosa
* From transformers import Wav2Vec2Processor, Wav2Vec2ForCTC



## **APPROACH**

1. Download the audio file from a given URL.

2. Load and preprocess the audio data.

3. Resample to 16kHz (if needed) for model compatibility.

4. Tokenize the audio for the model.

5. Run inference using the pretrained Wav2Vec2 model.

6. Decode the output logits into human-readable text.

7. Return the final transcription result.


## **Example Output**

**Input URL:**

**audio_url** = "https://techgurudehradun.in/audio.wav"


**Transcription Output:**

TRY OUR FREE TEXT TO SPEECH WAV FILE GENERATOR IMMEDIATELY JUST ADD SOME TEXT INTO THE SCRIPT FIELD CHOOSE A VOICE AND CLICK CREATE AUDIO TO CREATE WAV FILE FROM TEXT YOU CAN MAKE TWENTY TEXT TO VOICE WAV FILES FREE

## **RESULT :**

* Converts any spoken audio from a URL into clean English text.
* Automatically handles preprocessing, resampling, and decoding.
* Useful for transcription, voice data labeling, and speech analytics tasks.


## **Author**
**Ayush Gairola**
*Data Science Trainee*
(https://www.linkedin.com/in/ayush-gairola1310/)
(https://github.com/ayushgairola13)




