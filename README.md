# NEXUS NODE
## Low Latency and Efficient Voice Activator for Edge Device

**Smart India Hackathon 2026**

| Project Details | Information |
|---|---|
| Team Name | NEXUS NODE |
| Problem Statement ID | 26172 |
| Problem Statement | Low Latency and Efficient Voice Activator for Edge Device |
| Theme | Smart Automation |
| Category | Hardware |

## 1. Project Overview

NEXUS NODE is a voice activation system designed for edge devices. It uses local wake-word detection and a local command cache to process frequently used voice commands. The system is designed to reduce response time, unnecessary cloud communication, data usage, and power consumption.

The custom wake word for this system is **"Hey Nexus"**.

## 2. Problem Statement

Traditional cloud-based voice assistants face several challenges:

- **High Data Usage:** Continuous audio transmission increases network usage.
- **Power Consumption:** Unnecessary computation and continuous cloud communication consume more power.
- **Privacy Concerns:** Voice data may be processed and stored on third-party servers.
- **Slow Response:** Cloud dependency can increase response time due to network latency.

## 3. Proposed Solution

NEXUS NODE uses an adaptive edge-cloud architecture.

- **Local Wake Word Detection:** An INT8-optimised DS-CNN model is designed to detect the custom wake word "Hey Nexus".
- **Local Command Cache:** SQLite stores frequently used commands for quick access.
- **Cloud Fallback:** Complex or uncached commands are sent to cloud-based Automatic Speech Recognition (ASR).
- **Low-Latency Design:** Frequent commands are processed locally to reduce network dependency.

## 4. System Workflow

1. Voice input is captured using a ReSpeaker Microphone Array.
2. Raspberry Pi receives the audio input.
3. Audio preprocessing is performed.
4. Audio is converted into a Mel Spectrogram.
5. The INT8 DS-CNN model checks for the wake word "Hey Nexus".
6. If the confidence score is 70% or higher, the system listens for the command.
7. The command is checked in the SQLite local cache.
8. If the command is available, the corresponding local action is executed.
9. If the command is not available, it is forwarded to cloud-based ASR for further processing.

## 5. Technologies Used

- Python
- Raspberry Pi
- ReSpeaker Microphone Array
- INT8 Quantised DS-CNN
- SQLite
- Mel Spectrogram
- Cloud-based Automatic Speech Recognition (ASR)

## 6. Audio Processing

The proposed audio preprocessing pipeline includes:

- Noise Reduction
- Framing – 25 ms
- Hamming Windowing
- Mel Spectrogram – 40 × 201

## 7. Applications

- Smart Home Automation
- Lighting Control
- Electrical Appliance Control
- Security Systems
- Farm Equipment Control
- Local Monitoring in Rural and Remote Areas

## 8. Key Advantages

- Reduced dependency on cloud services.
- Faster execution of frequently used commands.
- Reduced data usage through local processing.
- Improved privacy through local command handling.
- Designed for low-power edge devices.

## 9. Project Status

This repository documents the NEXUS NODE project design and development. The trained wake-word model, hardware integration, and cloud ASR configuration need to be added and tested as part of implementation.

## 10. Future Enhancements

- Complete integration of the trained INT8 DS-CNN model.
- Real-time voice command recognition.
- Hardware-based IoT appliance control.
- Cloud ASR integration for complex commands.
- Performance testing for latency and power consumption.

---

**Team NEXUS NODE | Smart India Hackathon 2026**
