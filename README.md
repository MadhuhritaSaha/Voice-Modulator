# 🎙️ Analog Voice Privacy Modulator

### 🔐 Real-Time Hardware-Based Voice Obfuscation System

> A fully analog system that transforms human voice into an unrecognizable signal using **Double Sideband Suppressed Carrier (DSB-SC)** modulation — designed to defeat AI voice cloning and biometric identification.

---

## 🚀 Why This Project?

With the rapid rise of **AI voice cloning and deepfake technologies**, human voice is no longer a secure biometric.

This project introduces a **real-time analog solution** that:

* ❌ Removes original voice spectral features
* 🔄 Generates only sum & difference frequencies
* 🔐 Prevents voiceprint reconstruction
* ⚡ Operates with **zero latency** (pure hardware)
* 🌐 Requires **no cloud / no digital processing**

👉 **Your voice is never digitized — hence never stolen.**

---

## 🧩 System Architecture

The system is built as a **4-stage signal processing pipeline**:

1. 🎤 **Pre-Amplifier + Bandpass Filter**
2. ⚙️ **Carrier Oscillator (NE555 Astable Mode)**
3. 🔀 **Ring Modulator (MC1496 - Core Logic)**
4. 🔊 **Output Amplifier (Class-AB Push-Pull Stage)**

---

## ⚙️ Working Principle

The system operates on **frequency mixing (heterodyning)**:

F_out = F_voice +- F_carrier

* The original voice frequency is **completely removed**
* Only **sum and difference sidebands** remain
* This destroys the **voiceprint signature**

🎧 Result:
➡️ Robotic but intelligible voice
➡️ Impossible to reconstruct original speaker identity

---

## 🔬 Circuit Breakdown

The circuit runs from a single 9V supply and is built entirely from discrete components and two
purpose-specific ICs, divided into four blocks:

### 🎤 Stage 1 — Pre-Amplifier + Bandpass Filter
Block 1 is a two-stage 2N3904 common-emitter preamplifier followed by a passive RC bandpass
filter (284 Hz – 3.38 kHz). The second stage's emitter bypass cap is deliberately omitted to cap
total gain at ~36×, preventing the MC1496 from saturating downstream.

### ⚙️ Stage 2 — Carrier Oscillator
Block 2 is a NE555P astable oscillator running at ~599 Hz, generating the square-wave carrier. A
100kΩ:1kΩ resistor attenuator brings the 555's ~3.7V output down to ~97 mV before it hits the
MC1496 carrier inputs.

### 🔀 Stage 3 — Ring Modulator (Core)
Block 3 is the MC1496 Gilbert-cell ring modulator — the heart of the circuit. The most critical
adaptation from the reference design (which used ±12V) is the Pin 5 bias resistor, which must be
6.8 kΩ, not the original 680 Ω. Using the wrong value at 9V drives the internal transistors into
saturation and kills the output entirely.

### 🔊 Stage 4 — Output Amplifier
Block 4 is a Class-AB TIP31C/TIP32C complementary push-pull output stage, driver by a
2N3904, biased out of crossover distortion by two 1N4148 diodes. A Zobel network (10Ω + 47nF)
ensures HF stability into the 8Ω speaker. The upper bias resistor is 56kΩ, recalculated for the 9V
supply

---

## 📦 Bill of Materials (Highlights)

* MC1496 (Ring Modulator IC)
* NE555 Timer
* 2N3904 BJTs
* TIP31C / TIP32C Power Transistors
* Resistors, Capacitors, Potentiometers
* Electret Microphone
* 8Ω Speaker

💰 Estimated Cost: **₹430 – ₹760**

---

## 💡 Key Engineering Insights

* Analog systems provide **true zero latency**
* Gain staging is critical to avoid distortion
* Carrier suppression tuning is essential
* Single-supply adaptation requires **bias recalculation**
* Hardware-based privacy is more secure than software solutions

---

## 🌍 Applications

* 🔐 Secure voice communication
* 📰 Journalism & anonymity
* 🕵️ Privacy protection systems
* 🤖 Anti voice-cloning hardware

---

## 🔮 Future Scope

* VCO-based dynamic modulation
* Multi-stage modulation for stronger scrambling
* PCB miniaturization
* Hybrid Analog + DSP system
* Wearable voice privacy device

---

## 👨‍💻 Contributors

* Madhuhrita Saha
* Kuntal Pradhan
* Mahrush Rezwan
* Manish Maity
* Monodip Roy

---

## ⭐ Support

If you found this project useful:

👉 Give it a **star ⭐**
👉 Share it with others

---

## 📜 License

This project is open-source under the **MIT License**

---

> Built with passion for electronics, privacy, and real-world impact 🚀
