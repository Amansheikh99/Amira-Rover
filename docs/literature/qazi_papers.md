# Qazi Inshaal: literature survey

Group G03, AMIRA - AI-Powered Autonomous Human-Interactive Robot for Smart Assistance.
Topic: vision models that run on small boards.

## Paper 1
- Title: MobileNetV2: Inverted Residuals and Linear Bottlenecks
- Authors, year: M. Sandler, A. Howard, M. Zhu, A. Zhmoginov, L.-C. Chen, 2018
- Source and link: CVPR 2018; arXiv:1801.04381, https://arxiv.org/abs/1801.04381
- Problem it solves: Vision networks are usually too large and slow for phones and small boards.
- Method or idea: The paper presents a mobile network that uses inverted residual blocks with thin bottlenecks and light depthwise convolutions, and removes non-linearities in the narrow layers.
- Main finding: The design also extends to object detection (SSDLite) and semantic segmentation (Mobile DeepLabv3).
- What AMIRA can use: It is the standard reference for light networks that can run on a small board like the Radxa with the IMX219 camera.
- Limitation or difference: The paper's speed numbers are for phones. AMIRA's frame rate must be measured on its own board.

## Paper 2
- Title: BlazeFace: Sub-millisecond Neural Face Detection on Mobile GPUs
- Authors, year: V. Bazarevsky, Y. Kartynnik, A. Vakunov, K. Raveendran, M. Grundmann, 2019
- Source and link: arXiv:1907.05047, https://arxiv.org/abs/1907.05047
- Problem it solves: Face detection must be very fast to be a first step for other models.
- Method or idea: BlazeFace is a lightweight face detector built for fast inference on mobile GPUs.
- Main finding: It reaches hundreds to over a thousand frames per second on flagship phones, and is meant to supply face regions to later models such as keypoints, expressions and segmentation.
- What AMIRA can use: It shows how AMIRA can find a face first and then greet the person or track them.
- Limitation or difference: It is designed for mobile GPUs, and AMIRA's Radxa board is different, so speed must be tested.

## Paper 3
- Title: EdgeYOLO: An Edge-Real-Time Object Detector
- Authors, year: S. Liu, J. Zha, J. Sun, Z. Li, G. Wang, 2023
- Source and link: arXiv:2302.07483, https://arxiv.org/abs/2302.07483
- Problem it solves: Object detectors need to run in real time on edge hardware, not only on big servers.
- Method or idea: EdgeYOLO is a lightweight, anchor-free detector built on the YOLO framework for edge devices.
- Main finding: It reports 50.6% AP50:95 and 69.8% AP50 on MS COCO 2017, 26.4% AP50:95 and 44.8% AP50 on VisDrone2019-DET, and at least 30 FPS on an Nvidia Jetson AGX Xavier.
- What AMIRA can use: It is a reference for real-time detection of simple objects by AMIRA's camera.
- Limitation or difference: The Jetson AGX Xavier is much stronger than the Radxa, so AMIRA will run slower and may need a smaller model.
