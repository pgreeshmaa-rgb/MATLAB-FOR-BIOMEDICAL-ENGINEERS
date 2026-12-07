EXPERIMENT 7 Blood Pressure Regulation Models

AIM

To simulate simplified negative-feedback regulation of blood pressure and study disturbance rejection.

INPUT

No external dataset is required. Inputs are reference BP, initial BP, controller gain, time constant and disturbance.

INPUT FILE / PARAMETERS

File name/model: sample_ct.dcm

THEORY / PRINCIPLE

A feedback controller compares measured pressure with a desired reference. 
The controller produces a compensatory signal. 
A temporary disturbance demonstrates how the closed loop responds and returns toward the reference.

PROCESSING FLOWCHART
<img width="1042" height="320" alt="image" src="https://github.com/user-attachments/assets/f2c32a11-b98e-4462-80ca-fae16046bec3" />

PROCEDURE
1. Set reference and initial pressure.
2. Create a temporary disturbance.
3. Calculate pressure error.
4. Generate a proportional control signal.
5. Simulate the physiological plant.
6. Plot reference and controlled pressure.
7. Compare several controller gains.

   # OUTPUT ##
FIGURE 1:
<img width="766" height="623" alt="image" src="https://github.com/user-attachments/assets/2fde0562-9ea1-4f45-b89e-f80d1abeeee0" />

FIGURE 2:
Disturbance and Feedback Control

<img width="762" height="623" alt="image" src="https://github.com/user-attachments/assets/01b2ffd1-a5a9-4e81-817e-d37d5bfac321" />

Figure 3:

<img width="766" height="623" alt="image" src="https://github.com/user-attachments/assets/08cc5a33-b214-45d0-8d16-49532857ed71" />

RESULT
The experiment was performed successfully using MATLAB. The input was processed according to the stated method and the expected biomedical output was obtained.
