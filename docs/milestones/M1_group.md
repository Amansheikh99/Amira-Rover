# Milestone 1: Project Selection and Problem Definition (Group G03)

Project: AMIRA - AI-Powered Autonomous Human-Interactive Robot for Smart Assistance
Group: G03. Guide: Shri R.H. Rathod. Milestone window: 15 Dec 2026 to 23 Dec 2026.
Team: Shaikh Aman Javed (56, leader), Shivansh Tandekar (8), Yash P Pachare (12), Qazi Inshaal (55).

## 1. Real-world problem
Students and families need a helper at home or in a classroom that they can simply talk to: set a study timer, quiz them, remind them, answer a question, or tell them if the room has gas or movement. Existing smart speakers and robots are expensive, depend on the internet and cloud, do not move or sense the room, and give no hardware-level safety. In a place with weak internet, such as many homes and labs, they stop working.

## 2. Three project ideas we brainstormed
| # | Idea | Cost | Practical in Dec to Mar | Skills used | Demo value |
|---|------|------|--------------------------|-------------|------------|
| 1 | AMIRA: voice robot that talks, moves, senses and sees (works mostly offline) | Medium (about the parts we own) | Yes, split into 4 modules | Embedded, AI, IoT, web, vision | Very high |
| 2 | Face-recognition attendance system | Low | Yes | Vision, database | Medium |
| 3 | IoT room-safety monitor (gas, movement, temperature alerts) | Low | Yes | Sensors, IoT | Medium |

## 3. Idea chosen and why
Idea 1, AMIRA, was chosen with our guide Shri R.H. Rathod. It is the most practical for our team because ideas 2 and 3 become parts of it (face recognition = vision module, gas and movement alerts = sensor module), so the work splits cleanly across four members and each part can be tested on its own.
Date discussed with guide: ____ Dec 2026 (the team leader fills the real date before submitting).

## 4. Problem description (3 to 4 lines)
Students and house members have no affordable assistant that understands speech, answers without needing the internet, moves safely, and watches the room. Commercial products cost a lot, send voice to the cloud and cannot sense or move. We will build AMIRA, a low-cost voice robot on a Radxa Cubie A7A board with an ESP32-S3, that listens, answers, moves on command, senses its surroundings and stops safely by itself.

## 5. Goals
1. Understand spoken commands after the wake word "Hey Amira" in English (basic Hindi commands as text) and answer by voice, using offline models when there is no internet.
2. Move forward, back and turn by a requested distance or angle, and stop for obstacles, edges and tilt using safety logic that runs on the ESP32, independent of the AI.
3. Read ultrasonic, motion (PIR), gas, temperature, distance and tilt sensors and warn the user.
4. Recognise known faces with a camera and greet them.
5. Help students and families with timers, quizzes, reminders, lists and remembered facts, and be controllable from a laptop dashboard.

## 6. Users, what it does, limits
- Users: students studying at home, house members, and teachers in a classroom or lab.
- What it does: talks, answers questions, runs study and home helpers, moves and turns, reports sensor readings, warns about gas or movement, greets known faces.
- Limits: needs charged battery or power and a flat indoor floor; offline AI is slower and simpler than cloud AI; noisy rooms reduce speech accuracy; Hindi is supported only for common commands; the camera module is not yet attached; it is a learning prototype, not a certified safety or security device.

## 7. Who does what
| Member | Module |
|---|---|
| Shaikh Aman Javed | Core system, motion, safety, ESP32 firmware, sensors, orchestrator, team leader |
| Shivansh Tandekar | Voice and web backend |
| Yash P Pachare | Display UI, touch, web front end, tests, 3D body |
| Qazi Inshaal | Vision and project website |
