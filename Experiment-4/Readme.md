EXPERIMENT 4: DICOM Image Analysis

AIM

To read, visualize and quantitatively analyse a DICOM medical image using MATLAB.

INPUT

A de-identified DICOM file such as sample_ct.dcm. Patient identifiers must not be copied into the report.

INPUT FILE / PARAMETERS
File name / model:
Variable(s):

THEORY / PRINCIPLE
DICOM stores image pixels together with acquisition and technical metadata. dicominfo reads the header and dicomread reads the image. For CT, rescale slope and intercept may be used to obtain physical CT values.

PROCESSING FLOWCHART
<img width="1062" height="327" alt="image" src="https://github.com/user-attachments/assets/e36eba41-e761-423d-ba5d-f80f59bfb76b" />

PROCEDURE
Read DICOM metadata.
Display selected technical metadata.
Read the pixel array.
Display original and normalized images.
If applicable, convert CT values using rescale slope/intercept.
Apply an illustrative window.
Draw an ROI and calculate mean, standard deviation, minimum and maximum.

OUTPUT

FIGURE 1: Original Synthetic CT-Like Image

<img width="345" height="274" alt="image" src="https://github.com/user-attachments/assets/49e75181-c1ff-43fb-ab3f-623067a8899b" />

FIGURE 2: Windowed Image

<img width="341" height="275" alt="image" src="https://github.com/user-attachments/assets/ebe61823-e83f-4a5d-809e-d23af283b81b" />

FIGURE 3: Selected Region of Intrest

<img width="345" height="274" alt="image" src="https://github.com/user-attachments/assets/5fae5214-934d-4335-9bd5-47bd4024230d" />

FIGURE 4: Intensity Distribution Within ROI

<img width="372" height="300" alt="image" src="https://github.com/user-attachments/assets/7b6a2c96-1667-42f6-8a74-9983948401da" />

RESULT
The experiment was performed successfully using MATLAB. The input was processed according to the stated method and the expected biomedical output was obtained.
