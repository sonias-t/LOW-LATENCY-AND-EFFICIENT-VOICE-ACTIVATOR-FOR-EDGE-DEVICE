# Implementation Plan

## 1. Hardware Setup
- Set up the Raspberry Pi as the edge computing device.
- Connect the ReSpeaker microphone array to capture voice input.

## 2. Audio Input Processing
- Capture voice input through the microphone.
- Apply noise reduction.
- Divide audio into 25 ms frames.
- Apply Hamming windowing.

## 3. Feature Extraction
- Generate Mel Spectrogram features.
- Use the extracted features as input to the wake word detection model.

## 4. Wake Word Detection
- Use an INT8-optimised DS-CNN model.
- Detect the wake word "Hey Nexus".
- Check the detection confidence against the 70% threshold.

## 5. Command Processing
- Listen for the user's command after successful wake word detection.
- Check the SQLite local command cache.
- Execute the command locally when it is available.

## 6. Cloud Fallback
- Use cloud-based ASR when a command is not available in the local cache.
- Process complex or uncached commands through cloud support.

## 7. Expected Outcome
The system aims to provide faster voice interaction, reduced cloud dependency, improved privacy and efficient edge-device operation.
