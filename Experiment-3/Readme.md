EXPERIMENT 3: Tumor Segmentation Using Thresholding and Region Growing

AIM:
To segment a tumor-like region from a medical image using thresholding and region growing.

INPUT:
A de-identified teaching medical image such as tumor_sample.png. It may be grayscale or RGB

INPUT FILE/PARAMETERS:
File name/model: tumor_sample.png

THEORY/PRINCIPLE:
Thresholding separates pixels by intensity. Region growing begins from a seed pixel and adds neighbouring pixels whose intensity is sufficiently similar. The two methods illustrate different approaches to image segmentation.

PROCESSING FLOWCHART:
<img width="1051" height="267" alt="image" src="https://github.com/user-attachments/assets/62f02b1e-39ce-4540-b165-873394a238f8" />

PROCEDURE:
Read the image.
Convert the image to grayscale and normalize its intensity.
Apply smoothing to reduce noise.
Perform global thresholding followed by morphological operations to remove unwanted regions.
Select a seed point for region growing.
Perform four-connected region growing to segment the target region.
Display the threshold-based mask, region-growing mask and boundary overlay.
Calculate and compare the segmented areas.
OBSERVATION:
Input file = tumor_sample.mat
Image dimensions = 256 x 256 pixels
Threshold value = 0.62
Region-growing threshold = 0.62
Seed point = (165, 110)
OUTPUT:
FIGURE 1 - ORIGINAL IMAGE
<img width="700" height="623" alt="image" src="https://github.com/user-attachments/assets/5dafb6cb-3fcc-4c97-af15-313c964471e3" />

FIGURE 2 - THRESHOLD SEGMENTATION
<img width="698" height="618" alt="image" src="https://github.com/user-attachments/assets/97f37613-f18c-4c9b-907e-865ed181231e" />

FIGURE 3 - REGION GROWING
<img width="700" height="623" alt="image" src="https://github.com/user-attachments/assets/03101892-29ec-4191-ae7f-e9ca2b337b81" />

FIGURE 4 - SEGMENTATION COMPARISON
<img width="692" height="473" alt="image" src="https://github.com/user-attachments/assets/00fa1a21-6111-4f6b-9f3b-91c4349c4837" />

FIGURE 5 - SEGMENTATION OVERLAY
<img width="700" height="623" alt="image" src="https://github.com/user-attachments/assets/57020149-3759-4dc8-a7af-3a1122c2709b" />

RESULT:
The experiment was performed successfully using MATLAB. The input was processed according to the stated method and the expected biomedical output was obtained.

FINAL VALUE:
Thresholding segmented area = 1139 pixels
Region-growing segmented area = 1121 pixels
