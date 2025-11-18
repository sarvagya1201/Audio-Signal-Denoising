# Audio Signal Processing Project: Noise Reduction Analysis

## 1. Project Overview
This project explores Digital Signal Processing (DSP) techniques to enhance audio quality by removing unwanted noise from a recording. The primary goal is to design, implement, and evaluate various digital filters to separate a clean audio signal from background noise in the file `noisysignal.wav`.

The project utilizes **MATLAB** to implement both **Finite Impulse Response (FIR)** and **Infinite Impulse Response (IIR)** filters. By comparing these filters quantitatively (Signal-to-Noise Ratio) and qualitatively (listening tests), we determine the optimal filtering strategy for this specific noise profile.

## 2. Technical Specifications

### Input Signal
* **Source File:** `noisysignal.wav`
* **Target Cutoff Frequency:** 1000 Hz (1 kHz)
* **Nyquist Condition:** The cutoff is normalized relative to the Nyquist frequency ($f_s/2$) before processing.

### Filter Implementations
The project compares two distinct classes of digital filters:

#### A. FIR Filters (Finite Impulse Response)
Designed using the **Window Method**. These filters are inherently stable but typically require a higher order to achieve sharp roll-offs.
* **Filter Order:** 50
* **MATLAB Function:** `firl()`
* **Window Types Tested:**
    * **Hamming Window:** Minimizes nearest side lobe magnitude.
    * **Blackman Window:** Provides steeper roll-off and lower side-lobes than Hamming.

#### B. IIR Filters (Infinite Impulse Response)
Designed using analog prototypes mapped to the digital domain. These achieve steeper cutoffs with much lower orders but risk instability if not designed correctly.
* **Filter Order:** 1 (Low order chosen for computational efficiency)
* **MATLAB Functions:** `butter()`, `cheby2()`, `ellip()`, `besself()`
* **Filter Types Tested:**
    * **Butterworth:** Maximally flat magnitude response in the passband.
    * **Chebyshev Type II:** Flat passband with ripples in the stopband (RippleStop = 20 dB).
    * **Elliptic (Cauer):** Equiripple in both passband and stopband (RipplePass = 1 dB, RippleStop = 40 dB).
    * **Bessel:** Maximally flat group delay (linear phase response), preserving signal wave shape.

## 3. Performance Results & Analysis

The performance of each filter was evaluated by calculating the **Signal-to-Noise Ratio (SNR)**. A higher SNR indicates a cleaner signal with less residual noise.

| Rank | Filter Type | Class | Order | Details | SNR Result |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | **Bessel** | IIR | 1 | Analog prototype | **26.87 dB** |
| 2 | Chebyshev Type II | IIR | 1 | Stopband Ripple: 20dB | 18.42 dB |
| 3 | Hamming | FIR | 50 | Window Method | 7.11 dB |
| 4 | Blackman | FIR | 50 | Window Method | 6.92 dB |
| 5 | Butterworth | IIR | 1 | Maximally Flat | 3.69 dB |
| 6 | Elliptic | IIR | 1 | PB Ripple: 1dB, SB Ripple: 40dB | 2.13 dB |

**Key Finding:** The **Bessel IIR filter** significantly outperformed all others in this specific scenario, achieving an SNR of nearly 27 dB. The standard FIR filters (Hamming/Blackman) provided consistent but moderate improvements (~7 dB).

## 4. Repository Structure

* **Source Code (`.mlx` / `.pdf`):**
    * `handout3.mlx`: **(Main Script)** The complete comparative analysis script. It loads the audio, runs all 6 filters, calculates SNR for each, and prints the results table.
    * `handout1.mlx`: A focused script for designing and visualizing the **FIR Blackman** filter.
    * `handout2.mlx`: A focused script for designing and visualizing the **IIR Elliptic** filter.
* **Audio Data:**
    * `noisysignal.wav`: The original raw audio input.
    * `filteredSignalFIR.wav`: Output audio processed by the FIR filter.
    * `filteredSignalIIR.wav`: Output audio processed by the IIR filter.
* **Documentation:**
    * `README.md`: Project documentation and analysis.

## 5. Usage Instructions

### Prerequisites
* MATLAB R2018b or newer.
* Signal Processing Toolbox (required for `firl`, `cheby2`, `ellip`, `snr` functions).

### Running the Simulation
1.  Clone this repository to your local machine.
2.  Open MATLAB and navigate to the project folder.
3.  Open `handout3.mlx` (or the corresponding `.pdf` to view the code).
4.  Run the script. It will:
    * Load `noisysignal.wav`.
    * Compute filter coefficients for all types.
    * Apply filters to the data.
    * **Play Audio:** You will hear the original noisy sound followed by the filtered versions.
    * **Display Results:** The Command Window will output the SNR values for comparison.