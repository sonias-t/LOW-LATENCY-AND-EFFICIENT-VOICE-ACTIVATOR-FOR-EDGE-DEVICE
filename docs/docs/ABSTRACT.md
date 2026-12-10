# Abstract

NEXUS NODE is a Low Latency and Efficient Voice Activator designed for edge devices. The main aim of this project is to reduce the limitations of traditional cloud-based voice assistants, such as high data usage, power consumption, privacy concerns, and slow response time.

The proposed system uses a Raspberry Pi as the edge processing device and a ReSpeaker Microphone Array to capture voice input. An INT8-optimised Deep Separable Convolutional Neural Network (DS-CNN) is proposed for detecting the custom wake word "Hey Nexus" locally.

The captured audio undergoes preprocessing, including noise reduction, framing, and Hamming windowing. The processed audio is converted into a Mel Spectrogram for wake-word detection. When the confidence score reaches the specified threshold of 70%, the system listens for the user's command.

Frequently used commands are stored in a local SQLite database. If a command is available in the database, the corresponding action can be executed locally. If the command is not available, it can be forwarded to cloud-based Automatic Speech Recognition (ASR) for further processing.

This adaptive edge-cloud approach is designed to reduce unnecessary cloud communication, improve response time, minimise data usage, and support privacy-aware smart automation.

**Keywords:** Edge Computing, Voice Activation, Wake Word Detection, DS-CNN, INT8 Quantisation, Raspberry Pi, SQLite, Smart Automation.
