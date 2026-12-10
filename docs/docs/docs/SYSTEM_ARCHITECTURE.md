# System Architecture

## 1. Overview
NEXUS NODE uses an edge-based voice activation system. It processes voice commands locally and uses cloud support only when required.

## 2. Main Components

1. **Microphone Input:** ReSpeaker microphone array captures the user's voice.
2. **Edge Device:** Raspberry Pi processes the audio locally.
3. **Audio Preprocessing:** Noise reduction, 25 ms framing and Hamming windowing are performed.
4. **Feature Extraction:** Mel Spectrogram features of size 40 × 201 are generated.
5. **Wake Word Detection:** An INT8-optimised DS-CNN model detects the wake word "Hey Nexus".
6. **Confidence Check:** The system checks whether the detection confidence is at least 70%.
7. **Local Command Cache:** SQLite checks whether the requested command is already available.
8. **Cloud Fallback:** If the command is not available locally, cloud-based ASR is used.

## 3. System Workflow

- The microphone captures the voice.
- The Raspberry Pi preprocesses the audio.
- The system extracts Mel Spectrogram features.
- The DS-CNN model checks for the wake word.
- If confidence is below 70%, the system continues listening.
- If confidence is 70% or above, it listens for the user's command.
- SQLite checks for the command in the local cache.
- If the command is available, it is handled locally.
- If the command is unavailable, cloud ASR is used.

## 4. Architecture Benefits

- Low-latency voice processing
- Reduced cloud dependency
- Improved privacy
- Lower data usage
- Efficient edge-device operation
