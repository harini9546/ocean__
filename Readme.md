\# 🌊 Ocean Waste Detection using YOLO



A deep learning-based object detection system that detects ocean waste using the YOLO (You Only Look Once) object detection framework. The model is trained on a custom dataset to identify different types of waste in ocean environments, helping automate marine pollution monitoring.



\---



\## 📌 Project Overview



Marine pollution has become a major environmental concern worldwide. Manual monitoring of floating waste is time-consuming and expensive. This project leverages the YOLO object detection model to automatically detect ocean waste from images, enabling faster and more efficient monitoring.



\---



\## 🚀 Features



\- Object Detection using YOLO

\- Custom Ocean Waste Dataset

\- PyTorch-based Training

\- Data Augmentation

\- Model Evaluation

\- Visualization of Predictions

\- Easy-to-use Jupyter Notebook



\---



\## 🛠️ Technologies Used



\- Python

\- PyTorch

\- Ultralytics YOLO

\- OpenCV

\- NumPy

\- Matplotlib

\- PyYAML

\- Jupyter Notebook



\---



\## 📂 Project Structure



```

Ocean-Waste-Detection/

│

├── ocean-r-cnn.ipynb

├── toxic-detection.ipynb

├── requirements.txt

├── README.md

├── LICENSE

├── .gitignore

│

├── images/

│   ├── sample\_prediction.png

│   ├── training\_curve.png

│   └── confusion\_matrix.png

│

└── results/

&#x20;   ├── precision\_recall\_curve.png

&#x20;   ├── F1\_curve.png

&#x20;   └── results.png

```



\---



\## 📊 Dataset



The project uses a custom Ocean Waste Detection dataset.



Dataset contains annotated images of various marine waste objects suitable for training an object detection model.



> \*\*Note:\*\* The dataset is not included in this repository because of its large size. Please download it separately from Kaggle and update the dataset path accordingly.



\---



\## ⚙️ Installation



Clone the repository



```bash

git clone https://github.com/yourusername/Ocean-Waste-Detection.git

```



Move into the project directory



```bash

cd Ocean-Waste-Detection

```



Install dependencies



```bash

pip install -r requirements.txt

```



\---



\## ▶️ Running the Project



Open the notebook



```

ocean-r-cnn.ipynb

```



or



```

toxic-detection.ipynb

```



Update the dataset path if necessary and run all cells.



\---



\## 📈 Model Pipeline



```

Input Images

&#x20;     │

&#x20;     ▼

Data Preprocessing

&#x20;     │

&#x20;     ▼

Data Augmentation

&#x20;     │

&#x20;     ▼

YOLO Model

&#x20;     │

&#x20;     ▼

Training

&#x20;     │

&#x20;     ▼

Validation

&#x20;     │

&#x20;     ▼

Predictions

```



\---



\## 📷 Results



The trained model is capable of detecting ocean waste with bounding boxes and confidence scores.



Example outputs include:



\- Object Detection

\- Precision-Recall Curves

\- Confusion Matrix

\- Training Loss Curves



\---



\## 📌 Future Improvements



\- Real-time video inference

\- Drone-based waste detection

\- Deploy using Streamlit

\- Deploy on edge devices

\- Increase dataset diversity

\- Improve model accuracy



\---



\## 🤝 Contributing



Contributions are welcome.



Fork the repository and submit a Pull Request.



\---



\## 📄 License



This project is licensed under the MIT License.

