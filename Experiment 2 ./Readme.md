EXPERIMENT 2: EEG Frequency Band Analysis

AIM:
To analyse EEG frequency content and calculate the power in standard EEG bands.

INPUT:
One EEG channel and its sampling frequency. Example: eeg_sample.mat containing eeg and fs = 256 Hz.

INPUT FILE/PARAMETERS:
File name/model:eeg_sample.mat

THEORY/PRINCIPLE:
EEG can be analysed in the frequency domain using power spectral density. The spectrum is divided into delta, theta, alpha, beta and gamma teaching bands, and numerical integration of PSD estimates the power in each band.

PROCESSING FLOWCHART:
<img width="1182" height="272" alt="image" src="https://github.com/user-attachments/assets/6b68e1c1-4c37-4a6d-945b-bf32847d4255" />

PROCEDURE:
Load the EEG signal and its sampling frequency.
Remove the trend from the EEG signal.
Estimate the Power Spectral Density (PSD) using Welch's method.
Define the five standard EEG frequency bands. Define the five frequency bands.
Calculate the power in each band by integrating the PSD.
Plot the absolute and relative power of each frequency band.
Identify the dominant EEG frequency band.
OBSERVATIONS:
Input file = eeg_sample.mat
Sampling frequency = 256.00 Hz
Signal duration = 30.00 seconds
Number of samples = 7680
PSD segments averaged = 14
OUTPUT:
FIGURE 1 - RAW EEG SIGNAL
<img width="771" height="633" alt="image" src="https://github.com/user-attachments/assets/30064a7e-992e-43df-a910-fc423c070608" />
EXP2_FIG1
FIGURE 2 - DETENDED EEG
<img width="771" height="633" alt="image" src="https://github.com/user-attachments/assets/2691618e-87d3-45b6-8e63-1ec0823931c2" />
FIGURE 3 - EEG POWER SPECTRAL DENSITY
<img width="776" height="633" alt="image" src="https://github.com/user-attachments/assets/abbe3c70-68a1-471f-abb0-2ee9bdc14a0b" />
FIGURE 4 - ABSOLUTE EEG BAND POWER
<img width="766" height="633" alt="image" src="https://github.com/user-attachments/assets/e6648f28-41c5-44b8-aa82-93496825a95d" />
FIGURE 5 - RELATIVE EEG BAND POWER
<img width="743" height="633" alt="image" src="https://github.com/user-attachments/assets/dfd9dbad-2f4b-4dc6-80e7-b9b5eebef4ed" />
RESULT:
The experiment was successfully performed using MATLAB to analyse EEG frequency bands, calculate their absolute and relative power, and identify the dominant frequency band.
