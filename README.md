### Key Features
* **Studio-Grade Live Audio Processing:**
  * **AI Noise Suppression:** Built-in RNNoise (`nnnoiseless`) removes background fans, keyboard clicks, and room noise in real time.
  * **5-Band Voice Graphic EQ:** Includes tailored voice presets (*Flat*, *Crisp Clarity*, *Broadcast Bass*, *Podcast Warmth*, *Walkie-Talkie*) plus 3 auto-saving custom slots.
  * **Smart Voice Chain:** Real-time Auto Gain Control (AGC), 6.5 kHz De-Esser, Echo Ducking, and a visual 2-second peak-hold Noise Gate.
* **Adaptive Opus Audio (16 kbps – 128 kbps):** Switch live between ultra-low data mode (~2 KB/s) and Studio HD (~16 KB/s) with zero-byte silence suppression (DTX).
* **Built-In Local Loopback Test:** Preview your processed microphone audio, EQ, and noise gate in real time before calling anyone.
* **Global Mute Hotkey & Chimes:** Configurable system-wide mute hotkey (default `F9`) with optional 2-tone audio feedback.
* **Portable & Lightweight:** Runs as a single standalone executable with frosted-glass transparency and portable `vp2p.ini` settings persistence.

### Security & Antivirus FAQ

* **VirusTotal Scan:** [View Official Scan Report (69/70 Clean)](https://www.virustotal.com/gui/file/c8e637ef3aa87e141e21f04e2cc9967ac34e147ebba9726d38732b227713070b)
* **Why does one scanner (`Trapmine`) show a generic ML warning?**
  * `Malicious.moderate.ml.score` is a heuristic machine-learning score commonly triggered by newly compiled, unsigned Rust executables that use peer-to-peer networking and microphone APIs.
  * All major consumer antivirus engines (including **Microsoft Defender**, **Malwarebytes**, **Kaspersky**, and **Bitdefender**) verify the binary as clean.
  * No telemetry, background services, or data collection are included—the app only connects directly to the peer ID you enter.
