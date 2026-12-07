EXPERIMENT 9 Simulink Model for Physiological Systems

AIM

To create and simulate a simple closed-loop physiological system using Simulink.

INPUT

No external dataset is required. Inputs are the reference step, controller gain, transfer function, solver and simulation time.

INPUT FILE / PARAMETERS

File name/model: sample_ct.dcm

THEORY / PRINCIPLE

Simulink represents dynamic systems as connected blocks. The model contains a reference input, error summation, proportional controller, physiological plant, sensor feedback and Scope.

PROCESSING FLOWCHART

<img width="1063" height="322" alt="image" src="https://github.com/user-attachments/assets/64b90ede-0cca-4bc3-bcf0-ed4d6aad6d17" />

PROCEDURE 
Open or create the Simulink model. 
Add Step, Sum, Gain, Transfer Function, Scope and feedback blocks. 
Connect the forward and feedback paths.
Set the solver and stop time. 
Run the simulation. 
Inspect the Scope waveform.
Record response characteristics and attach the block diagram. 

## OUTPUT

FIGURE 1: Biomedical Physiological Feedback-Simulink

<img width="1227" height="685" alt="image" src="https://github.com/user-attachments/assets/c52dafb8-8ee9-4a00-9a4e-0fa79fc698d1" />

RESULT

The experiment was performed successfully using MATLAB. The input was processed according to the stated method and the expected biomedical output was obtained.
