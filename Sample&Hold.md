# Sample and Hold 
Break analog signals to chunks. 
2 Important Components:
1) Clock Generator: a 555 timer with a potentiometer to determine the clock cycle.
2) Switched Capacitor Circuit: holding part where the computer can process on a time. Built with MOSFETS. 

_____
<img width="1365" height="811" alt="image" src="https://github.com/user-attachments/assets/9cda12c6-7d63-4f62-872b-614ee997569f" />

### Sample-and-Hold Duty Cycle & Operation

* **The Duty Cycle (95% Low, 5% High):** The square wave stays at the bottom ("low") for roughly 95% of each cycle and shoots up ("high") for a brief 5% pulse.
* **Tracking vs. Holding:**
  * **Tracking:** When the clock pulse is **high** (the short 5% window), the circuit samples/tracks the incoming analog signal.
  * **Holding:** When the clock pulse is **low** (the remaining 95% of the time), the circuit holds that voltage steady.
* **Why it matters:** This long hold period gives an Analog-to-Digital Converter (ADC) downstream enough steady time to accurately measure the voltage before the next sample arrives.

_______
# Sampling a 1kHz Sine Wave with a 10kHz Sampling Frequency 
<img width="1476" height="832" alt="image" src="https://github.com/user-attachments/assets/11b0b3d4-ed04-4855-b1a9-1672a5cfa80e" />


### Sample-and-Hold Output & Nyquist Criterion

### Sample-and-Hold & Nyquist Summary

* **How It Works:** Combining a $10\text{ kHz}$ clock with a $1\text{ kHz}$ sine wave ($V_{in}$) creates a staircase wave ($V_{out}$) because the circuit alternately samples the voltage when the clock is high and holds it steady when the clock is low.
* **Nyquist Criterion:** To prevent aliasing, the sampling frequency ($f_s$) must be at least twice the input frequency ($f_{max}$):
    $$f_s \ge 2 f_{max}$$
* **Setup:** With $f_s = 10\text{ kHz}$ and $f_{max} = 1\text{ kHz}$, the equation evaluates to:
    $$10\text{ kHz} \ge 2(1\text{ kHz}) \implies 10\text{ kHz} \ge 2\text{ kHz}$$
    Because $10\text{ kHz}$ is well above $2\text{ kHz}$, it easily satisfies the rule and correctly captures the signal.
 
 ______
 # Aliasing 
 Trying to sample a 9kHz sine wave with a 10kHz sampling frequency. 

<img width="1312" height="737" alt="image" src="https://github.com/user-attachments/assets/23f45da5-f3d1-49a7-bb84-a1d7107cb648" />

When the input frequency exceeds half of the sampling rate, the Nyquist criteria fails, causing aliasing where the signal is distorted and misrepresented.


