# 🎨 NeuralArt

<div align="center">

### Neural Style Transfer Web Application

Transform ordinary photographs into stunning artwork using **Neural Style Transfer (NST)** powered by **PyTorch** and served through a lightweight **Flask** web application.

Upload a **Content Image** and a **Style Image**, generate a stylized image in seconds, and download the final artwork directly from your browser.

<br>

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge\&logo=python\&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-Web_App-000000?style=for-the-badge\&logo=flask)
![PyTorch](https://img.shields.io/badge/PyTorch-Neural_Style_Transfer-EE4C2C?style=for-the-badge\&logo=pytorch)
![HTML5](https://img.shields.io/badge/HTML5-Frontend-E34F26?style=for-the-badge\&logo=html5\&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-Styling-1572B6?style=for-the-badge\&logo=css3\&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Interactive-F7DF1E?style=for-the-badge\&logo=javascript\&logoColor=black)

</div>

---

## 📖 Overview

**NeuralArt** is an AI-powered web application that implements **Neural Style Transfer (NST)** using **PyTorch**. The application allows users to blend the **content** of one image with the **artistic style** of another, producing visually appealing artwork while preserving the original image structure.

Built with **Flask**, the application provides a clean and responsive interface where users can upload images, perform style transfer, preview the generated result, and download the final artwork.

---

## ⚠️ Deployment Note

The live demo is hosted on **Render's free tier**, which provides limited CPU and memory resources. To ensure stable deployment and acceptable response times, the application performs inference at a **128 × 128** resolution.

This lower resolution may produce images with slightly reduced sharpness and contrast compared to higher-resolution inference (e.g., **512 × 512**).

For the best visual quality, run the application locally or deploy it on a machine with GPU support, where higher image resolutions can be processed efficiently.

---

## ✨ Features

* 🎨 Neural Style Transfer using Deep Learning
* 🖼 Upload Content & Style Images
* ⚡ Fast image generation
* 📥 Download generated artwork
* 🌐 Flask-based web interface
* 📱 Responsive design
* 🔒 Secure image uploads
* 🧹 Automatic image preprocessing
* 🧠 PyTorch inference engine
* 💻 Easy local deployment

---

# 🖼 Example Results

<div align="center">

<img src="examples/example1.png" width="900" alt="Example 1">

<br><br>

<img src="examples/example2.png" width="900" alt="Example 2">

</div>

---

# 🚀 How It Works

```text
          Content Image               Style Image
                 │                         │
                 ▼                         ▼
       Content Feature Extraction   Style Feature Extraction
                 └──────────────┬──────────────┘
                                ▼
                    Neural Style Transfer Model
                                ▼
                      Stylized Output Image
```

---

# 🧠 What is Neural Style Transfer?

Neural Style Transfer (NST) is a deep learning technique that combines the **content** of one image with the **style** of another.

The model extracts two different types of information:

### Content Representation

Preserves

* Objects
* Shapes
* Layout
* Spatial Structure

### Style Representation

Captures

* Brush Strokes
* Colors
* Artistic Patterns
* Texture
* Visual Appearance

The generated image is optimized by minimizing both **Content Loss** and **Style Loss**, resulting in an output that maintains the original scene while adopting the artistic characteristics of the style image.

---

# 📋 How to Use

1. Launch the application.
2. Upload a **Content Image**.
3. Upload a **Style Image**.
4. Click **Transfer Style**.
5. Wait for the model to process the images.
6. Preview the stylized image.
7. Download the generated artwork.

---

# 🏗 Project Structure

## 🏗 Project Structure

```text
NeuralArt/
│
├── experiment/
│   └── final_exp/
│       └── decoder_final.pth      # Trained decoder model
│
├── static/
│   └── uploads/                   # Uploaded & generated images
│
├── templates/
│   └── index.html                 # Web interface
│
├── utils/
│   ├── models.py                  # Encoder & decoder architectures
│   └── utils.py                   # Image processing utilities
│
├── app.py                         # Flask application
├── train.py                       # Model training script
├── vgg_normalised.pth             # Pre-trained VGG encoder
├── requirements.txt               # Project dependencies
├── Procfile                       # Deployment configuration
└── README.md
```


---

# ⚙️ Installation

Clone the repository

```bash
git clone https://github.com/Saurav-S-Mehta-07/NeuralArt.git
cd NeuralArt
```

Create a virtual environment

```bash
python -m venv venv
```

Install the required packages

```bash
pip install -r requirements.txt
```

Run the application

```bash
python app.py
```

Open your browser and visit

```text
http://127.0.0.1:7860
```

---

# 🛠 Technology Stack

| Technology  | Purpose                   |
| ----------- | ------------------------- |
| Python      | Backend Programming       |
| Flask       | Web Framework             |
| PyTorch     | Deep Learning Framework   |
| TorchVision | Image Processing          |
| Pillow      | Image Manipulation        |
| HTML5       | Frontend Structure        |
| CSS3        | Styling                   |
| JavaScript  | Client-side Interactivity |

---

# 📂 Processing Pipeline

```text
User Uploads Images
        │
        ▼
Input Validation
        │
        ▼
Image Preprocessing
        │
        ▼
VGG Encoder
        │
        ▼
Adaptive Style Transfer
        │
        ▼
Decoder Network
        │
        ▼
Generated Artwork
        │
        ▼
Download Result
```

---

# 🤝 Contributing

Contributions are always welcome!

1. Fork this repository.

2. Create a feature branch.

```bash
git checkout -b feature-name
```

3. Commit your changes.

```bash
git commit -m "Add new feature"
```

4. Push the branch.

```bash
git push origin feature-name
```

5. Open a Pull Request.

---

# 👨‍💻 Author

**Saurav S. Mehta**

* GitHub: https://github.com/Saurav-S-Mehta-07
* Project: NeuralArt

---

# ⭐ Support

If you found this project useful, consider giving it a **⭐ Star** on GitHub.

Your support helps improve the project and makes it easier for others to discover it.

---

<div align="center">

### Made with ❤️ by Saurav S. Mehta

**PyTorch • Flask • Neural Style Transfer**

</div>
