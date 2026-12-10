# Feasibility and Viability

## 1. Technical Feasibility
- ReSpeaker microphone array and INT8 DS-CNN with TensorFlow Lite Micro provide a practical approach for edge-based wake word detection.
- Integrating the components with Raspberry Pi is mainly an implementation and integration task.
- A staged development plan can be followed: Keyword Spotting, Model Optimisation, Robustness Testing and Streaming.

## 2. Market Viability
- Smart automation devices increasingly require offline and low-latency voice control.
- Local wake word detection and command caching address privacy and bandwidth concerns associated with continuous cloud processing.

## 3. Cost Viability
- The core wake word detection function can operate without cloud infrastructure.
- Cloud ASR is used only when complex commands require additional processing.
- The system is designed as a module that can be integrated with existing smart plugs, switches and appliances.

## 4. Key Challenges
- False acceptance and rejection in noisy environments.
- Limited training data across different speakers, accents and environments.
- Balancing RAM usage, latency and accuracy on constrained hardware.

## 5. Possible Improvements
- Use hard-negative mining and data augmentation to improve robustness.
- Explore two-stage detection with temporal smoothing to reduce false triggers.
- Explore Voice Activity Detection (VAD) to reduce unnecessary processing and power usage.

## Conclusion
NEXUS NODE presents a practical edge-based voice activation approach with potential for smart automation applications. Its success depends on reliable hardware and software integration, optimisation and real-world testing.
