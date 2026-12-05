# WORKSHOP3
# Canny Edge Detection
## NAME: PRIYANKA P
## REG NO.: 212224230212
### Aim
To perform edge detection on a digital image using Python and OpenCV by applying Gaussian Blur to reduce noise and Canny Edge Detection to identify the edges in the image.

### Objectives
1. To load and display the original image using OpenCV.
2. To apply Gaussian Blur to reduce noise in the image.
3. To perform Canny Edge Detection to identify the edges.
4. To visualize and compare the original, blurred, and edge-detected images.
5. To understand the importance of image smoothing and edge detection in digital image processing.

### Algorithm
1. Start.
2. Import the required libraries such as OpenCV (cv2) and Matplotlib (plt).
3. Read the input image using cv2.imread().
4. Display the original image using Matplotlib.
5. Apply Gaussian Blur using cv2.GaussianBlur() with a kernel size of (5, 5) and sigma value of 1.4.
6. Apply Canny Edge Detection using cv2.Canny() with threshold values 180 and 200.
7. Display the Gaussian blurred image.
8. Display the Canny edge-detected image.
9. Compare the original image, blurred image, and edge-detected image.
10. End.

### Program
````py
import cv2
import matplotlib.pyplot as plt
image = cv2.imread("pepper.jpeg")
plt.imshow(image[:,:,::-1])
plt.title("Original Image")
blurred = cv2.GaussianBlur(image, (5, 5), 1.4)
plt.imshow(blurred[:,:,::-1])
plt.title("Gaussian Blurred")
edges = cv2.Canny(blurred, threshold1 = 180, threshold2 = 200)
plt.imshow(edges, cmap="gray")
plt.title("Canny Edge Detection")
#Comparision of Images.
plt.figure(figsize=(12, 4))

plt.subplot(1, 3, 1)
plt.imshow(image[:,:,::-1])
plt.title("Original Image")
plt.axis("off")

plt.subplot(1, 3, 2)
plt.imshow(blurred[:,:,::-1])
plt.title("Gaussian Blurred")
plt.axis("off")

plt.subplot(1, 3, 3)
plt.imshow(edges, cmap="gray")
plt.title("Canny Edge Detection")
plt.axis("off")

plt.tight_layout()
plt.show()

````
### Output
<img width="1350" height="292" alt="image" src="https://github.com/user-attachments/assets/20011ceb-d255-4a65-98aa-c4ab7b844074" />

### Result
Thus, Gaussian Blur reduced image noise, and Canny Edge Detection successfully identified the edges of the image.
