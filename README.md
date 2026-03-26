# Flutter-color-extractor-using-ML-Kmeans
AI-powered color palette extractor using K-Means clustering + Flutter mobile app
# 🎨 Smart Color Extractor (ML + Flutter)

An AI-powered mobile application that extracts dominant colors from images using Machine Learning (K-Means Clustering) and displays them beautifully in a Flutter UI.

---

## 🚀 Features

* 📸 Pick image from gallery
* 🎯 Extract dominant colors instantly
* 🎨 Supports multiple color palettes (8, 12, 16 colors)
* ⚡ Fast processing with optimized sampling
* 📱 Beautiful Flutter UI with animations
* 📋 Copy HEX color codes with one tap

---

## 🧠 Machine Learning Model

* Algorithm: MiniBatch K-Means Clustering
* Preprocessing:

  * Image resizing (200x200)
  * Pixel sampling (1000 pixels/image)
  * Standard scaling
* Models trained for:

  * K = 8
  * K = 12
  * K = 16

---

## 📊 Dataset

The model was trained on a large image dataset (8000+ images) containing diverse real-world scenes.

Dataset structure:

* Images folder
* Captions file (`captions.txt`)

(Note: Dataset is similar to Flickr image-caption datasets)

---

## 🛠️ Tech Stack

### 🔹 Machine Learning

* Python
* OpenCV
* NumPy
* Scikit-learn

### 🔹 Mobile App

* Flutter
* Dart
* Image Picker
* Custom K-Means clustering (on-device)

---

## 📂 Project Structure

```
ml_model/        # Training scripts + trained models
flutter_app/     # Flutter application
dataset_info/    # Dataset details
```

---

## ▶️ How to Run

### 1. Train Model (Optional)

```bash
pip install -r requirements.txt
python train_model.py
```

### 2. Run Flutter App

```bash
cd flutter_app
flutter pub get
flutter run
```

---

## 📸 Demo

Upload any image → Get dominant color palette 🎨

![WhatsApp Image 2026-03-26 at 10 10 33 PM (1)](https://github.com/user-attachments/assets/e2e31ac5-57fd-4619-bea7-e24ec0709201)
![WhatsApp Image 2026-03-26 at 10 10 34 PM](https://github.com/user-attachments/assets/02d6b942-af33-451d-bf5a-cb5f365299df)
![WhatsApp Image 2026-03-26 at 10 10 34 PM (1)](https://github.com/user-attachments/assets/04d64edd-6a4f-43eb-8909-63b12ad0a3ff)
![WhatsApp Image 2026-03-26 at 10 10 34 PM (2)](https://github.com/user-attachments/assets/7bd19379-0fe6-4381-bce1-701bd85246b3)
![WhatsApp Image 2026-03-26 at 10 10 33 PM](https://github.com/user-attachments/assets/9267a36d-20b3-4e07-a6a7-7b2b5b616708)

---

## 💡 Future Improvements

* Real-time camera color extraction
* Gradient palette generation
* API-based color extraction
* AI-based color harmony suggestions

---

## 👨‍💻 Author

Muhammad Mudassar

---

⭐ If you like this project, give it a star!

