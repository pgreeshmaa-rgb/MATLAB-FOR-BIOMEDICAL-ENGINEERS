EXPERIMENT-6 HEART DYNAMICS

AIM
To simulate simplified cardiac activation and pressure dynamics in MATLAB.

INPUT
No external dataset is required. Inputs are heart rate, time step, time constant, baseline pressure and peak pressure.

INPUT FILE
File name/model: sample_ct.dcm

THEORY / PRINCIPLE
A dynamic physiological system describes how a variable changes over time. A periodic cardiac activation signal is used to drive a first-order pressure response. This is a simplified educational model, not a clinical patient model.

PROCESSING FLOWCHART
<img width="1096" height="327" alt="image" src="https://github.com/user-attachments/assets/e09346e9-c019-4250-88af-b2aabe3f24c0" />

PROCEDURE
Set heart-rate and model parameters.
Generate a periodic cardiac activation signal.
Initialize pressure.
Use a first-order difference equation to simulate pressure.
Plot activation and pressure.
Compare activation at different heart rates.
Record numerical model outputs.
OUTPUT
FIGURE 1: Simplified Cardiac Activation

<img width="760" height="623" alt="image" src="https://github.com/user-attachments/assets/9809645a-9806-49b3-aea1-84ce0585b5b5" />

FIGURE 2: Simplified Heart Dynamics

<img width="755" height="623" alt="image" src="https://github.com/user-attachments/assets/a24bc79c-67af-4507-a45f-3f48b1632ae5" />

FIGURE 3: Effect of Heart Rate

<img width="760" height="623" alt="image" src="https://github.com/user-attachments/assets/f8216ff8-7a2b-4bc0-9803-b2c91fde7896" />

RESULT
The experiment was performed successfully using MATLAB. The input was processed according to the stated method and the expected biomedical output was obtained.
