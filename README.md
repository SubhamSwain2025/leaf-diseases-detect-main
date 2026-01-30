# 🌿 Leaf Disease Detection System

An AI-powered **Leaf Disease Detection System** built using **Python, FastAPI, and Streamlit**.
This project detects plant leaf diseases from images, analyzes severity, and provides treatment recommendations using vision-based AI models.

---

## 📂 Media Samples

| File Name              | Description                      |
| ---------------------- | -------------------------------- |
| `brown-spot-4 (1).jpg` | Sample diseased leaf image       |
| `video.gif`            | Demo of the application workflow |

---

## 📌 Project Overview

This system helps **farmers, students, and researchers** quickly identify plant diseases using leaf images.

It consists of:

* 🧠 **FastAPI backend** for disease detection & analysis
* 🎨 **Streamlit frontend** for image upload and result visualization

---

## ✨ Key Features

* 🌱 Detects **multiple plant leaf diseases**
* 📊 Predicts **disease severity** (mild / moderate / severe)
* 🎯 Provides **confidence score**
* 💊 Suggests **treatment recommendations**
* ⚡ Fast image processing
* 🖼️ Supports **JPG, JPEG, PNG** formats

---

## 🏗️ Project Structure

```
leaf-diseases-detect/
│
├── app.py               # FastAPI backend
├── main.py              # Streamlit frontend
├── utils.py             # Image processing helpers
├── test_api.py          # API testing
├── requirements.txt     # Python dependencies
├── Leaf Disease/        # Core AI detection logic
├── Media/               # Sample images & demo GIF
├── README.md
└── LICENSE
```

---

## 🧠 How It Works

1. User uploads a **leaf image**
2. Image is preprocessed
3. AI model detects:

   * Disease name
   * Disease type
   * Severity level
   * Confidence score
4. System returns **structured results with recommendations**

---

## ⚙️ Requirements

* Python **3.8+**
* Virtual environment (**recommended**)
* API key via environment variables

---

## 🚀 How to Run the Project

### 1️⃣ Create Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Windows**

```bash
venv\Scripts\activate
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

Create a `.env` file in the root directory:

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

App will open at:

```
http://localhost:8501
```

---

### 5️⃣ Run FastAPI Backend (Optional)

```bash
uvicorn app:app --reload
```

---

## 🧪 Testing

* API testing:

```bash
python test_api.py
```

* Image utilities test:

```bash
python utils.py
```

---

## 📈 Performance

* ⏱️ Average response time: **2–4 seconds**
* 🎯 Accuracy: **High for common leaf diseases**
* 🖼️ Max image size: **10MB**

---

## 🧩 Use Cases

* 🌾 Agriculture & farming
* 🎓 Student & academic projects
* 🤖 AI / ML demonstrations
* 📄 Resume & portfolio projects
* 🔬 Research & experimentation

---

## 📜 License

This project is released under the **MIT License**.

---

## ⭐ Support & Contribution

If you find this project useful:

* ⭐ Star the repository
* 📌 Use it in your portfolio
* 🔧 Fork & improve it further


Just tell me 👍
