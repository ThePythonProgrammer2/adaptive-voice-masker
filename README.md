
Adaptive Voice Masker v3

A privacy-focused, browser-based acoustic masking tool that protects spoken conversations and blocks external chatter. It runs 100% locally in your browser with zero server uploads or external dependencies.
🔗 Launch Live App (https://thepythonprogrammer2.github.io/adaptive-voice-masker/)

🔒 Privacy First

• 100% Local Processing: All microphone input and audio synthesis happen directly inside your browser using the Web Audio API. No audio is ever recorded, stored, or sent to a server.
• Offline & Local-File Ready: Works directly from local files (file://) without origin errors, or hosted over HTTPS.

🎛️ How It Works

Instead of relying on static white noise alone, Adaptive Voice Masker v3 layers three acoustic techniques to disrupt speech intelligibility:
1. Stereo Pink & Brown Noise: Creates a warm, comfortable low-frequency sound floor.
2. Shifting Formant Babble: Generates speech-like frequency resonances that dynamically shift to mask human vocal patterns.
3. Quad-Overlap Reversed-Grain Scrambler: Captures short micro-grains of live audio, reverses them, and overlaps them to scramble nearby speech cadence.

🚀 Features & Controls

• Auto-Calibration & Presets: Quickly adapt to your environment with Auto-Calibrate or one-click presets (Quiet Room, Nearby Voices, Heavy Chatter).
• Real-Time Speech Trigger: Monitors incoming speech cadence energy against the room floor and dynamically scales masking volume up to your Max Volume Ceiling.
• Fine-Tuned Sliders: Independently adjust Idle Floor Volume, Speech Trigger Sensitivity, Shifting Formant Babble, Live Reversed-Grain Scrambler, and Max Volume Ceiling.
• Quality-of-Life: Press Spacebar anytime to start or stop the masker. All slider and microphone preferences auto-save locally in your browser.

💻 Running Locally

If you prefer to run the tool offline without using the live web link:
1. Download or clone this repository.
2. Double-click index.html to open it in any modern browser (Chrome, Edge, Firefox, or Safari).
3. Grant microphone permissions when prompted and click Start Masker.

## 📄 License
This project is dedicated to the public domain under [The Unlicense](https://unlicense.org). Anyone is free to copy, modify, publish, use, compile, sell, or distribute this software for any purpose, commercial or non-commercial, and by any means.

