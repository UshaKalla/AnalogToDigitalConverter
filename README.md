# AnalogToDigitalConverter
Converting analog signals from a microphone to digital signals that can we output for a speaker


---

## 1. Microphone Frontend & Filtering

### Microphone & High-Pass Filter
* **Microphone:** Converts acoustic sound waves (your voice or a test tone) into an electrical AC voltage signal ($V_{mic}$).
* **High-Pass Filter:**
  * Blocks very low frequencies.
  * Eliminates unwanted DC bias offsets, mechanical handling thuds, and low-frequency room hums.

### Non-Inverting Amplifier & Low-Pass Filter
* **Non-Inverting Op-Amp (TL072):** Amplifies the weak audio signal to a usable voltage range with high input impedance.
* **Low-Pass Filter:**
  * Acts as an **anti-aliasing filter**.
  * Removes high-frequency noise before the analog signal gets sampled, ensuring compliance with the Nyquist criterion.

---

## 2. Sample-and-Hold Stage

### Buffer & Clock Integration
* **Buffer:** Placed before the sample-and-hold circuit to act as an impedance isolator, ensuring the sample-and-hold network does not load down or distort the filtered microphone signal.
* **Clock ($V_{clock}$ via 555 Timer):** Generates a square wave clock signal (e.g., $10\text{ kHz}$) that controls the NMOS transistors (NT1 and NT2).

### Operation of NMOS Switches & Capacitor
* **Tracking (Switches ON):** When the clock is high, the NMOS transistors turn on. Current flows through the $47\Omega$ resistor, allowing the $100\text{nF}$ capacitor to quickly charge or discharge to track the instantaneous AC voltage of the incoming signal.
* **Holding (Switches OFF):** When the clock goes low, the transistors turn off, isolating the capacitor. The capacitor holds that exact voltage steady as a DC level representation during the sample window, producing the characteristic **staircase waveform**.

---

## 3. Final Buffer & Speaker Output

* **Buffer (Voltage Follower):** Positioned immediately after the sample-and-hold capacitor. 
* **Why it is needed:** An $8\Omega$ speaker has a very low impedance and would instantly drain/discharge the delicate voltage held on the $100\text{nF}$ capacitor. The buffer provides extremely high input impedance (protecting the capacitor charge) while supplying enough output drive current to power the speaker.
