
# Signals and Systems — MATLAB Computational Projects

### Discrete-Time Systems | Laplace Transform | Audio Signal Processing

## Overview

This repository contains computational exercises and MATLAB implementations developed for the Signals and Systems course at Sharif University of Technology.

The project explores fundamental concepts in signal processing and system analysis through mathematical modeling, numerical simulations, and practical audio processing applications.

The main topics include:

- Discrete-time system analysis using the Z-transform
- Pole-zero analysis and system stability
- Impulse response calculations
- Continuous-time system analysis using the Laplace transform
- Differential and difference equations
- Digital audio processing
- Echo generation and filtering
- Noise generation and analysis
- Stereo panning and fading effects

## Project Information

**Course:** Signals and Systems  
**University:** Sharif University of Technology  
**Semester:** Spring 2025  
**Programming Language:** MATLAB

---

## 1. Discrete-Time System Analysis

### Z-Transform and Pole-Zero Analysis

The first part investigates discrete-time linear time-invariant (LTI) systems using the Z-transform.

The Z-transform is defined as:

$$
X(z)=\sum_{n=-\infty}^{\infty}x[n]z^{-n}
$$

MATLAB simulations were used to investigate the relationship between pole locations and system behavior.

### Pole Locations and Stability

Different systems were analyzed to understand:

- The effect of pole magnitude on impulse response decay
- The relationship between pole locations and stability
- The behavior of systems with poles outside the unit circle
- The effect of repeated poles
- Oscillatory responses caused by complex-conjugate poles

For a causal rational discrete-time LTI system, BIBO stability requires all poles of the reduced transfer function to lie strictly inside the unit circle.

### Impulse Response Analysis

Impulse responses were calculated and compared for different transfer functions.

For example:

$$
H(z)=\frac{1}{1-az^{-1}}
$$

The corresponding causal impulse response is:

$$
h[n]=a^n u[n]
$$

The effect of different values of `a` was investigated.

### Z-Transform Properties

MATLAB's symbolic capabilities were used to investigate properties of the Z-transform, including:

- Time-domain multiplication by the sample index
- Transform-domain differentiation
- Convolution properties
- Pole-zero relationships
- Region of convergence (ROC)

### Difference Equation Analysis

Discrete-time systems described by difference equations were also investigated.

One example studied was:

$$
y[n]-0.5y[n-1]+0.25y[n-2]
=x[n]+2x[n-1]+x[n-3]
$$

The system response was calculated using recursive methods and Z-transform techniques.

The analytical results were compared with MATLAB simulations.

---

## 2. Continuous-Time System Analysis

### Laplace Transform

The second part focuses on continuous-time systems and the Laplace transform.

The Laplace transform is defined as:

$$
X(s)=\int_{-\infty}^{\infty}x(t)e^{-st}dt
$$

The exercises include:

- Calculating Laplace transforms
- Finding inverse Laplace transforms
- Investigating transform properties
- Analyzing continuous-time system responses
- Solving differential equations

### Differential Equation Solutions

Laplace-transform techniques were used to solve differential equations under specified initial conditions.

The solutions were evaluated analytically and checked using MATLAB.

### System Response Analysis

Continuous-time system behavior was investigated through transfer functions and time-domain responses.

The analysis connects mathematical system representations with their corresponding physical and dynamic behavior.

---

## 3. Digital Audio Signal Processing

The third part applies signal processing concepts to practical audio signals.

MATLAB was used to manipulate, filter, and generate audio signals.

### Audio Signal Fundamentals

The initial experiments investigated:

- Mono and stereo audio formats
- Audio sampling frequency
- Signal amplitude
- Audio playback
- Time-domain signal representation

Audio signals sampled at 44.1 kHz were used in the processing exercises.

### Amplitude Scaling

Different amplification factors were applied to audio signals to investigate the effect of amplitude changes.

For a discrete-time audio signal:

$$
y[n]=Ax[n]
$$

where `A` is the amplification factor.

The experiments included amplification and attenuation of audio signals.

---

## 4. Audio Echo Generation

An echo effect was implemented by combining the original audio signal with a delayed and attenuated version.

The echo system can be described as:

$$
y[n]=x[n]+\alpha x[n-N_d]
$$

where:

- `x[n]` is the original audio signal.
- `α` is the echo attenuation coefficient.
- `N_d` is the delay in samples.

The delay was selected as:

$$
N_d=0.2F_s
$$

corresponding to an echo delay of 0.2 seconds.

The resulting audio signals were generated and analyzed in MATLAB.

### Audio Filtering

Digital filtering techniques were applied to audio signals to investigate changes in frequency content.

The experiments included low-pass filtering and analysis of the resulting audio signals.

---

## 5. Noise Generation and Analysis

Different noise models were investigated and applied to audio signals.

### White Noise

White noise has an approximately constant power spectral density across frequency.

Gaussian and uniformly distributed random noise were generated using MATLAB.

### Colored Noise

Colored noise exhibits frequency-dependent power spectral characteristics.

The following noise types were explored:

- Pink noise
- Brown noise
- Blue noise
- Violet noise

Colored noise generation was investigated using MATLAB signal processing tools.

### Sinusoidal Interference

Single-frequency sinusoidal interference was added to audio signals to simulate tonal noise.

### Noise Experiments

The experiments involved:

1. Generating noise signals.
2. Adding noise to original audio recordings.
3. Comparing the resulting waveforms.
4. Listening to the modified audio.
5. Investigating the relationship between noise characteristics and perceived sound quality.

---

## 6. Stereo Panning and Fading

The final part investigates spatial audio effects using two audio recordings.

The objective was to create a stereo signal in which one audio track gradually fades out while another fades in.

### Fade-Out Effect

A decreasing gain envelope was applied to the first audio signal.

$$
y_1[n]=g_1[n]x_1[n]
$$

where `g_1[n]` gradually decreases from 1 to 0.

### Fade-In Effect

An increasing gain envelope was applied to the second audio signal.

$$
y_2[n]=g_2[n]x_2[n]
$$

where `g_2[n]` gradually increases from 0 to 1.

### Stereo Signal Construction

The two processed signals were combined into separate audio channels:

$$
Stereo[n]=
\begin{bmatrix}
y_1[n] & y_2[n]
\end{bmatrix}
$$

The final stereo recording demonstrates the combined effects of channel separation, fading, and audio mixing.

---

## Tools and Technologies

- MATLAB
- Symbolic Math Toolbox
- Signal Processing Toolbox
- Digital Signal Processing
- Z-Transform
- Laplace Transform
- Pole-Zero Analysis
- Digital Filtering
- Audio Signal Processing

## Learning Outcomes

This project provided practical experience in both theoretical and applied signal processing.

The main learning outcomes include:

1. Understanding how pole locations influence system stability.
2. Analyzing discrete-time LTI systems using the Z-transform.
3. Calculating impulse responses using analytical and numerical methods.
4. Applying Laplace transforms to continuous-time systems.
5. Solving difference and differential equations.
6. Processing digital audio signals in MATLAB.
7. Implementing echo and filtering effects.
8. Generating and analyzing different noise types.
9. Creating stereo panning and fading effects.

## Applications

The concepts explored in this project are relevant to:

- Digital Signal Processing
- Audio Engineering
- Communication Systems
- Digital Filter Design
- Control Systems
- System Modeling and Simulation

## Author

**Parnia Parhizi**

Electrical Engineering Undergraduate  
Sharif University of Technology

Signals and Systems — Spring 2025
