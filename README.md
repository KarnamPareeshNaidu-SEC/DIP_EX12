# DIP_EX12
# Digital Image Processing Using OpenCV and Python

## 👨‍💻 Author
## Name:Karnam Pareesh Naidu
## Reg.no:212225230129
## Date:05-12-2026

## 📌 Project Overview

This project demonstrates different Digital Image Processing (DIP) techniques using Python, OpenCV, NumPy, and Matplotlib.

It implements four image-processing operations: Region of Interest (ROI) Extraction, Canny Edge Detection, Contour Detection with Bounding Boxes, and Color-Based Object Detection.

The main objective is to understand how images can be processed, segmented, and analyzed using computer vision techniques.

## 🛠️ Technologies Used

- **Python** – Programming language.
- **OpenCV (cv2)** – Image processing and computer vision operations.
- **NumPy** – Numerical operations and array manipulation.
- **Matplotlib** – Image visualization and display.

## 📂 Project Operations

### 1. Region of Interest (ROI) Extraction

**Objective:** Extract a specific region from an original image while removing the remaining regions from the output.

**Concepts Used:**
- Image reading using `cv2.imread()`.
- Image conversion from BGR to RGB.
- NumPy array slicing.
- Creating a blank mask using `np.zeros_like()`.
- Bitwise AND operation using `cv2.bitwise_and()`.

**Working:**
1. Read the input image.
2. Select a specific region using image coordinates.
3. Create a blank mask with the same dimensions as the original image.
4. Copy the selected ROI into the mask.
5. Apply the bitwise AND operation to extract the required region.
6. Display the segmented ROI.

**Output:** Only the selected region of the original image is visible.

### 2. Canny Edge Detection

**Objective:** Detect edges and boundaries present in an image.

**Concepts Used:**
- Grayscale image conversion.
- Gaussian Blur.
- Canny Edge Detection.

**Working:**
1. Read the input image.
2. Convert the image into grayscale using `cv2.cvtColor()`.
3. Apply Gaussian Blur using `cv2.GaussianBlur()` to reduce noise.
4. Apply Canny Edge Detection using `cv2.Canny()`.
5. Display the detected edges.

**Parameters:**
- Gaussian kernel size: `(5, 5)`
- Lower threshold: `50`
- Upper threshold: `150`

**Output:** An edge map showing the boundaries and structures in the image.

### 3. Contour Detection and Bounding Boxes

**Objective:** Identify object boundaries and draw rectangular bounding boxes around detected regions.

**Concepts Used:**
- Canny Edge Detection.
- Contour Extraction.
- Contour Area Calculation.
- Bounding Rectangle.
- Rectangle Drawing.

**Working:**
1. Convert the original image into grayscale.
2. Apply Gaussian Blur to reduce noise.
3. Detect edges using the Canny algorithm.
4. Extract contours using `cv2.findContours()`.
5. Filter contours based on their area.
6. Calculate bounding rectangles using `cv2.boundingRect()`.
7. Draw green rectangles around the detected regions.
8. Display the final detection result.

**Parameters:**
- Contour retrieval mode: `cv2.RETR_EXTERNAL`
- Contour approximation: `cv2.CHAIN_APPROX_SIMPLE`
- Minimum contour area: `50`

**Output:** Detected regions are highlighted using rectangular bounding boxes.

### 4. Color-Based Object Detection

**Objective:** Detect an object based on its color using HSV color segmentation.

**Concepts Used:**
- BGR to HSV Conversion.
- Color Thresholding.
- Binary Mask Generation.
- Contour Detection.
- Largest Contour Extraction.
- Bounding Box Drawing.
- Text Annotation.

**Working:**
1. Read the input image.
2. Convert the image from BGR to HSV color space.
3. Define lower and upper HSV color thresholds.
4. Generate a binary mask using `cv2.inRange()`.
5. Detect contours from the generated mask.
6. Identify the largest contour.
7. Calculate its bounding rectangle.
8. Draw a green bounding box around the detected object.
9. Label the detected object as "car".
10. Display the final output.

**HSV Thresholds:**
- Lower: `(30, 40, 30)`
- Upper: `(90, 255, 255)`

**Output:** The color-selected object is detected and highlighted with a bounding box and label.

## 📦 Installation

Install the required Python libraries using:

```bash
pip install opencv-python numpy matplotlib
```

## ▶️ How to Run

1. Clone this repository:

```bash
git clone <repository-url>
```

2. Navigate to the project directory:

```bash
cd Digital-Image-Processing
```

3. Open the Python file or Jupyter Notebook.

4. Update the image paths in the code according to your system.

5. Run the code to execute the image-processing operations.

## 📚 Important OpenCV Functions

| Function | Purpose |
|---|---|
| `cv2.imread()` | Reads an image |
| `cv2.cvtColor()` | Converts color spaces |
| `cv2.bitwise_and()` | Performs bitwise AND |
| `cv2.GaussianBlur()` | Reduces image noise |
| `cv2.Canny()` | Detects image edges |
| `cv2.findContours()` | Extracts contours |
| `cv2.contourArea()` | Calculates contour area |
| `cv2.boundingRect()` | Calculates bounding boxes |
| `cv2.inRange()` | Performs color thresholding |
| `cv2.rectangle()` | Draws rectangles |
| `cv2.putText()` | Adds text to images |

## PYTHON PROGRAMMING:
## Code:
~~~
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Step 1: Read the image and convert the image into RGB
image = cv2.imread(r"C:\Users\acer\Downloads\image_dip.webp")
image_rgb = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)

# Step 2: Display the original image
plt.imshow(image_rgb)
plt.title("Original Image")
plt.axis("on")
plt.show()
~~~
## Output:
![alt text](image.png)
## Code:
~~~
roi = image[100:420, 200:550]  # ROI coordinates (adjust as needed)

# Create a blank mask of the same size as the original image
mask = np.zeros_like(image)

# Place the ROI on the mask
mask[100:420, 200:550] = roi
# Step 5: Perform bitwise conjunction of the two arrays using bitwise_and
segmented_roi = cv2.bitwise_and(image, mask)

# Step 6: Display the segmented ROI from the image
segmented_roi_rgb = cv2.cvtColor(segmented_roi, cv2.COLOR_BGR2RGB)
plt.imshow(segmented_roi_rgb)
plt.title("Segmented ROI")
plt.axis('off')
plt.show()

~~~
## Output:
![alt text](image-1.png)
## Code:
~~~
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Step 1: Read the image and convert to RGB for displaying
image = cv2.imread(r"C:\Users\acer\OneDrive\Pictures\Screenshots\Screenshot 2026-12-04 161327.png")
image_rgb = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)

# Original Image
plt.imshow(image_rgb)
plt.title("Original Image")
plt.axis("off")
plt.show()

~~~
## Output:
![alt text](image-2.png)
## Code:
~~~



# Step 2: Convert the image to grayscale
gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)  # Convert to grayscale

# Step 3: Apply Gaussian blur to reduce noise
blurred_image = cv2.GaussianBlur(gray_image, (5, 5), 0)  # Apply Gaussian blur (5x5 kernel)

# Step 5: Use Canny edge detector to find edges
edges = cv2.Canny(blurred_image, 50, 150)  # Detect edges using Canny (thresholds 50 and 150)

# Canny Edge Detection
plt.imshow(edges, cmap='gray')
plt.title("Canny Edge Detection")
plt.axis('off')
~~~
## Output:
![alt text](image-3.png)
## Code:
~~~
# Step 6: Find contours in the edged image
contours, _ = cv2.findContours(
    edges,
    cv2.RETR_EXTERNAL,
    cv2.CHAIN_APPROX_SIMPLE
)

# Step 7: Filter contours based on area and draw bounding boxes
result_image = image.copy()

for contour in contours:
    if cv2.contourArea(contour) > 50:

        x, y, w, h = cv2.boundingRect(contour)

        cv2.rectangle(
            result_image,
            (x, y),
            (x + w, y + h),
            (0, 255, 0),
            2
        )

# Step 8: Display Handwriting Detection Result
plt.figure(figsize=(12, 8))

plt.imshow(cv2.cvtColor(result_image, cv2.COLOR_BGR2RGB))
plt.title("Handwriting Detection")
plt.axis('off')
plt.show()
~~~
## Output:
![alt text](image-4.png)
## Code:
~~~


import cv2
import matplotlib.pyplot as plt

image_path = r"C:\Users\acer\Downloads\bmw.jpg"

image = cv2.imread(image_path)

hsv = cv2.cvtColor(image, cv2.COLOR_BGR2HSV)

lower = (30, 40, 30)
upper = (90, 255, 255)

mask = cv2.inRange(hsv, lower, upper)

contours, _ = cv2.findContours(
    mask,
    cv2.RETR_EXTERNAL,
    cv2.CHAIN_APPROX_SIMPLE
)

largest = max(contours, key=cv2.contourArea)

x, y, w, h = cv2.boundingRect(largest)

cv2.rectangle(
    image,
    (x, y),
    (x + w, y + h),
    (0, 255, 0),
    3
)

cv2.putText(
    image,
    "car",
    (x, y - 10),
    cv2.FONT_HERSHEY_SIMPLEX,
    1,
    (0, 255, 0),
    3
)

image = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)

plt.figure(figsize=(10, 7))
plt.imshow(image)
plt.axis("off")
plt.show()


~~~
## Output:
![alt text](image-5.png)

## 🎯 Learning Outcomes

- Understand the fundamentals of digital image processing.
- Learn how to read, display, and manipulate images.
- Understand image segmentation using ROI extraction.
- Perform edge detection using the Canny algorithm.
- Identify object boundaries using contour detection.
- Detect objects based on HSV color thresholds.
- Visualize image-processing results using Matplotlib.



## 📄 License

This project is created for educational and learning purposes.
