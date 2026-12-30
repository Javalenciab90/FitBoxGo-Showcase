<!-- In README_EN.md (English) -->
🇺🇸 **Read this in English** | 🇪🇸 [Leer en Español](README.md)

# 🇨🇴 FitBoxGo: Optimize Strength with Precision

**FitBoxGo** is the ultimate tool for athletes looking to eliminate guesswork in strength training. Designed to centralize progress, the app automates the most complex gym calculations so you can stay focused on lifting.

---

### 🚀 Key Features

- **Smart 1RM Management:** Accurate One-Rep Max calculation based on current lifts.
- **Dynamic Plate Calculator:** Advanced algorithm that computes exact plate loading based on the user's real inventory (configured via *checkboxes*).
- **Bidirectional Plate Calculator (Kg/Lb):** Exact barbell plate breakdown compatible with **Kilograms** and **Pounds**, adapting to any equipment setup.
- **Training Timers:** Production timer module for strength and conditioning sessions (start/pause/reset controls and interval tracking).
- **Firebase Remote Config:** Remote control system to enforce version updates and roll out configuration changes in real time.
- **WOD Benchmarks:** Performance tracking module for *Workouts of the Day* with level categorization (**RX, Intermediate, Scaled**) and support for time or rep metrics.
- **Cloud Sync:** Event-driven Firestore architecture for a consistent experience across Android and iOS.
> **FitBoxGo. Activate your best version.**

---
### 🎥 Demo: Feature Walkthrough

For a quick look at the user flow, here are short embedded walkthroughs:

| Parte 1: RM | Parte 2: Calculator | Parte 3: Timers | Parte 4: Benchmarks Wods |
| :---: | :---: | :---: | :---: |
| ![Demo Part 1](https://github.com/user-attachments/assets/fdc26b90-eef1-46d1-802d-be40ab2214e6) | ![Demo Part 2](https://github.com/user-attachments/assets/0e609fdd-2fb1-4731-8659-c7edde3e3007) | ![Demo Part 3](https://github.com/user-attachments/assets/ab534e2b-0f51-45c2-aaed-0e874e941a6d) | ![Demo Part 4](https://github.com/user-attachments/assets/40d2f3ba-3dc1-41ee-9007-6802ae1793b6) |


### 🛠️ Architecture & Tech Stack

#### **MVI Architecture (Model-View-Intent)**
Unidirectional data flow implementation to guarantee a predictable, highly testable UI.

- **Data Layer:** Firebase service implementations (Authentication, Firestore/Storage, Remote Config).
- **Domain Layer:** Business logic, including the plate calculation engine, timer logic, and WOD validation rules.
- **Remote Config Integration:** Reactive listener service that compares versions and triggers update alerts via native dialogs.
- **Design System:** Modular **Compose Multiplatform** library managing both dynamic Onboarding and theme adaptability (Light/Dark Mode).

To ensure **FitBoxGo** stays scalable and robust, it uses a multi-layered architecture that separates business logic from the UI.

---

### **Clean Architecture Diagram**

<img width="1536" height="1024" alt="Diagram_clean_architecture" src="https://github.com/user-attachments/assets/790f771d-2b35-4023-a362-6deb5a9ae911" />

---


### 🏗️ Multi-modular Structure

The app uses a modularized architecture to maximize code reuse, scalability, and maintainability:

- **`:core` (Cross-cutting foundation):**
  - **`:core:analytics`:** Product events and telemetry.
  - **`:core:crashlytics`:** Production crash reporting and diagnostics.
  - **`:core:ui`:** Shared UI components and interface utilities.
  - **`:core:testing`:** Helpers, fakes, and utilities for unit and state tests.
  - **`:core:permissions`:** Unified permission handling with platform interoperability.
- **`:domain` (The Core):** Pure business logic and calculation algorithms (1RM, plates, timers). 100% native Kotlin.
- **`:data`:** Data management. Includes `:service` (Firebase Cloud) and `:local` (Persistence).
- **`:features`:** Independent modules per feature (Login, Dashboard, Records, Timers).
- **`:presentation`:** Reactive view logic following the MVI pattern.
- **`:design-system`:** Custom **Compose Multiplatform** visual library for end-to-end consistency, including the dynamic Onboarding engine.
- **`:navigation`:** Decoupled flow management between screens.
- **`:di`:** Centralized dependency injection with **Koin**.
- **`:app-android` / `:app-ios`:** Native entry points for each platform.

---

### 🛠️ Key Technologies

- **Compose Multiplatform (CMP):** 100% shared UI with native performance on Android and iOS.
- **Native Theme Support:** Dynamic **Dark Mode / Light Mode** detection via `:design-system`.
- **Kotlin Multiplatform (KMP):** Shared business logic and models.
- **Firebase Ecosystem:** Authentication (Google Login), Cloud Firestore (Real-time DB), and Remote Config.
- **Koin:** Lightweight DI optimized for cross-platform projects.
- **Coroutines & Flow:** Asynchronous reactivity engine for a smooth UI.

> *"Thanks to CMP, the design system preserves native touch behavior and performance on every operating system."*

---

### 🚀 Availability

**FitBoxGo** focused on the fitness athlete community in **Colombia** 🇨🇴.

[![App Store](https://img.shields.io/badge/App_Store-Download-007AFF?style=for-the-badge&logo=apple&logoColor=white)](https://apps.apple.com/app/fitboxgo/id6761392693)

[![Google Play](https://img.shields.io/badge/Google_Play-Download-34A853?style=for-the-badge&logo=google-play&logoColor=white)](https://play.google.com/store/apps/details?id=org.javalenciab90.fitboxgo)

---

### ⚖️ Legal & Copyright
This repository is a **Technical Showcase**. The source code, design, and visual assets of **FitBoxGo** are the intellectual property of **Jaime Valencia**. Reproduction, distribution, or full/partial use of the material is prohibited without prior authorization.

*© 2026 FitBoxGo. All rights reserved.*

---

### 📩 Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/javalenciab90)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/javalenciab90)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:javalenciab90@gmail.com)

**Jaime Valencia** *Mobile Software Developer | Android & Compose Multiplatform*.
