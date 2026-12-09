# About this Project
Brain tumors presents a pressing issue for public health. Tumors develop as a result of abnormal cell division that can result in loss of neurological function and severe neurologic impairment. Accurate diagnosis, classification and segmentation will provide clinicians with the information they need to develop a treatment plan and to maximize a patient’s chance of survival. Unfortunately, MRI scans which usually manually analyzed by radiologists, take a significant amount of time and leaves room for human error.

To meet these challenges, an advanced deep learning framework has been implemented. Brain Tumor segmentation is performed using a Multi-Scale Attention U-Net with EfficientNetB4 as an encoder. This architecture utilizes compound scaling for feature extraction from three different scales (low, medium, high), and a multi-scale attention module which helps to accurately delineate complex boundaries of the tumor. The following stage involves classifying the tumor subtype with a Convolutional Neural Network (CNN) classification model into one of 3 tumor subclasses glioma, meningioma, and pituitary gland tumors. The CNN will automatically extract features and classifies three types of brain tumors. This combination of accurately defined borders combined with high accuracy due to the combination of segmentation and classification provides a comprehensive and effective means to automate brain tumor analysis.
# Brain Tumor Segmentation and Classification System Pipeline
<img width="975" height="804" alt="image" src="https://github.com/user-attachments/assets/78592a2a-8280-491e-9ac9-4ca1ffc484d2" />

# Deep Learning Segmentation Model
<img width="975" height="1012" alt="image" src="https://github.com/user-attachments/assets/a16b7c3e-7775-4a9d-86dc-d6bb2e70a724" />
<p align="center"><em>Multiscale Attention U-Net with EfficientNet B4 as encoder Architecture</em></p>
<img width="815" height="1253" alt="image" src="https://github.com/user-attachments/assets/945d263a-8222-4932-af06-bbd36b0f47b0" />
<p align="center"><em>Multiscale Attention Block</em></p>

# Deep Learning Classification Model
<img width="975" height="311" alt="image" src="https://github.com/user-attachments/assets/d8ecd2fa-9fb5-4f4b-865f-8d86ae3e0e63" />
<p align="center"><em>Classification Model</em></p>

# Sample Results
<img width="653" height="225" alt="image" src="https://github.com/user-attachments/assets/45d64fc5-0d1e-44d5-bd18-e4f48729da6f" />
<img width="673" height="233" alt="image" src="https://github.com/user-attachments/assets/059ae218-a99e-4d12-9c0c-8b05a11cf635" />
<img width="672" height="232" alt="image" src="https://github.com/user-attachments/assets/776c8550-7622-4a66-97c2-5634b7b1778a" />
<img width="669" height="231" alt="image" src="https://github.com/user-attachments/assets/8f4e73fc-c9ce-4e66-be7b-8476ea6fd6f0" />

| Metric | Score |
| :--- | :---: |
| Accuracy | 0.9951 |
| Dice Metric | 0.8307 |
| IOU Metric | 0.7223 |
| Precision Metric | 0.8712 |
| Recall Metric | 0.8069 |
<p align="left"><em>Average Evaluation Scores on entire Test set for segmentation model </em></p>
<img width="841" height="610" alt="image" src="https://github.com/user-attachments/assets/ece03a4a-1fc3-4cc8-a6cd-391cf13fa7fc" />
<p align="center"><em>Confusion Matrix </em></p>
