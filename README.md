<h1 align="center">PalmPass</h1>

<p align="center">
  <b>Know who is in the exam hall, and who has stepped out.</b><br />
  The mobile app of a contactless palm recognition system for university exams.
</p>

<p align="center">
  <img alt="Expo: SDK 54" src="https://img.shields.io/badge/Expo-SDK%2054-000020?style=flat-square&logo=expo&logoColor=white" />
  <img alt="TypeScript: 5.9" src="https://img.shields.io/badge/TypeScript-5.9-3178c6?style=flat-square&logo=typescript&logoColor=white" />
  <img alt="Firebase: Auth + Firestore" src="https://img.shields.io/badge/Firebase-Auth%20+%20Firestore-dd2c00?style=flat-square&logo=firebase&logoColor=white" />
  <img alt="status: student project" src="https://img.shields.io/badge/status-student%20project-b45309?style=flat-square" />
</p>

<p align="center">
  <a href="#screenshots">Screenshots</a> ·
  <a href="#features">Features</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#getting-started">Getting started</a> ·
  <a href="#credits">Credits</a>
</p>

Paper attendance and handwritten bathroom logs are slow, and they make it easy to sit an exam for someone else. PalmPass identifies students by their palm and shows lecturers the state of the hall as it changes.

> [!NOTE]
> This repository holds the mobile app only. The palm scanner and recognition code are not included.

## Screenshots

<table align="center">
  <tr>
    <td align="center" width="50%"><img alt="Login screen with the Lecturer role selected" src="docs/screenshots/login-lecturer.png" width="280" /></td>
    <td align="center" width="50%"><img alt="Login screen with the Student role selected" src="docs/screenshots/login-student.png" width="280" /></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Lecturer login</b></sub></td>
    <td align="center"><sub><b>Student login</b></sub></td>
  </tr>
</table>

## Features

|  | Feature |  |
| :--: | :-- | :-- |
| 🪑 | **Seat monitoring** | Lecturers see each seat live and can correct a student's status by hand. |
| 🚻 | **Bathroom log** | Shows which students are out of the hall and when they left. |
| 📋 | **Exam list** | Lecturers pick an exam to monitor. Students see the exams they are registered for. |
| 🔐 | **Two roles** | Lecturers and students have separate accounts and screens. |

## How it works

```mermaid
flowchart LR
    Scanner["Palm scanner (not in this repo)"] --> DB[(Firestore)]
    DB -- live updates --> Lecturer[Lecturer screens]
    Lecturer -- manual correction --> DB
    DB --> Student[Student screens]
```

The app reads five Firestore collections: `STUDENT`, `LECTURER`, `EXAM`, `ATTENDANCE` and `BATHROOM_LOG`.

**Built with** Expo SDK 54, React Native 0.81, Expo Router, TypeScript, NativeWind and Firebase.

## Getting started

You need [Node.js](https://nodejs.org/) and a [Firebase](https://firebase.google.com/) project with email/password sign-in and Firestore turned on.

```bash
git clone https://github.com/jaymzgit/PalmPass-AIoT.git
cd PalmPass-AIoT
npm install
npx expo start
```

Put your own Firebase settings in `src/firebase.ts` and `google-services.json`. In the Expo terminal, press `a` for Android or `w` for the web version.

## Project structure

```
app/(auth)/       Login and profile setup
app/(lecturer)/   Exams, seat monitoring, bathroom log
app/(student)/    Registered exams
services/api.ts   Firestore reads and live listeners
src/firebase.ts   Firebase setup
```

## Credits

Built by [jaymzgit](https://github.com/jaymzgit), [Luiqizhe](https://github.com/Luiqizhe) and [MuizCode-ops](https://github.com/MuizCode-ops).
