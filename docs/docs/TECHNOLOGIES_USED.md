# Technologies Used

## 1. Hardware
- **Raspberry Pi:** Used as the edge computing device.
- **ReSpeaker Microphone Array:** Used to capture voice input.

## 2. Software and Technologies
- **Python:** Used for system development and processing.
- **SQLite:** Used to store and retrieve local command data.
- **Deep Learning:** Used for wake word detection.
- **DS-CNN:** Used for detecting the wake word "Hey Nexus".
- **INT8 Quantization:** Used to optimise the model for edge-device execution.
- **Mel Spectrogram:** Used for audio feature extraction.
- **Cloud-based ASR:** Used as a fallback for complex or uncached commands.

## 3. Audio Processing
- Noise reduction
- 25 ms audio framing
- Hamming windowing
- Mel Spectrogram feature extraction

## 4. Key Technologies
These technologies support low-latency processing, reduced cloud dependency, efficient resource usage and improved privacy.
