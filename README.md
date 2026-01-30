# 🌿 Leaf Disease Detection System

An AI-powered **Leaf Disease Detection System** built using **Python, FastAPI, and Streamlit**.
This project detects plant leaf diseases from images, analyzes severity, and provides treatment recommendations using advanced vision-based AI models.

---

## 📌 Project Overview

This system helps farmers, students, and researchers identify plant diseases quickly using leaf images.
It works through:

* A **FastAPI backend** for disease detection
* A **Streamlit web interface** for easy image upload and result visualization

---

## ✨ Key Features

* 🌱 Detects **multiple plant leaf diseases**
* 📊 Predicts **disease severity** (mild, moderate, severe)
* 🎯 Provides **confidence score**
* 💊 Suggests **treatment recommendations**
* ⚡ Fast image analysis
* 🖼️ Supports common image formats (JPG, PNG, etc.)

---

## 🏗️ Project Structure

```
leaf-diseases-detect/
│
├── main.py              # Streamlit frontend
├── app.py               # FastAPI backend
├── utils.py             # Image processing helpers
├── requirements.txt     # Python dependencies
├── test_api.py          # API testing
├── Leaf Disease/        # Core AI detection logic
├── Media/               # Sample leaf images
└── README.md
```

---

## 🧠 How It Works

1. User uploads a **leaf image**
2. Image is processed and analyzed
3. AI model detects:

   * Disease name
   * Disease type
   * Severity level
   * Confidence score
4. System returns **clear and structured results**

---

## ⚙️ Requirements

* Python **3.8 or higher**
* Virtual environment (recommended)
* API key configured using environment variables

---

## 🚀 How to Run the Project

### 1️⃣ Create Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Windows**

```bash
.\venv\Scripts\activate
```

**Linux / macOS**

```bash
source venv/bin/activate
```

---

### 2️⃣ Install Dependencies

```bash
python -m pip install -r requirements.txt
```

---

### 3️⃣ Environment Setup

Create a `.env` file in the root folder:

```env
GROQ_API_KEY=your_api_key_here
MODEL_NAME=meta-llama/llama-4-scout-17b-16e-instruct
DEFAULT_TEMPERATURE=0.3
DEFAULT_MAX_TOKENS=1024
```

---

### 4️⃣ Run Streamlit App (UI)

```bash
streamlit run main.py
```

---

### 5️⃣ Run FastAPI Backend (Optional)

```bash
uvicorn app:app --reload
```

---

## 🧪 Testing

* Run API tests:

```bash
python test_api.py
```

* Test image processing:

```bash
python utils.py
```

---

## 📈 Performance

* ⏱️ Average response time: **2–4 seconds**
* 🎯 Accuracy: **High for common leaf diseases**
* 🖼️ Image size supported: up to **10MB**

---

## 🧩 Use Cases

* Agriculture & farming
* Student projects
* AI / ML demonstrations
* Research & learning
* Resume / portfolio project

---

## 📜 License

This project is released under the **MIT License**.

---

## ⭐ Support

If you like this project:

* ⭐ Star the repository
* 📌 Use it in your portfolio
* 📈 Improve and extend it further
