# Dual-Modal Pedestrian Detection & Distance Estimation
**Powered by YOLOv11 and DepthAnythingV2 on the LLVIP Dataset**

## 📌 Problem Statement (Use Case)
Standard pedestrian detection systems often fail in urban environments due to two primary factors:
1. **Visual Limitations:** RGB cameras are ineffective in total darkness, while Infrared (IR) sensors lack the textural detail required for fine-grained identification in complex backgrounds.
2. **Lack of Spatial Awareness:** Traditional 2D object detection provides "where" a person is in an image, but not "how far" they are, which is critical for autonomous navigation and safety protocols.

**This project solves these issues by:**
* Utilizing **synchronized Infrared and Visible light streams** to ensure 24/7 reliability.
* Implementing **Monocular Depth Estimation** to map 2D detections into 3D space.
* Overcoming **resolution mismatches** (720p vs 512p) that typically cause detection misalignment.

---

## 🏗️ Architecture & Methodology
The system follows a multi-stage pipeline designed for high-accuracy spatial mapping:

1. **Dual-Stream Input:** Ingests synchronized IR and RGB frames from the LLVIP dataset.
2. **Coordinate Alignment (The "Lifting" Fix):** Because the Visible images are 720p and the model operates on 512p logic, a custom transformation script was applied to the labels:
   $$y_{scaled} = y_{original} \times \frac{512}{720}$$
   This ensures bounding boxes are perfectly grounded rather than "floating."
3. **Cross-Modal Transfer Learning:** The Visible model is initialized using weights from an **Infrared Expert** model via manual weight loading (`model.load()`). This allowed the model to inherit spatial features, achieving a **0.228 mAP50** in the very first epoch.
4. **Depth Estimation:** In parallel, **DepthAnythingV2** processes the frame to generate a relative depth map.
5. **Spatial Fusion:** The centroid of the YOLO bounding box is mapped to the depth map to calculate a real-time distance estimate for each detected pedestrian.

---

## 📊 Models & Data
### **Dataset: LLVIP**
* **Type:** A visible-infrared paired dataset for low-light vision.
* **Volume:** ~2.6GB of high-resolution synchronized pairs.
* **Format:** Converted to YOLO structure with automated folder "surgery" for optimal training throughput.

### **Model Stack**
| Component | Model | Purpose |
| :--- | :--- | :--- |
| **Detection** | YOLOv11 Nano | Real-time pedestrian identification. |
| **Depth** | DepthAnythingV2 | Monocular depth map generation. |
| **Training** | Transfer Learning | IR-to-Visible weight migration for domain adaptation. |

---

## 🚀 Technical Highlights
* **Robust Augmentation:** Implemented **Mosaic (1.0)** and **MixUp (0.15)** to simulate crowded scenes and variable lighting.
* **Optimized Loading:** Used explicit manual weight loading to reset optimizer states while preserving learned feature tensors.
* **Hardware Management:** Optimized for Google Colab environments, managing large-scale data unzipping and structure rebuilding in-situ.

---



# Install dependencies
pip install ultralytics transformers torch

