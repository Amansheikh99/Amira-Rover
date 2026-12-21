# Yash P Pachare: literature survey

Group G03, AMIRA - AI-Powered Autonomous Human-Interactive Robot for Smart Assistance.
Topic: robot faces, emotion and touch in human-robot interaction.

## Paper 1
- Title: Facial emotion expressions in human-robot interaction: A survey
- Authors, year: N. Rawal, R. M. Stock-Homburg, 2021 (revised 2022)
- Source and link: arXiv:2103.07169, https://arxiv.org/abs/2103.07169
- Problem it solves: It is not clear how well robots recognize and show facial emotion.
- Method or idea: A survey of how robots and computer systems recognize human facial expressions, on datasets and in real time, and how robots generate facial expressions, by hand-coding or by learning.
- Main finding: Recognition is very accurate on datasets but weaker in real time, and most robots show basic expressions but few produce them automatically.
- What AMIRA can use: It guides the design of AMIRA's face on the 7-inch screen, starting with a few basic expressions.
- Limitation or difference: It is a survey, so it gives no ready design for a small display.

## Paper 2
- Title: Emotion Recognition for Human-Robot Interaction: Recent Advances and Future Perspectives
- Authors, year: M. Spezialetti, G. Placidi, S. Rossi, 2020
- Source and link: Frontiers in Robotics and AI, vol. 7, article 532279, DOI 10.3389/frobt.2020.532279, https://doi.org/10.3389/frobt.2020.532279
- Problem it solves: Robots need to recognize human emotion during real interaction, not only in the lab.
- Method or idea: A review of methods for recognizing emotion on physical robots from facial expressions, body movement, voice, brain activity and physiological signals, with emotional models.
- Main finding: The authors find a need for datasets collected in real human-robot settings, and give their views on future directions.
- What AMIRA can use: Background for making AMIRA react to people, for example by voice or face.
- Limitation or difference: Many methods in it need special sensors that AMIRA does not have.

## Paper 3
- Title: Endowing a NAO Robot With Practical Social-Touch Perception
- Authors, year: R. B. Burns, H. Lee, H. Seifi, R. Faulkner, K. J. Kuchenbecker, 2022
- Source and link: Frontiers in Robotics and AI, DOI 10.3389/frobt.2022.840335, https://doi.org/10.3389/frobt.2022.840335
- Problem it solves: Social robots need to feel touch, but building a new robot with touch sensing is costly.
- Method or idea: The authors add a low-cost, soft fabric-and-foam touch sensor to four segments of a NAO robot's left arm.
- Main finding: A random forest classifier identified touch gesture and force intensity from 15 adults with about 74% accuracy, and participants found the sensor-equipped arm more pleasant and liked the robot more after touching it.
- What AMIRA can use: Compare it with AMIRA's single TTP223 touch sensor and consider using tap patterns (single or double tap) as simple gestures.
- Limitation or difference: It uses a robot arm and several sensors. AMIRA has one touch sensor, so it can only tell simple taps.
