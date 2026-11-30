# 🌱 Smart Agriculture Platform (SAP)

[![FastAPI](https://img.shields.io/badge/Backend-FastAPI-009688?style=flat&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?style=flat&logo=python&logoColor=white)](https://python.org)
[![Capacitor](https://img.shields.io/badge/Mobile-Capacitor%207%20%7C%20Android-119EFF?style=flat&logo=capacitor&logoColor=white)](https://capacitorjs.com)
[![YOLO](https://img.shields.io/badge/Computer%20Vision-YOLO%20%26%20ONNX-00FFFF?style=flat&logo=yolo&logoColor=black)](https://ultralytics.com)
[![Google Gemini](https://img.shields.io/badge/AI%20Assistant-Google%20Gemini-8E75B2?style=flat&logo=googlegemini&logoColor=white)](https://ai.google.dev)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

An intelligent, end-to-end precision agriculture platform designed for Indian farmers. The platform integrates **on-device computer vision** for real-time crop disease diagnosis, a **conversational AI assistant (Kisan Bot)** powered by Google Gemini, **hyper-local precision weather forecasting**, **soil-specific fertilizer calculation**, and **real-time APMC Mandi market pricing**.

Available as both a **progressive web application (PWA)** and a **native Android mobile application**.

---

## 📑 Table of Contents

- [Core Features](#-core-features)
- [System Architecture](#-system-architecture)
- [AI & Machine Learning Engine](#-ai--machine-learning-engine)
- [Mobile Application (Android)](#-mobile-application-android)
- [API Endpoints](#-api-endpoints)
- [Project Directory Structure](#-project-directory-structure)
- [Quick Start & Installation](#-quick-start--installation)
  - [Prerequisites](#prerequisites)
  - [1. Backend Setup](#1-backend-setup)
  - [2. Environment Configuration](#2-environment-configuration)
  - [3. Running the Web Platform](#3-running-the-web-platform)
  - [4. Android App Compilation](#4-android-app-compilation)
- [Deployment](#-deployment)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🌟 Core Features

### 1. 🔬 AI Crop Disease Scanner (Vision AI)
- **11 Dedicated Crop Vision Models**: Tailored deep-learning classifiers trained on major crops:
  - **Cereals & Cash Crops**: Wheat, Rice, Cotton, Sugarcane, Corn (Maize), Soybean
  - **Horticulture & Vegetables**: Potato, Tomato, Apple, Grape
- **Non-Leaf Gatekeeper Model**: Filters out non-plant images (surfaces, hands, machinery) before running disease inference to eliminate false positives.
- **On-Device & Cloud Dual-Engine**: Runs ultra-fast offline inference directly on mobile devices via ONNX Runtime Web/Native, with automatic fallback to the PyTorch/Ultralytics backend API.
- **Actionable Agronomic Diagnosis**: Provides disease severity percentage, biological cause, organic remedies, and precise chemical dosage spray schedules.

### 2. 🤖 Kisan AI Chatbot Assistant
- **Powered by Google Gemini**: Built with the official `google-genai` SDK (running `gemini-3.8-flash` with resilient REST failover to `gemini-3.5-flash-lite`).
- **Context-Aware Recommendations**: Chat responses factor in the farmer's active GPS/PIN location, selected crop, growth stage, soil type, and current weather alerts.
- **Native Multilingual & Script Support**: Fluid conversation in **Hindi (हिंदी)**, **English**, and **Hinglish**, with natural Devanagari text formatting.
- **Farmer-Friendly UI**: Voice speech-to-text, text-to-speech audio reader, quick agronomy prompt chips, and instant conversation reset.

### 3. 🌦️ Hyper-Local Weather & Farm Advisories
- Live temperature, relative humidity, wind velocity, precipitation likelihood, and 7-day outlook.
- Actionable crop advisories based on weather conditions (e.g., spraying delay warnings before rain, frost mitigation, heatwave irrigation scheduling).
- Auto-detection via browser/GPS geolocation or manual PIN code search across Indian postal codes.

### 4. 🧪 Smart Crop & Fertilizer Advisor
- Custom N-P-K nutrient deficiency assessment.
- Soil-health-informed calculations recommending basal dosages, top-dressing split schedules, and micronutrient balances (Zinc, Boron, Sulfur).
- Organic alternatives including vermicompost, Neem cake, and bio-fertilizer suggestions.

### 5. 📊 Real-Time Mandi Prices & APMC Trends
- Daily market arrivals and modal prices fetched from Agmarknet / APMC mandis.
- Tracks commodity price fluctuations, weekly minimum/maximum trends, and nearby wholesale markets.

### 6. 🏛️ Government Schemes & Subsidies
- Comprehensive repository of central and state government agricultural schemes (e.g., PM-KISAN, PM Fasal Bima Yojana, Soil Health Card Scheme, Sub-Mission on Agricultural Mechanization).

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    subgraph ClientLayer["Client Layer (Mobile & Web)"]
        A["Android Native App<br/>(Capacitor 7 / Android SDK 35)"]
        B["Responsive Web App<br/>(HTML5 / CSS3 / ES6)"]
    end

    subgraph OnDevice["On-Device Edge Engine"]
        C["ONNX Runtime Web / Native<br/>(11 Crop Models + Non-Leaf Filter)"]
    end

    subgraph BackendLayer["FastAPI Application Server (server.py)"]
        D["FastAPI REST & Static Server<br/>(Port 8080)"]
        E["Disease Analyzer Module<br/>(disease_analyzer.py)"]
        F["Kisan AI Module<br/>(kisan_ai.py)"]
        G["Weather & Mandi Service<br/>(legacy_helpers.py)"]
    end

    subgraph ExternalAPIs["External Intelligence & Cloud Services"]
        H["Google Gemini API<br/>(gemini-3.8-flash)"]
        I["OpenWeatherMap / Weather APIs"]
        J["APMC Mandi Price Feeds"]
    end

    A -->|"Offline Camera Scan"| C
    A -->|"API Requests (CORS)"| D
    B -->|"API Requests / Web UI"| D
    
    D --> E
    D --> F
    D --> G

    E -->|"Torch / Ultralytics YOLO"| E
    F -->|"google-genai SDK / REST"| H
    G --> I
    G --> J
```

---

## 🧠 AI & Machine Learning Engine

| Model File | Target Crop | Classes / Diagnoses Covered |
| :--- | :--- | :--- |
| `wheat.onnx` / `best.pt` | Wheat | Healthy, Yellow Rust, Brown Rust, Leaf Blight |
| `rice.onnx` / `best.pt` | Rice | Healthy, Bacterial Leaf Blight, Brown Spot, Blast |
| `potato.onnx` / `best.pt` | Potato | Healthy, Early Blight, Late Blight |
| `tomato.onnx` / `best.pt` | Tomato | Healthy, Bacterial Spot, Early Blight, Late Blight, Leaf Mold, Target Spot |
| `corn.onnx` / `best.pt` | Corn (Maize) | Healthy, Common Rust, Northern Leaf Blight, Gray Leaf Spot |
| `cotton.onnx` / `best.pt` | Cotton | Healthy, Bacterial Blight, Curl Virus, Leaf Spot |
| `sugarcane.onnx` / `best.pt` | Sugarcane | Healthy, Red Rot, Yellow Leaf Disease, Rust |
| `soybean.onnx` / `best.pt` | Soybean | Healthy, Caterpillar Damage, Rust, Sudden Death Syndrome |
| `apple.onnx` / `best.pt` | Apple | Healthy, Apple Scab, Black Rot, Cedar Apple Rust |
| `grape.onnx` / `best.pt` | Grape | Healthy, Black Rot, Esca (Black Measles), Leaf Blight |
| `not_a_leaf.onnx` / `best.pt` | Gatekeeper | Non-plant background rejection filter |

---

## 📱 Mobile Application (Android)

- **Framework**: Capacitor 7 with native Android wrapper
- **Target SDK**: Android 15 (API Level 35) | Minimum SDK: Android 8.0 (API Level 26)
- **Key Mobile Capabilities**:
  - Direct camera hardware capture and photo library access
  - Smooth touch interaction and responsive viewport scaling
  - Fully bundled local models in `android/app/src/main/assets/public/models/` for offline disease recognition
  - Clean isolated bottom navigation with specialized tabs: Dashboard, Weather, Scanner, Fertilizer, Mandi, and Kisan Bot

---

## 🔌 API Endpoints

The FastAPI backend exposes the following primary endpoints:

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/` | Serves the web application portal |
| `POST` | `/api/disease/analyze` | Upload leaf image (multipart or base64) & crop type for disease diagnosis |
| `POST` | `/api/chat` | Send conversational query with farm context to the Gemini AI Kisan Bot |
| `GET` | `/api/weather` | Query hyper-local weather by latitude/longitude or city name |
| `GET` | `/api/geocode` | Resolve Indian PIN code or village/city name to coordinates |
| `POST` | `/api/mandi` | Retrieve real-time commodity prices across APMC mandis |
| `POST` | `/api/fertilizer/advice` | Generate crop-stage fertilizer and nutrient schedules |
| `POST` | `/api/schemes` | Search eligible central and state government agricultural schemes |

---

## 📂 Project Directory Structure

```text
SAP_Smart_Agriculture_Platform/
├── android/                   # Android native project (Capacitor)
│   ├── app/src/main/assets/   # Bundled web assets and ONNX models
│   └── build.gradle           # Native Gradle build scripts
├── config/                    # Configuration and mapping definitions
├── datasets/                  # Reference dataset structures for model training
├── models/                    # Trained PyTorch models & model_config.json
├── www/                       # Capacitor frontend application
│   ├── index.html             # Single Page Application entrypoint
│   ├── app.js                 # Application logic & UI handlers
│   ├── android.css            # Mobile-optimized styling
│   ├── crops.js               # Crop varieties and agronomic database
│   └── translations.js        # Multi-language dictionary (English, Hindi)
├── disease_analyzer.py        # Computer vision disease classification pipeline
├── kisan_ai.py                # Gemini AI Kisan Bot conversational engine
├── legacy_helpers.py          # Weather, Mandi, and Fertilizer recommendation services
├── server.py                  # FastAPI high-performance backend server
├── requirements.txt           # Python dependency specifications
├── render.yaml                # Render cloud deployment blueprint
├── Procfile                   # Process configuration for cloud hosts
└── README.md                  # Project documentation
```

---

## 🚀 Quick Start & Installation

### Prerequisites

- **Python**: 3.10 to 3.13
- **Node.js**: LTS 18+ and npm
- **Android Studio / OpenJDK 17** (only required if building the `.apk`)
- **Google Gemini API Key**: Obtain a free API key from [Google AI Studio](https://aistudio.google.com/)

---

### 1. Backend Setup

Clone the repository and enter the directory:

```bash
git clone https://github.com/Tanish8090/Smart_Agricultural_Platform.git
cd Smart_Agricultural_Platform
```

Create and activate a virtual environment:

```bash
# Windows
python -m venv venv
.\venv\Scripts\activate

# Linux / macOS
python3 -m venv venv
source venv/bin/activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

---

### 2. Environment Configuration

Copy the example environment configuration:

```bash
cp .env.example .env
```

Open `.env` and set your credentials:

```env
# Google Gemini API Key for Kisan Bot
GEMINI_API_KEY=your_gemini_api_key_here
GEMINI_MODEL=gemini-3.8-flash

# Optional: Weather API Key (defaults to public fallback if omitted)
WEATHER_API_KEY=your_weather_api_key_here

# Server Port
PORT=8080
```

---

### 3. Running the Web Platform

Start the FastAPI application:

```bash
python server.py 8080
```

Open your browser and navigate to:
👉 **[http://localhost:8080](http://localhost:8080)**

---

### 4. Android App Compilation

If you want to build the native Android APK:

```bash
# Install Capacitor dependencies
npm install

# Sync web assets to the Android container
npx cap sync android

# Build the debug APK using Gradle
cd android
./gradlew assembleDebug

# Output APK path:
# android/app/build/outputs/apk/debug/app-debug.apk
```

---

## ☁️ Deployment

### One-Click Deploy on Render

The repository includes a ready-to-use [`render.yaml`](render.yaml):

1. Fork or push this repository to GitHub.
2. Sign in to [Render](https://render.com) and create a **New Blueprint Instance**.
3. Link this repository.
4. Set the secret environment variable `GEMINI_API_KEY` in the Render dashboard.
5. Deploy! The service will automatically build via `requirements.txt` and start with Uvicorn.

---

## 🤝 Contributing

Contributions to enhance the Smart Agriculture Platform are welcome!
1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/NewFeature`)
3. Commit your Changes (`git commit -m 'Add new feature'`)
4. Push to the Branch (`git push origin feature/NewFeature`)
5. Open a Pull Request

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for more information.

---

<div align="center">
  <b>Built with ❤️ for Indian Farmers & Precision Agriculture</b>
</div>
