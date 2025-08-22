# Project: Training a YOLOv3 Model with Transfer Learning

![Language](https://img.shields.io/badge/Language-Python-blue.svg)
![Framework](https://img.shields.io/badge/Framework-Darknet-lightgrey.svg)
![Technique](https://img.shields.io/badge/Technique-Transfer%20Learning-orange)
![Environment](https://img.shields.io/badge/Environment-Google%20Colab%20(GPU)-yellow.svg)
![Dataset](https://img.shields.io/badge/Dataset-COCO-green.svg)

> 📌 This is the English version of the README.  
> Você também pode ler a versão em português aqui: [README.pt-br.md](README.pt-br.md)
---

## 📖 About the Project

The main goal is to apply the **Transfer Learning** technique to train a state-of-the-art object detection model, **YOLOv3 (You Only Look Once)**. The project was developed entirely in the Google Colab environment, taking advantage of GPU access to accelerate the training process, and used a portion of the famous COCO dataset.

---

## 🎯 Concepts and Technologies

This project demonstrates the practical application of the following concepts and tools:

* **Object Detection:** The task of locating and classifying multiple objects in an image.
* **YOLO (You Only Look Once):** An extremely fast and efficient neural network architecture for real-time object detection.
* **Darknet:** The open-source framework, written in C and CUDA, that serves as the basis for YOLO. The version maintained by **AlexeyAB**, which is compatible with modern environments, was used.
* **Transfer Learning:** The technique of starting the training from pre-trained weights on a large dataset (ImageNet), accelerating convergence and improving performance.
* **COCO Dataset:** One of the largest and most widely used datasets for detection, segmentation, and other computer vision tasks.
* **Google Colab (GPU):** A cloud-based notebook environment, essential for training Deep Learning models without the need for powerful local hardware.

---

## 🛠️ Methodology

The pipeline developed in the notebook followed these steps:

1.  **Environment Setup:** Preparing Google Colab by enabling the GPU accelerator.
2.  **Darknet Compilation:** Cloning the AlexeyAB repository and compiling the framework with the correct flags for `GPU`, `CUDNN`, and `OpenCV`, including the specification of Colab's GPU architectures to avoid CUDA compatibility errors.
3.  **Data Preparation:** Downloading a part of the COCO dataset (2014 images) and the labels already converted to the YOLO format.
4.  **Training Configuration:** Editing the YOLO configuration files (`.cfg` and `.data`) to adjust training parameters (like `batch size` and `subdivisions`) and to point to the correct paths for the dataset and the backup folder on Google Drive.
5.  **Training:** Executing the training process using Transfer Learning from the pre-trained convolutional weights (`darknet53.conv.74`).
6.  **Testing and Inference:** Using the newly trained model to make detections on test images and visualize the results.

---

## ⚙️ How to Run

The `Object_Detection_with_YOLO_and_Darknet.ipynb` notebook contains all the code and instructions. To run it:

1.  Open the notebook in Google Colab.
2.  Make sure the runtime environment is configured to use a **GPU**.
3.  Run the cells in order. The notebook is self-sufficient and will download Darknet, compile it, download the data, and start the training.

---

## ⚠️ Challenges and Solutions

During development, some common challenges in Deep Learning environments were encountered and solved:

* **CUDA Compilation Error (`unsupported toolchain`):** Resolved by compiling the AlexeyAB's version of Darknet and specifying the Colab GPU architectures in the `Makefile`.
* **Configuration Errors (`batch=1`):** Fixed by adjusting the `.cfg` file to use parameters suitable for training, instead of inference.
* **Broken Dataset Links:** The original data download script was outdated. The solution was to replace the script with direct `wget` commands, pointing to reliable and active data sources.
* **Invalid File Paths:** Solved by creating a script to generate the list files (`.txt`) locally and by editing the `.data` file to use absolute paths for the Colab environment, including a backup path to Google Drive to ensure the persistence of the weights.

---

## 👨‍💻 Author

<img 
  align=left 
  margin=10 
  width=80 
  src="https://avatars.githubusercontent.com/u/188269406"
/>
<p>&nbsp&nbsp&nbsp&nbspLuciano Grossi<br/><br/>
    &nbsp&nbsp&nbsp
    <a href="https://github.com/grossitech"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"></a>
    <a href="https://twitter.com/lucianogrossi"><img src="https://img.shields.io/badge/Twitter-1DA1F2?style=for-the-badge&logo=twitter&logoColor=white" alt="Twitter"></a>
    <a href="https://www.linkedin.com/in/lucianogrossi"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
</p>

---

## 📜 License

This project is under the MIT License. See the [LICENSE](LICENSE) file for more details.