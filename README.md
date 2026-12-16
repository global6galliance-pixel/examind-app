# 🧠 ExaMind – Intelligent Examination Preparation Platform

**Practice Smarter. Analyze Better. Achieve More.**

ExaMind is a web-based educational platform designed to make examination preparation more structured, analytical, and personalized.

Developed as part of **Rack IT Up 2026**, ExaMind aims to help students move beyond conventional examination practice by focusing on performance analysis, topic-wise weakness identification, mistake analysis, targeted practice, and learning progress.

With the introduction of dedicated **PYQ and Micro Quizzes pages in Version 2.0**, the platform further enhances students' examination preparation through structured question practice and short, focused assessments.

> Don't just know your score. Understand your performance.

---

## 🌐 Our Platform

ExaMind is primarily a web-based educational platform that provides students with a centralized environment for examination preparation, learning resources, question practice, and performance analysis.

**Official Website:** https://examind.odoo.com

The website is hosted on **Odoo**, which provides the hosting environment and associated website and backend services.

### Key Educational Features

- **Mock Tests:** Practice examinations to evaluate preparation and performance.
- **Dedicated PYQ Page (New in V2):** Access previous-year questions through a dedicated page to practice examination-oriented questions and become familiar with previous examination patterns.
- **Micro Quizzes Page (New in V2):** Attempt short, focused quizzes designed to test conceptual understanding, reinforce learning, and support quick revision.
- **Topic-wise Performance Analysis:** Understand performance across different subjects and topics.
- **Weakness Identification:** Identify areas that require additional attention.
- **Mistake Analysis:** Review mistakes and understand where improvement is needed.
- **Personalized Practice:** Support focused learning through targeted quizzes and practice activities.
- **Learning Progress:** Keep track of learning activity and progress.
- **Structured Learning Resources:** Access learning content organized into Basic, Intermediate, and Advanced levels.

These features reflect the educational objectives and functionality of the ExaMind platform.

---

## 🆕 What's New in Version 2.0?

The V2 update introduces two dedicated learning and practice sections to make examination preparation more accessible and effective.

### 1. PYQ Page

A dedicated Previous Year Questions page that allows students to access and practice previous examination questions. It helps students understand question patterns and strengthen their exam preparation.

### 2. Micro Quizzes Page

A dedicated Micro Quizzes page that provides short, topic-focused assessments. Students can quickly test their understanding, revise concepts, and improve their preparation through smaller practice sessions.

**V2 focuses on making question practice and quick assessments more structured by providing separate sections within the ExaMind platform.**

---

## 📱 Android Application

To make ExaMind more accessible on mobile devices, we developed a dedicated Android application that connects users to the existing web platform.

The application uses **Android WebView** to display the Odoo-hosted ExaMind website while providing additional Android-specific functionality.

### Android App Features

- WebView-based integration with the ExaMind website
- JavaScript and DOM storage support
- Splash screen
- Loading progress indicator
- Back-button navigation
- Pull-to-refresh
- File downloads
- File upload and camera support
- Firebase Cloud Messaging integration
- Biometric authentication
- Deep-link support
- External link handling
- WhatsApp contact shortcut
- Offline and network-status handling
- Screen capture prevention
- Cache management
- Exit confirmation

The Android application acts as a mobile access layer for the main ExaMind platform. The educational platform and its associated backend services remain hosted separately on Odoo.

---

## 🏗️ Project Architecture

ExaMind consists of two connected components:

### 1. Web Platform

The primary educational platform, hosted on Odoo. It provides the website interface, learning resources, mock tests, dedicated PYQ and Micro Quizzes pages, and examination-preparation functionality.

### 2. Android Application

A companion Android application that loads the web platform through Android WebView and provides additional mobile-specific integrations.

### Architecture Overview

```text
                    ExaMind
                       |
           +-----------+-----------+
           |                       |
      Web Platform            Android App
           |                       |
          Odoo                   WebView
           |                       |
    Website & Backend       Android Features
           |                       |
           +-----------+-----------+
                       |
                 Student Access
```

### Repository Scope

**Important:** This GitHub repository contains the Android application source code and its associated configuration files.

It does not contain the complete ExaMind website, Odoo configuration, or backend implementation. Those components are hosted and managed separately through Odoo.

The Android application connects to the existing hosted platform rather than independently implementing the complete educational system.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Java | Android application development |
| Android SDK | Android app framework |
| Android WebView | Website integration |
| Firebase Cloud Messaging | Push notification integration |
| WorkManager | Background task scheduling |
| BiometricPrompt | Biometric authentication |
| Gradle | Build automation |
| Odoo | Website hosting and backend platform |

---

## 📋 Android Application Information

| Property | Value |
|---|---|
| Application Name | ExaMind |
| Package Name | `com.examind.app` |
| Version | `1.0.0` |
| Version Code | `1` |
| Minimum SDK | API 21 |
| Target SDK | API 35 |
| Development Language | Java |
| Website | https://examind.odoo.com |

---

## 🚀 Getting Started

### Prerequisites

To build and run the Android application, you will need:

- Android Studio
- Android SDK
- JDK 17
- Gradle support through Android Studio

### Clone the Repository

```bash
git clone https://github.com/global6galliance-pixel/examind-app.git
```

### Open the Project

1. Open Android Studio.
2. Select **Open** and choose the cloned project directory.
3. Allow Gradle to synchronize.
4. Connect an Android device or start an emulator.
5. Build and run the application.

### Website Access

The main ExaMind platform can also be accessed directly through any supported web browser:

**https://examind.odoo.com**

---

## 🎯 Project Vision

Our vision is to make examination preparation more intelligent, accessible, and meaningful.

Instead of focusing only on examination scores, ExaMind aims to help students understand their performance, recognize their strengths, identify areas for improvement, and practice more effectively.

By combining mock tests, previous-year questions, micro quizzes, performance analysis, and structured learning resources with a dedicated Android application, ExaMind makes its learning environment more comprehensive and accessible across devices.

---

## 👥 Project Information

**Project:** ExaMind  
**Event:** Rack IT Up 2026  
**Release:** Version 2.0 – Semifinal Update  
**Platform:** Web and Android  
**Website:** https://examind.odoo.com  
**GitHub Repository:** https://github.com/global6galliance-pixel/examind-app

---

## 📄 License

Please refer to the repository's license information for the applicable terms of use and distribution.
