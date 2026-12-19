# Aman Sheikh: literature survey

Group G03, AMIRA - AI-Powered Autonomous Human-Interactive Robot for Smart Assistance.
Topic: autonomous navigation, obstacle-detection sensors, and on-device language models.

## Paper 1
- Title: Autonomous Navigation and Collision Avoidance for Mobile Robots: Classification and Review
- Authors, year: M. V. L. de Carvalho, R. Simoni, L. Yoshioka, 2024
- Source and link: arXiv preprint 2410.07297, https://arxiv.org/abs/2410.07297
- Problem it solves: Autonomous mobile robots use many different methods and technologies, and it is hard to see how they fit together for collision-free movement.
- Method or idea: The authors propose a new classification of autonomous mobile robots into three phases and five steps, centered on collision-free navigation.
- Main finding: For each phase they review the common methods and established technologies and link hardware and software choices to autonomous navigation.
- What AMIRA can use: A clear frame for describing AMIRA's navigation and safety layer (sense, decide, move) in the project report.
- Limitation or difference: It is a review, so it gives no ready design. AMIRA uses simple ultrasonic and time-of-flight stopping rules rather than full path planning.

## Paper 2
- Title: A Comprehensive Review on Autonomous Navigation
- Authors, year: S. Nahavandi, R. Alizadehsani, D. Nahavandi, S. Mohamed, N. Mohajer, M. Rokonuzzaman, I. Hossain, 2022
- Source and link: arXiv preprint 2212.12808, https://arxiv.org/abs/2212.12808
- Problem it solves: Navigation research is spread across sensors, planning, simulation and mapping, with no single overview.
- Method or idea: A survey of autonomous mobile robots covering sensors, robot platforms, simulation tools, path planning and following, sensor fusion, obstacle avoidance, and SLAM.
- Main finding: The authors argue that deep learning has changed the field and point out gaps for future research.
- What AMIRA can use: Background for sensor fusion (combining AMIRA's ultrasonic, VL53L0X and MPU6050 readings) and for the obstacle-avoidance section of the report.
- Limitation or difference: It covers large platforms and SLAM. AMIRA is a small indoor rover without a map.

## Paper 3
- Title: A Review on Sensor Technologies and Control Methods for Mobile Robot with Obstacle Detection System
- Authors, year: Ang Jia He and Thu Soe Min (check the order of names in the PDF), 2024
- Source and link: International Journal on Robotics, Automation and Sciences, vol. 6, no. 1, pp. 78-85, DOI 10.33093/ijoras.2024.6.1.11, https://doi.org/10.33093/ijoras.2024.6.1.11
- Problem it solves: A robot must sense objects in its path and stop or steer in time, and the right sensor is not obvious.
- Method or idea: The review explains obstacle detection and compares the strengths and weaknesses of lidar, radar, ultrasonic, infrared, computer vision, sensor fusion and sensor arrays, with a focus on car-like robots.
- Main finding: It also compares control methods such as hand gestures, voice, infrared remote, Bluetooth and Wi-Fi.
- What AMIRA can use: Support for choosing low-cost ultrasonic and time-of-flight sensors, and for comparing AMIRA's voice control with other control methods.
- Limitation or difference: It is a review of car-like robots. AMIRA adds a language model and a conversation layer on top of basic obstacle detection.

## Paper 4
- Title: On-Device Language Models: A Comprehensive Review
- Authors, year: J. Xu, Z. Li, W. Chen, Q. Wang, X. Gao, Q. Cai, Z. Ling, 2024
- Source and link: arXiv preprint 2409.00088, https://arxiv.org/abs/2409.00088
- Problem it solves: Large language models need a lot of memory and computing power, which small devices do not have.
- Method or idea: The review covers efficient model designs, compression methods (quantization, pruning, distillation), hardware acceleration, edge-cloud collaboration and personalization.
- Main finding: It proposes research directions for running language models on resource-limited devices.
- What AMIRA can use: A basis for the choice of a small quantized local model on the Radxa board, with cloud services as a faster option when online.
- Limitation or difference: It is a general review. AMIRA's actual speed and accuracy must be measured on its own board.

