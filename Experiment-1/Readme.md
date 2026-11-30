EXPERIMENT 1: ECG Noise Removal and QRS Detection

AIM:

To remove noise from an ECG signal and detect QRS complexes using MATLAB.

INPUT FILE/PARAMETERS:
File name/model:ecg_sample.mat

THEORY/PRINCIPLE:
ECG contains characteristic P, QRS and T waves and may be contaminated by baseline wander, power line interference and high-frequency noise. A band-pass filter is used to emphasize QRS energy.Differentiation, squaring and moving-window integration further enhance the QRS complexes before peak detection.

PROCESSING FLOWCHART:
<img width="1082" height="262" alt="image" src="https://github.com/user-attachments/assets/f89bac3a-76cd-48ee-b3c3-49f785d50c24" />

PROCEDURE
Load the ECG and inspect its duration and amplitude.
Remove the DC component.
Design and apply a 5–15 Hz Butterworth band-pass filter
Differentiate and square the filtered ECG.
Apply a 150 ms moving-window integration.
Detect QRS candidates using minimum height and minimum distance.
Calculate RR intervals and estimated heart rate.
OBSERVATIONS:
Sampling frequency = 360Hz
Signal Duration =10.00 seconds
Detected QRS Complexes = 12
Estimated heart rate/ mean RR interval= 75.19 bpm
OUTPUT:
FIGURE 1 - RAW ECG
<img width="765" height="633" alt="image" src="https://github.com/user-attachments/assets/4f36810c-7134-4ab3-b34f-53d904429490" />

FIGURE 2 - ECG AFTER BASELINE CORRECTION AND SMOOTHING
<img width="765" height="633" alt="image" src="https://github.com/user-attachments/assets/6bf435cb-c543-4efe-9f31-4b359ae7b784" />

FIGURE 3- MOVING WINDOW INTEGRATED ECG
<img width="741" height="634" alt="image" src="https://github.com/user-attachments/assets/6215f945-dd9c-4a0a-b7ce-27f233c8990d" />

FIGURE 4- FILTERD ECG WITH DETECTED QRS CANDIDATES
<img width="765" height="633" alt="image" src="https://github.com/user-attachments/assets/25f92670-ef5e-4c50-af84-438c2d5d65bb" />

RESULT:
The experiment was performed successfully using MATLAB. The input was processed according to the stated method and the expected biomedical output was obtained.
