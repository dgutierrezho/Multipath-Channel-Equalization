# Multipath Channel Characterization and Digital Equalization

## Project Overview
In real-world communication environments,such as underwater acoustics, signals often travel along multiple paths, causing significant amplitude and phase distortion. This project focuses on simulating a multipath channel, characterizing its distortion in the frequency and Z-domains, and designing a digital equalizer using inverse filtering techniques to restore signal integrity.

## Engineering Problem
A multipath channel can be modeled by its impulse response $h[n]$. In this simulation, the channel was defined as:

$$h[n] = \delta[n] - 0.5\delta[n - 4]$$

This creates a "comb filter" effect in the frequency domain, where specific frequencies are nulled out, leading to data loss in a communication system. The goal was to design an inverse filter $h_1[n]$ such that the cascaded system $h_2[n]$ approximates an ideal impulse:

$$h_2[n] = h[n] * h_1[n] \approx \delta[n]$$

## Technical Implementation
The project was implemented in **MATLAB** and utilized the following DSP concepts:

* **Frequency Characterization:** Computed the $N_{FFT} = 256$ point FFT to analyze the magnitude $|H(k)|$ and phase $\angle H(k)$ distortion.
* **Equalizer Design:** Designed an inverse filter in the frequency domain using the relationship $H_1(k) = \frac{1}{H(k)}$.
* **Performance Comparison:** Evaluated the equalizer performance by varying the filter length ($N = 16$ vs. $N = 64$) to observe the impact of circular convolution and frequency sampling.
* **Z-Domain Analysis:** Plotted system zeros on the Z-plane to monitor how the equalizer attempted to cancel channel zeros.



## Key Results
### 1. Channel Distortion
The original channel introduced significant periodic notches in the magnitude response. By analyzing the zero locations on the Z-plane, I identified that the multipath delay creates zeros that "eat" into the frequency response.

### 2. Equalization Performance ($N=16$ vs. $N=64$)
* **$N=16$:** The resulting cascaded response $h_2[n]$ showed significant residual "ringing" and errors due to the short filter length.
* **$N=64$:** By increasing the DFT length, the inverse filter much more accurately approximated the theoretical infinite-length inverse. The final output $h_2[n]$ closely resembled an ideal delta function $\delta[n]$, successfully equalizing the channel.

> **Engineering Insight:** This project highlights a key trade-off in DSP: increasing filter length improves accuracy and equalization but increases computational complexity and latency.

## Tools Used
* **MATLAB** (Signal Processing Toolbox)
* **DSP Techniques:** FFT/IFFT, Z-Plane Analysis, Circular vs. Linear Convolution, Zero-padding.
