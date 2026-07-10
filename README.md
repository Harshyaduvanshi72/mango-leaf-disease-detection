# mango-leaf-disease-detection
An AI-powered web application that detects and classifies mango leaf diseases using a Convolutional Neural Network (CNN). The application allows users to upload a mango leaf image and predicts the disease with a confidence score.
# 🍃 Mango Leaf Disease Detection

An AI-powered web application that detects and classifies mango leaf diseases using a Convolutional Neural Network (CNN). The application allows users to upload a mango leaf image and predicts the disease with a confidence score.

## 📖 Overview

This project uses Deep Learning to identify diseases affecting mango leaves. It helps farmers, researchers, and agricultural professionals detect diseases quickly and accurately through an easy-to-use web interface.

---

## ✨ Features

- Upload mango leaf images
- Detects 8 different leaf diseases
- Displays prediction with confidence score
- User-friendly web interface
- Fast and accurate image classification
- Built with Flask and TensorFlow

---

## 🦠 Diseases Detected

- Anthracnose
- Bacterial Canker
- Cutting Weevil
- Die Back
- Gall Midge
- Healthy
- Powdery Mildew
- Sooty Mould

---

## 🛠️ Technologies Used

### Frontend
- HTML5
- CSS3
- JavaScript

### Backend
- Python
- Flask

### Machine Learning
- TensorFlow
- Keras
- NumPy
- Pillow

---

## 📁 Project Structure

```
Mango-Leaf-Disease-Detection/
│
├── static/
│   └── uploads/
├── templates/
│   └── index.html
├── app.py
├── Model Trained.py
├── model.h5
├── requirements.txt
└── README.md
```

---

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/Harshyaduvanshi72/mango-leaf-disease-detection.git
```

### 2. Navigate to the Project Folder

```bash
cd mango-leaf-disease-detection
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

**Windows**

```bash
venv\Scripts\activate
```

**Linux / macOS**

```bash
source venv/bin/activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the Application

```bash
python app.py
```

Open your browser and visit:

```
http://127.0.0.1:5000
```

---

## 🧠 Model Details

- Model: Convolutional Neural Network (CNN)
- Framework: TensorFlow/Keras
- Image Size: 224 × 224
- Number of Classes: 8
- Optimizer: Adam
- Loss Function: Categorical Crossentropy

---

## 📷 How It Works

1. Upload a mango leaf image.
2. The image is preprocessed.
3. The trained CNN model analyzes the image.
4. The predicted disease and confidence score are displayed.

---

## 🎯 Future Improvements

- Improve prediction accuracy using Transfer Learning
- Add disease treatment recommendations
- Deploy on Render or Railway
- Mobile-responsive interface
- Real-time camera detection
- Support additional plant diseases

---

## 🤝 Contributing

Contributions are welcome!

1. Fork this repository.
2. Create a new branch.
3. Commit your changes.
4. Push your branch.
5. Open a Pull Request.

---

## 📜 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Harsh Kumar**

B.Tech Computer Science & Engineering  
MERN Stack Developer | AI & Machine Learning Enthusiast

- GitHub: https://github.com/Harshyaduvanshi72
- LinkedIn: https://www.linkedin.com/in/harsh-kumar-6122a9288

---

⭐ If you found this project useful, please consider giving it a **Star** on GitHub!
