<h1 align="center">PalmPass</h1>

<p align="center">
  <b>Know who is in the exam hall, and who has stepped out.</b><br />
  A contactless palm vein scanner and mobile app for university exams.
</p>

<p align="center">
  <img alt="Expo: SDK 54" src="https://img.shields.io/badge/Expo-SDK%2054-000020?style=flat-square&logo=expo&logoColor=white" />
  <img alt="TypeScript: 5.9" src="https://img.shields.io/badge/TypeScript-5.9-3178c6?style=flat-square&logo=typescript&logoColor=white" />
  <img alt="Firebase: Auth + Firestore" src="https://img.shields.io/badge/Firebase-Auth%20+%20Firestore-dd2c00?style=flat-square&logo=firebase&logoColor=white" />
  <img alt="Hardware: ESP32" src="https://img.shields.io/badge/Hardware-ESP32-e7352c?style=flat-square&logo=espressif&logoColor=white" />
  <img alt="status: student project" src="https://img.shields.io/badge/status-student%20project-b45309?style=flat-square" />
</p>

<p align="center">
  <a href="#screenshots">Screenshots</a> ·
  <a href="#features">Features</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#run-the-app">Run the app</a> ·
  <a href="#set-up-the-scanner">Set up the scanner</a> ·
  <a href="#credits">Credits</a>
</p>

Paper attendance and handwritten bathroom logs are slow, and they make it easy to sit an exam for someone else. PalmPass identifies students by the vein pattern in their palm and shows lecturers the state of the hall as it changes.

## Screenshots

<table align="center">
  <tr>
    <td align="center" width="50%"><img alt="Login screen with email and password fields" src="docs/screenshots/login.png" width="280" /></td>
    <td align="center" width="50%"><img alt="Student sign-up screen with name, matric number, faculty and program" src="docs/screenshots/sign-up.png" width="280" /></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Login</b></sub></td>
    <td align="center"><sub><b>Student sign-up</b></sub></td>
  </tr>
</table>

## Features

|  | Feature |  |
| :--: | :-- | :-- |
| ✋ | **Palm scan** | Students register one palm sample, then scan to mark attendance or to leave and re-enter the hall. |
| 🪑 | **Seat monitoring** | Lecturers see each seat live and can correct a student's status by hand. |
| 🚻 | **Bathroom log** | Shows who is out of the hall with a running timer, and alerts the lecturer after 6 minutes. |
| 🗂️ | **Exam setup** | Admins create exams and assign lecturers, students and table numbers. |
| 📋 | **Exam list** | Lecturers see the exams they invigilate. Students see their own exams and table numbers. |

## How it works

```mermaid
flowchart LR
    Cam[ESP32-CAM] -- palm image over Wi-Fi --> PC[Python scanner program]
    PC -- serial --> LCD["ESP32 with LCD and IR light"]
    PC -- attendance and bathroom log --> DB[(Firestore)]
    DB <-- live updates --> App["Mobile app: admin, lecturer, student"]
```

The Python program finds the hand with MediaPipe, brings out the veins with OpenCV and turns them into a feature vector. It compares that with the saved vectors by cosine similarity and accepts a match of 0.70 or higher. Palm samples stay on the scanner computer. Firestore holds only student, exam and attendance records.

**Built with** Expo SDK 54, React Native 0.81, Expo Router, TypeScript, NativeWind, Firebase, Python, OpenCV, MediaPipe and Arduino.

## Run the app

You need [Node.js](https://nodejs.org/) and a [Firebase](https://firebase.google.com/) project with email/password sign-in and Firestore turned on.

```bash
git clone https://github.com/jaymzgit/PalmPass-AIoT.git
cd PalmPass-AIoT
npm install
npx expo start
```

Put your own Firebase settings in `src/firebase.ts` and `google-services.json`. In the Expo terminal, press `a` for Android or `w` for the web version.

## Set up the scanner

You need an AI Thinker ESP32-CAM, a second ESP32 board with a 16x2 I2C LCD and an IR light, and a computer with Python.

1. Copy `hardware/libraries/LiquidCrystal_I2C` into your Arduino `libraries` folder.
2. In `hardware/CameraWebServer/CameraWebServer.ino`, enter your Wi-Fi name and password. Upload it to the ESP32-CAM and note the IP address in the Serial Monitor.
3. Upload `hardware/PalmVeinSystem/PalmVeinSystem.ino` to the second board. It uses pins 20 and 21 for the LCD and pin 45 for the IR light.
4. In `hardware/palm_pass_processing_v2.py`, set `ESP_IP`, `SERIAL_PORT` and `FIREBASE_CRED_PATH`. The last one is the path to your Firebase service account key.
5. Install the packages and start the program:

```bash
cd hardware
pip install opencv-python mediapipe scikit-image numpy pillow requests pyserial firebase-admin absl-py
python palm_pass_processing_v2.py
```

> [!WARNING]
> Palm samples are biometric data. The program saves them in `vein_database_hybrid/`, which git ignores. Never commit that folder, your service account key or your Wi-Fi password.

## Project structure

```
app/(auth)/                 Login, sign-up and profile setup
app/(bpa)/                  Admin: exams, lecturers and seat assignment
app/(lecturer)/             Exams, seat monitoring, bathroom log
app/(student)/              Registered exams
services/api.ts             Firestore reads and live listeners
src/firebase.ts             Firebase setup
hardware/CameraWebServer/   ESP32-CAM code
hardware/PalmVeinSystem/    LCD and IR light code
hardware/palm_pass_processing_v2.py   Palm recognition program
```

## Credits

Built by [jaymzgit](https://github.com/jaymzgit), [Luiqizhe](https://github.com/Luiqizhe) and [MuizCode-ops](https://github.com/MuizCode-ops).
