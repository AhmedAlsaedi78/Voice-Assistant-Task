# Voice Assistant Task

## Overview

This task is a simple voice assistant built using Python.

The system records the user's voice, converts the speech into text, sends the text to an AI language model, and then converts the AI response back into audio.

## How It Works

The task has three main steps:

1. Convert audio input to text using Whisper.
2. Generate a response using Cohere LLM.
3. Convert the generated response to audio using gTTS.

## Tools and Libraries

- Python
- Jupyter Notebook
- OpenAI Whisper
- Cohere API
- gTTS
- SoundDevice
- SciPy
- FFmpeg

## Step 1: Load Whisper

Whisper is used to convert speech into text.

The `base` Whisper model was used in this task.

## Step 2: Record Audio

The microphone records the user's voice for a few seconds.

The recorded audio is saved as:

`input.wav`

## Step 3: Speech to Text

Whisper reads the recorded audio file and converts it into text.

Example:

`How are you?`

## Step 4: Generate AI Response

The converted text is sent to the Cohere language model.

Cohere generates a response based on the user's speech.

For security reasons, the Cohere API key is hidden from the uploaded code.

The code uses:

`YOUR_API_KEY`

instead of showing the real API key.

## Step 5: Text to Speech

The AI response is converted into speech using gTTS.

The generated audio is saved as:

`response.mp3`

## Step 6: Play the Response

The generated audio is played directly inside Jupyter Notebook.

## Output

The image below shows an example of the task output.

![Task Output](output.png)

The system successfully:

- Converted speech into text.
- Generated an AI response.
- Converted the response into audio.
- Played the final audio inside Jupyter Notebook.

## Final Workflow

User Voice  
↓  
Whisper  
↓  
Text  
↓  
Cohere LLM  
↓  
AI Response  
↓  
gTTS  
↓  
Audio Response

## Security Note

The real API key is not included in the GitHub repository for security reasons.

Anyone who wants to run the code should replace:

`YOUR_API_KEY`

with their own Cohere API key.
