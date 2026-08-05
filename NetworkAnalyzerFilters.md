# Microphone Preamplifier filters

# Low Pass Filter 

<img width="1427" height="846" alt="image" src="https://github.com/user-attachments/assets/be929baa-f575-4926-8e1e-e4e70d9dd420" />

### Low-Pass Filter Summary

* **Cutoff Frequency ($f_c$):** Approximately **$1.59\text{ kHz}$** ($1,599\text{ Hz}$). This is the exact point where the filter's magnitude drops by $-3\text{ dB}$, meaning the output signal's power is cut in half.
* **Phase Shift at Cutoff:** Exactly **$-45^\circ$**.
* **What it means:** The phase shift represents the time delay the capacitor introduces into the signal. At low frequencies, the signal passes through with almost no delay ($0^\circ$). At high frequencies, the capacitor slows the signal down significantly, causing a maximum delay that flattens out near $-90^\circ$.

# High Pass Filter 

<img width="1362" height="815" alt="image" src="https://github.com/user-attachments/assets/6e128d12-8879-4f1d-99cc-d8635f02cbc2" />

### High-Pass Filter Summary

* **Cutoff Frequency ($f_c$):** Approximately **$14.6\text{ Hz}$** ($14.598\text{ Hz}$ based on your cursor $C_2$). This is the exact point where the filter's magnitude drops by $-3\text{ dB}$, meaning the output signal's power is cut in half.
* **Phase Shift at Cutoff:** Exactly **$+45^\circ$** ($44.19^\circ$).
* **What it means:** Unlike a low-pass filter, a high-pass filter blocks low frequencies and lets high frequencies pass through. At very low frequencies, the capacitor blocks the signal significantly, causing a large phase shift. At high frequencies, the signal passes right through with almost no delay ($0^\circ$).
