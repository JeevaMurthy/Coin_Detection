# Coin Detection Using Image Processing

## Overview
This project demonstrates **coin detection using image processing techniques** in Python. The main goal is to identify and count the number of coins present in an image by applying image preprocessing, contour detection, and filtering techniques.

The project makes use of **OpenCV**, a popular computer vision library, to perform various image processing steps such as thresholding, edge detection, contour analysis, and visualization.

---

##  Key Features
-  Detects multiple coins in a single image
-  Performs **thresholding** and **morphological operations** to isolate coins
-  Uses **contours** or **Hough Circle Transform** to detect circular shapes
-  Displays detected coins with bounding contours or circles
-  Outputs the **total count of coins** detected in the image

---

##  System Workflow

### 1. Image Input
The system takes an input image containing multiple coins placed on a plain background.

### 2. Preprocessing
- Converts the image to **grayscale**
- Performs **thresholding** (binary or binary inverse) to segment the image

### 3. Edge Detection
- Detects edges using the **Canny Edge Detector** or similar techniques

### 4. Contour Detection
- Finds contours corresponding to coin boundaries
- Filters out small or irregular contours based on area

### 5. Coin Counting
- Counts the number of detected coin contours
- Displays the total count on the output image

### 6. Visualization
- Draws circles or contours around each detected coin
- Displays both the **original** and **processed** images for comparison

---

##  Technologies Used
| Tool / Library | Purpose |
|----------------|----------|
| **Python 3.x** | Programming language |
| **OpenCV (cv2)** | Image processing and contour detection |
| **NumPy** | Array and matrix operations |
| **Matplotlib** | Image visualization in Jupyter Notebook |
| **Jupyter Notebook** | Interactive development environment |

---


##  Example Output

| Step | Image |
|------|--------|
| Original Image |  Input with coins |
| Thresholded Image |  Segmented binary image |
| Detected Coins |  Contours drawn and total count displayed |

---

## 🚀 How to Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/Coin-Detection.git
   cd Coin-Detection
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the notebook**
   ```bash
   jupyter notebook "Coin-Detection.ipynb"
   ```

4. **Upload your own images**
   - Place your image in the `images/` folder.
   - Update the image path inside the notebook.

---

## Applications
- Automated currency counting systems
- Coin classification by size or denomination
- Real-time coin detection in vending machines
- Educational computer vision demonstration

---

## Limitations
- Works best with **non-overlapping coins** on a **plain background**
- Lighting variations and shadows may affect accuracy
- Overlapping coins might be detected as a single object

---

## Future Enhancements
- Use **Hough Circle Transform** for more precise circular detection
- Integrate **Machine Learning / CNN** to classify coin denominations
- Add **real-time webcam-based coin detection**
- Improve robustness under different lighting conditions

---

