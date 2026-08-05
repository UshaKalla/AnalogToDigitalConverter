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
<img width="1476" height="832" alt="image" src="https://github.com/user-attachments/assets/11b0b3d4-ed04-4855-b1a9-1672a5cfa80e" />


### Sample-and-Hold Output & Nyquist Criterion

* **Final Result ($V_{in}$ vs $V_{out}$):** Combining your $10\text{ kHz}$ clock signal with a $1\text{ kHz}$ sine wave input ($V_{in}$) produces a staircase waveform.
  * **The Smooth Wave ($V_{in}$ - Orange Line):** The continuous, smooth sinusoidal wave from your signal generator.
  * **The Stepped Wave ($V_{out}$ - Blue Line):** The output of your sample-and-hold circuit, appearing as a series of flat steps.
* **Why it looks like stairs:**
  * *Tracking:* When the clock is high, the NMOS transistors turn on and quickly sample the exact voltage of the smooth sine wave.
  * *Holding:* When the clock is low, the transistors turn off, and the capacitor holds that voltage steady until the next sample is taken.
-------
* **Nyquist Criterion & Equation:**
  * The Nyquist theorem states that the sampling frequency ($f_s$) must be strictly greater than twice the highest frequency component ($f_{max}$) of the input signal to avoid aliasing:
    $$\omega_s > 2 f_{max}$$
    or 
    $$f_s \ge 2 f_{max}$$
  * In your setup, $f_s = 10\text{ kHz}$ and $f_{max} = 1\text{ kHz}$. Plugging this into the equation:
    $$10\text{ kHz} \ge 2(1\text{ kHz}) \implies 10\text{ kHz} \ge 2\text{ kHz}$$
  * Because $10\text{ kHz}$ is well above $2\text{ kHz}$, it easily satisfies the Nyquist criterion, ensuring enough data points are captured to accurately reconstruct the signal.
