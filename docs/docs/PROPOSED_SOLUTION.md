# Proposed Solution

## 1. Overview

NEXUS NODE proposes an adaptive edge-cloud voice activation system that performs wake-word detection and frequently used command processing locally on an edge device.

The system uses Raspberry Pi for edge processing, a ReSpeaker Microphone Array for voice input, an INT8-optimised DS-CNN model for custom wake-word detection, and SQLite for local command caching.

## 2. Main Components

### 2.1 Voice Input
The ReSpeaker Microphone Array captures the user's voice input and sends the audio to the Raspberry Pi.

### 2.2 Edge Device
Raspberry Pi acts as the main processing unit. It handles audio preprocessing, wake-word detection, and command processing.

### 2.3 Audio Preprocessing
The captured audio is prepared using:
- Noise reduction
- 25 ms framing
- Hamming windowing

### 2.4 Feature Representation
The processed audio is converted into a Mel Spectrogram with a feature representation of 40 × 201.

### 2.5 Wake-Word Detection
An INT8-optimised DS-CNN model is designed to detect the custom wake word "Hey Nexus".

### 2.6 Wake-Word Decision
The system checks the model's confidence score:
- Confidence score of 70% or above: Listen for the user's command.
- Confidence score below 70%: Ignore the input and continue listening.

### 2.7 Local Command Cache
Frequently used commands are stored in an SQLite database. The system checks whether the requested command is available in the local cache.

### 2.8 Local Action
If the command is available, the corresponding local action can be executed without cloud processing.

### 2.9 Cloud Fallback
If the command is not available in the local cache, it is forwarded to cloud-based Automatic Speech Recognition (ASR) for further processing.

## 3. Working Principle

1. Capture voice input.
2. Process the audio.
3. Extract Mel Spectrogram features.
4. Detect the wake word "Hey Nexus".
5. Verify the confidence score.
6. Listen for the user's command.
7. Search the SQLite command cache.
8. Execute the command locally if available.
9. Use cloud ASR for commands that are not available locally.

## 4. Expected Benefits

- Faster response for frequently used commands.
- Reduced unnecessary cloud communication.
- Lower data usage.
- Improved privacy through local command processing.
- Efficient operation on edge devices.

## 5. Potential Applications

- Smart home automation.
- Lighting and appliance control.
- Security systems.
- Farm equipment control.
- Local monitoring in rural and remote areas.

---

**Team NEXUS NODE**
