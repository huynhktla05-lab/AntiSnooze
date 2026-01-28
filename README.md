AntiSnooze  🚙💤
Real-Time Drowsiness Detection System for Driver Safety
[![Android](https://img.shields.io/badge/Platform-Android-green.svg)](https://developer.android.com)
[![Kotlin](https://img.shields.io/badge/Language-Kotlin-blue.svg)](https://kotlinlang.org)
[![ML Kit](https://img.shields.io/badge/ML-Google%20ML%20Kit-orange.svg)](https://developers.google.com/ml-kit)
[![CameraX](https://img.shields.io/badge/Camera-CameraX-lightblue.svg)](https://developer.android.com/training/camerax)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

📱 Overview

AntiSnooze is an advanced Android application that uses computer vision and machine learning to detect driver drowsiness in real-time. The system monitors the driver's eyes using the front camera and triggers alerts when signs of fatigue are detected, helping prevent accidents caused by drowsy driving.

🎯 Key Features

🔍 Real-time Face Detection – Uses Google ML Kit for accurate face tracking

👁️ Eye Monitoring – Advanced Eye Aspect Ratio (EAR) calculation

🚨 Multi-level Alerts – Progressive warning system (Normal → Warning → Critical)

🔊 Custom Audio Alerts – Multiple sound options with preview functionality

📱 Responsive Design – Optimized for all screen sizes and orientations

📊 Live Metrics Display – Real-time EAR values and drowsiness levels

🧪 Test Mode – Built-in testing functionality for alert system

🎨 Modern Material Design – Clean, adaptive UI with dark mode support

🧠 How It Works
Detection Algorithm

The drowsiness detection is based on the Eye Aspect Ratio (EAR) algorithm:

EAR = (|p2-p6| + |p3-p5|) / (2 * |p1-p4|)


Where p1–p6 are the eye landmark coordinates.

Alert Thresholds
State	EAR Threshold	Consecutive Frames	Action
Normal	EAR ≥ 0.25	–	👁️ Monitoring
Warning	EAR < 0.25	3–4 frames	⚠️ Light vibration
Critical	EAR < 0.25	5+ frames	🚨 Loud alarm + strong vibration
🛠️ Technical Stack
Core Technologies

Android SDK 36 – Target Android 14+

Kotlin – Modern Android development

CameraX – Camera lifecycle management

Google ML Kit – Face detection & landmarks

Material Design 3 – Modern UI components

ConstraintLayout – Responsive layout system

Architecture

MVVM Pattern

Real-time Frame Processing

Lifecycle-aware Components

Adaptive Responsive UI

📦 Installation
Prerequisites

Android Studio – Arctic Fox (2020.3.1) or later

Android Device – API 21+ with front camera

Permissions – Camera, Microphone, Vibration, Overlay

Quick Start
git clone https://github.com/huynhktla05-lab/AntiSnooze.git
cd AntiSnooze


Open project bằng Android Studio → Run ▶️

🎮 Usage

Launch the app & grant permissions

Position your face in camera view

Tap Start Detection

App continues monitoring in background

Audio Customization

Tap CHỌN ÂM THANH

Preview before selecting

Add custom sounds in res/raw/

Test Mode

Long press toggle button to trigger test alert

🔧 Configuration
// DrowsinessDetector.kt
private const val EAR_THRESHOLD = 0.15f
private const val CONSECUTIVE_FRAMES = 8

// AlertManager.kt
private const val MIN_ALERT_INTERVAL = 1000L

📊 Project Structure
AntiSnooze/
├── app/
│   ├── src/main/java/com/intelligenttraffic/antisnooze/
│   ├── src/main/res/
├── gradle/
├── .gitignore
├── README.md
└── settings.gradle.kts

🚀 Roadmap
✅ Implemented

Real-time face & eye detection

EAR-based drowsiness algorithm

Multi-level alert system

Responsive UI (phone & tablet)

🔄 Planned

Yawn detection

Head pose estimation

GPS-based alerts

Edge AI optimization

🤝 Contributing

Fork repo

Create branch (feature/YourFeature)

Commit & push

Open Pull Request

📄 License

MIT License – see LICENSE

👥 Authors

huynhktla05-lab – Initial development
👉 https://github.com/huynhktla05-lab

📞 Support

🐛 Issues: https://github.com/huynhktla05-lab/AntiSnooze/issues

💬 Discussions: https://github.com/huynhktla05-lab/AntiSnooze/discussions

⚠️ Disclaimer

AntiSnooze is an assistance tool only. Always prioritize safe driving and proper rest.

<div align="center">

🚙 AntiSnooze – Stay Awake, Stay Alive  🚙

⭐ Star this project

</div>
