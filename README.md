# 🖼️ Object Detection Web App

This project is an **Object Detection Web Application** built using **YOLO (You Only Look Once)** pretrained models.  
The application is powered by **Google Colab** for training/inference and deployed as an interactive **Streamlit** web app for easy use.  

---

## 🚀 Features

- ✅ **YOLO Pretrained Model** for accurate object detection  
- ✅ **Support for Image & Video Uploads**  
- ✅ **Adjustable Confidence Threshold** for predictions  
- ✅ **Dynamic Inference Image Size**  
- ✅ **Interactive Web Interface** built with Streamlit  
- ✅ **Visualization with Matplotlib**  
- ✅ **Base64 Encoding** for smooth image transfer  
- ✅ **PIL (Pillow)** and **OpenCV (cv2)** for image processing  

---

## 🛠️ Tech Stack

- **Google Colab** – for running and testing YOLO models  
- **YOLO Pretrained Model** – state-of-the-art object detection  
- **OpenCV (cv2)** – image/video handling  
- **Matplotlib** – visualizing detection results  
- **PIL (Pillow)** – image processing  
- **Base64** – encoding image data for web transfer  
- **Streamlit** – interactive and easy-to-use frontend  

---

## 📂 Project Structure

├── notebooks/
│ └── object_detection_yolo.ipynb # Google Colab notebook for detection
├── app.py # Streamlit web app
├── README.md # Project documentation
└── images/
└── Object_Detection_APP.png # Screenshot of final app


---

## 📸 Final Web App Preview  

Here’s what the final Streamlit application looks like:  

![Object Detection App](images/Object_Detection_APP.png)

---

## ⚙️ Installation & Setup

1. **Clone the Repository**

   git clone https://github.com/DataDruid-09/object-detection-app.git
   cd object-detection-app
   
2. **Run the Streamlit App**
   
      streamlit run app.py

3. **Open in Browser**
Streamlit will provide a local URL (e.g. http://localhost:8501) where you can use the web app.


🧠 **How It Works**

Upload an image or video via the Streamlit interface

YOLO Model performs object detection on the input

OpenCV + PIL process frames and results

Matplotlib displays bounding boxes with detected object labels

Confidence Threshold Slider allows you to fine-tune detection results

📌 **Future Improvements**

🔲 Add support for YOLOv8 and fine-tuned custom models

🔲 Integrate real-time webcam streaming

🔲 Deploy the app on Streamlit Cloud or Hugging Face Spaces

👤 **Author**

DataDruid-09
💡 Passionate about AI, Computer Vision & Web Apps
