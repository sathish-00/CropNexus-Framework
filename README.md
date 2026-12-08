<div align="center">

# AgriLink: AI Smart Farming Assistant

**A full-stack, AI-powered agriculture platform that helps farmers detect crop diseases from photos, get treatment suggestions, choose the right crop, and follow step-by-step farming guidance in English and Telugu.**

![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-Backend-000000?style=for-the-badge&logo=flask&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Keras-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Frontend-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Google Maps](https://img.shields.io/badge/Google-Maps-4285F4?style=for-the-badge&logo=googlemaps&logoColor=white)

[Aim](#aim) · [Features](#features) · [Architecture](#system-architecture) · [Getting Started](#getting-started) · [Screenshots](#screenshots)

</div>

---

## Overview

Many farmers lose crops because they cannot identify a disease early, do not know the right treatment, or are unsure which crop suits their land. AgriLink brings these answers into one easy-to-use web app:

- **Disease detection:** upload a photo of a leaf and an AI model identifies the disease.
- **Symptom-based detection:** pick symptoms manually when no photo is available.
- **Treatment advice:** chemical and organic treatments plus product recommendations.
- **Crop recommendation:** suggests crops based on soil, weather, location, budget, and water source.
- **Crop roadmap:** step-by-step guidance from sowing to harvest.
- **Nearby shops finder:** locates fertilizer shops on a map.
- **Two languages:** English and Telugu.

---

## Aim

The aim of this project is to **give farmers quick, practical, and understandable farming guidance** by:

- Identifying crop diseases early from a simple photo.
- Suggesting both chemical and organic treatments, with products to buy.
- Helping farmers choose crops that fit their soil, weather, budget, and water.
- Explaining the full farming process step by step.
- Helping farmers find the nearest shops for the products they need.
- Supporting Telugu so language is not a barrier.

### The Problem
Farmers often lack quick access to experts. Late disease identification, wrong treatment, poor crop choice, and difficulty finding the right products all reduce yield and income.

### The Solution
One web platform that combines an AI disease detection model, a rule-based crop recommendation engine, detailed farming roadmaps, and a map-based shop finder, available in English and Telugu.

---

## Features

### Disease Detection (Image Upload)
- Detects diseases from an uploaded photo using a TensorFlow/Keras model
- Supports multiple crops (Rice, Cotton, Chilli, Maize, Tomato, and more)
- Returns the disease name, a confidence score, chemical treatment, organic treatment, and product recommendations

### Symptom-Based Detection
- Select symptoms manually
- Get an instant disease identification without an image

### Crop Recommendation
- Suggests the best crops based on soil type, temperature and humidity, location, budget, and water source

### Crop Roadmap
- Step-by-step guidance covering sowing, fertilization, irrigation, and harvest timeline

### Nearby Shops Finder
- Uses Google Maps integration to find nearby fertilizer shops

### Multi-language Support
- English and Telugu

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Flask (Python) |
| AI model | TensorFlow / Keras |
| Frontend | HTML, CSS, JavaScript |
| Image processing | PIL, NumPy |
| APIs | REST APIs |
| Maps | Google Maps |

---

## System Architecture

<div align="center">
<img width="800" alt="AgriLink system architecture" src="https://github.com/user-attachments/assets/a75fb25a-157c-4ad9-b6c3-585e02bb5205" />
</div>

---

## How It Works

1. The user uploads a crop image or selects symptoms.
2. The AI model predicts the disease.
3. The backend validates the prediction using crop logic.
4. The system returns treatments and product suggestions.
5. The crop recommendation engine suggests suitable crops.
6. The roadmap gives step-by-step farming guidance.

---

## Project Structure

```
AgriLink/
├── main.py            # Flask application
├── keras_model.h5     # Trained disease detection model
├── labels.txt         # Model class labels
├── templates/         # HTML templates
├── static/            # CSS, JS, images
└── screenshots/
```

---

## Getting Started

### Prerequisites
- Python 3.9+
- A Google Maps API key (for the nearby shops feature)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/sathish-00/agrilink.git
cd agrilink

# 2. (Recommended) Create a virtual environment
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run the app
python main.py
```

Open **http://127.0.0.1:5000** in your browser.

---

## Screenshots

| Home | Disease Detection |
|:---:|:---:|
| <img src="https://github.com/user-attachments/assets/4e952c87-c605-45d2-8374-48a45edb0711" width="400"/> | <img src="https://github.com/user-attachments/assets/49ff12a1-4410-44de-bb9e-c83433e8e62a" width="400"/> |

| Disease Result | Treatment |
|:---:|:---:|
| <img src="https://github.com/user-attachments/assets/f2a8bd14-20b5-4667-90e3-2b44c1f07e64" width="400"/> | <img src="https://github.com/user-attachments/assets/44c8d238-791d-4209-85bd-3f910df22a5f" width="400"/> |

| Crop Recommendation | Recommended Crops |
|:---:|:---:|
| <img src="https://github.com/user-attachments/assets/fd0198ec-cba9-4636-813e-f5ab2c315558" width="400"/> | <img src="https://github.com/user-attachments/assets/0e631799-0011-4ead-9cba-9009d2551376" width="400"/> |

| Crop Roadmap | Nearby Shops |
|:---:|:---:|
| <img src="https://github.com/user-attachments/assets/9be3b9e1-6cae-43b1-9605-86c69645eaa6" width="400"/> | <img src="https://github.com/user-attachments/assets/5826789b-d5a2-4ce8-8d62-383c465f89c4" width="400"/> |

<details>
<summary><b>View more screenshots</b></summary>

<br>

| Telugu Support | Contact Us |
|:---:|:---:|
| <img src="https://github.com/user-attachments/assets/773050c2-32c8-48bc-ad67-a6ad9a0ab0bb" width="400"/> | <img src="https://github.com/user-attachments/assets/912ad534-912d-4c9b-b218-92292c0187ac" width="400"/> |

| Disease Detect (upload) | Disease Detect (options) |
|:---:|:---:|
| <img src="https://github.com/user-attachments/assets/073ffe6e-4318-45e7-bb4f-666c5ec18ba9" width="400"/> | <img src="https://github.com/user-attachments/assets/2aceb180-27f7-4757-946b-f4e0671c7652" width="400"/> |

</details>

---

## Key Highlights

- AI and agriculture combined in one platform
- Solves a real farmer problem end to end: detect, treat, plan, and buy
- Multi-language support (English and Telugu)
- Fallback handling when a prediction cannot be confirmed
- Complete full-stack project

---

## Future Improvements

- [ ] Mobile application
- [ ] Real-time weather API
- [ ] Voice assistant for farmers
- [ ] Support for more crops

---

## Contributing

Contributions, issues, and feature requests are welcome.

1. Fork the repository
2. Create your feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push to the branch: `git push origin feature/your-feature`
5. Open a Pull Request

---

## Author

**Sathish Kodari**
Computer Science student, Vardhaman College of Engineering

[![GitHub](https://img.shields.io/badge/GitHub-sathish--00-181717?style=flat&logo=github)](https://github.com/sathish-00)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-sathish--kodari00-0A66C2?style=flat&logo=linkedin)](https://linkedin.com/in/sathish-kodari00)

<div align="center">

If you found this project useful, consider giving it a star.

</div>
