# Testing Plan

## 1. Microphone Input Testing
- Check whether the ReSpeaker microphone captures voice input.
- Test voice input in different noise conditions.

## 2. Audio Processing Testing
- Verify noise reduction.
- Check 25 ms audio framing.
- Verify Hamming windowing and Mel Spectrogram feature extraction.

## 3. Wake Word Detection Testing
- Test the DS-CNN model with the wake word "Hey Nexus".
- Check whether the system applies the 70% confidence threshold correctly.
- Verify that unrelated sounds do not activate the system unnecessarily.

## 4. Local Command Testing
- Check whether SQLite identifies commands available in the local cache.
- Verify local command handling.

## 5. Cloud Fallback Testing
- Test whether uncached commands are handled through cloud-based ASR.
- Check the system's behaviour when cloud support is unavailable.

## 6. Performance Testing
- Evaluate response latency.
- Observe memory and processing usage on the Raspberry Pi.
- Check the system's overall resource efficiency.

## 7. Expected Result
The testing process aims to verify reliable wake word detection, correct command handling, low-latency operation and efficient edge-device performance.
