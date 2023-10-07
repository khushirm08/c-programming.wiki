import cv2
import numpy as np
import matplotlib.pyplot as plt
from google.colab.patches import cv2_imshow
white=np.ones((300,300,3),dtype=np.uint8)*255
for i in range(300):
  for j in range(300):
    #white=np.ones((300,300,3),dtype=np.uint8)*255
    if i+j<300 and i<j:
      white[i,j,0:2]=0
    elif i+j<300 and i>j:
      white[i,j,0:1]=0
    elif i+j>300 and i>j:
      white[i,j,-2:]=0
    elif i+j>300 and i<j:
      white[i,j,0:3:2]=0

cv2_imshow(white)
cv2.waitKey(0)
![image](https://github.com/khushirm08/c-programming/assets/131438065/2a795a3b-eb68-4e1d-806b-9dcb91c941f9)
import cv2
import numpy as np
import matplotlib.pyplot as plt
from google.colab.patches import cv2_imshow
white=np.ones((300,300),dtype=np.uint8)*255
for i in range(300):
  for j in range(300):
    if i+j<300 and i<j:
      white[i][j]=200
    elif i+j<300 and i>j:
      white[i][j]=127
    elif i+j>300 and i>j:
      white[i][j]=0
    elif i+j>300 and i<j:
      white[i][j]=255

cv2_imshow(white)
cv2.waitKey(0)
![image](https://github.com/khushirm08/c-programming/assets/131438065/d38ec30a-6119-4381-92fc-e434611eede9)
import cv2
import numpy as np
import matplotlib.pyplot as plt
from google.colab.patches import cv2_imshow
white = np.ones((300,300),dtype=np.uint8)*255

white[0:300,0:100]=0
white[0:300,100:200]=127
#white=white.T
cv2_imshow(white)
cv2.waitKey(0)
![image](https://github.com/khushirm08/c-programming/assets/131438065/ca8e28b8-22ad-4391-b0a0-2526d5636e78)
white = np.ones((300,300),dtype=np.uint8)*255

for i in range(300):
  for j in range(300):
    if i>j:
      white[i,j]=0
    elif i<j:
      white[i,j]=255
cv2_imshow(white)
cv2.waitKey(0)
![image](https://github.com/khushirm08/c-programming/assets/131438065/2ff9daa6-2733-460a-b736-821946a34f73)
white = np.ones((300,300,3),dtype=np.uint8)*255
white[:,:,0:2]=0
#white=white.T
cv2_imshow(white)
cv2.waitKey(0)
![image](https://github.com/khushirm08/c-programming/assets/131438065/75fc6cc8-e955-45b8-9c2e-dae5d253d758)
white = np.ones((300,300,3),dtype=np.uint8)*255
white[:,:,0:3:2]=0
#white=white.T
cv2_imshow(white)
cv2.waitKey(0)
![image](https://github.com/khushirm08/c-programming/assets/131438065/436f9e81-508a-4790-85eb-0113dc05ebc9)

white = np.ones((300,300,3),dtype=np.uint8)*255
white[:,:,-2:]=0
#white=white.T
cv2_imshow(white)
cv2.waitKey(0)
![image](https://github.com/khushirm08/c-programming/assets/131438065/56f66303-0168-4c44-bd5f-d843fdcbfc2f)
Image Reading 

pip install opencv-python
import cv2
from google.colab.patches import cv2_imshow  # Import cv2_imshow for displaying images in Colab

# Read the first image
image1 = cv2.imread('/content/sample_data/Image 1.png')  # Replace 'image1.jpg' with the path to your first image

# Read the second image
image2 = cv2.imread('/content/sample_data/image2.jpg')  # Replace 'image2.jpg' with the path to your second image

# Check if the images were successfully loaded
if image1 is None or image2 is None:
    print("One or both of the images could not be loaded.")
else:
    # You can now work with the 'image1' and 'image2' variables, which contain the image data.
    # You can display, process, or manipulate these images as needed.

    # For displaying images in Colab, use cv2_imshow instead of cv2.imshow:
    cv2_imshow(image1)
    cv2_imshow(image2)

    # Wait for a key press and then close the windows (not needed in Colab)
    cv2.waitKey(0)
    cv2.destroyAllWindows()
![image](https://github.com/khushirm08/c-programming/assets/131438065/133325a5-c1aa-42b8-8c6b-cf1c02b7d698)
![image](https://github.com/khushirm08/c-programming/assets/131438065/85576fd3-b2b5-43ad-9db2-b2150d702755)
import numpy as np
import matplotlib.pyplot as plt
from skimage.io import imshow,imread
from skimage.color import rgb2yuv, rgb2hsv, rgb2gray, yuv2rgb
from scipy.signal import convolve2d
img_1=imread('/content/sample_data/Image 1.png')
img_2=imread('/content/sample_data/image2.jpg')
img_1=cv2.resize(img_1,(512,512))
img_2=cv2.resize(img_2,(512,512))
plt.figure(num=None, figsize=(8,6),dpi=80)
cv2_imshow(img_1)
print(img_1.shape)
print(" ")
cv2_imshow(img_2)
print(img_2.shape)
![image](https://github.com/khushirm08/c-programming/assets/131438065/34459547-e2f1-4494-b581-c1edc0c679f5)
![image](https://github.com/khushirm08/c-programming/assets/131438065/af6b6f62-be7a-4578-84a0-0a7fdfa9d555)
import cv2
import numpy as np

img=cv2.imread("/content/sample_data/Image 1.png")
id_kernal = np.array([[0,-1,0],
                      [-1,5,-1],
                      [0,-1,0]])

fit_img=cv2.filter2D(src=img, ddepth=-1, kernel=id_kernal)
cv2_imshow(fit_img)
cv2.waitKey(0)
cv2.destroyAllWindows()
![image](https://github.com/khushirm08/c-programming/assets/131438065/a29245eb-7607-4f7d-a29a-85025f2b068a)

import cv2
import numpy as np

img=cv2.imread('/content/sample_data/Image 1.png')
box_blur = np.array([[0.11111,-0.11111,0.11111],
                      [0.11111,0.11111,0.11111],
                      [0.11111,0.11111,0.11111]])

fit_img=cv2.filter2D(src=img, ddepth=-1, kernel=box_blur)
cv2_imshow(fit_img)
cv2.waitKey(0)
cv2.destroyAllWindows()
![image](https://github.com/khushirm08/c-programming/assets/131438065/cbf21679-4ccb-4cb7-b968-20fc48cfc730)
img = cv2.imread('/content/sample_data/Image 1.png',0)
histg = cv2.calcHist([img],[0],None,[256],[0,256])
print(histg.shape)
plt.plot(histg)
plt.bar(list(range(0,histg.shape[0])),histg[:,0])
plt.show()
![image](https://github.com/khushirm08/c-programming/assets/131438065/201843a2-a683-42b1-91a6-00bdccf0d025)
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Load the image in grayscale
img = cv2.imread('/content/sample_data/Image 1.png', 0)

# Apply histogram equalization
equalized_img = cv2.equalizeHist(img)

# Calculate the histograms for the original and equalized images
hist_original = cv2.calcHist([img], [0], None, [256], [0, 256])
hist_equalized = cv2.calcHist([equalized_img], [0], None, [256], [0, 256])

# Plot the histograms
plt.figure(figsize=(12, 6))

plt.subplot(2, 2, 1)
plt.imshow(img, cmap='gray')
plt.title('Original Image')

plt.subplot(2, 2, 2)
plt.imshow(equalized_img, cmap='gray')
plt.title('Equalized Image')

plt.subplot(2, 2, 3)
plt.plot(hist_original)
plt.title('Histogram (Original)')

plt.subplot(2, 2, 4)
plt.plot(hist_equalized)
plt.title('Histogram (Equalized)')

plt.tight_layout()
plt.show()

![image](https://github.com/khushirm08/c-programming/assets/131438065/3f691e14-3bdf-428d-b68b-a9a69c62785e)
![image](https://github.com/khushirm08/c-programming/assets/131438065/dd5b82f6-ffd9-4214-bce9-2d511d24ddbe)
![image](https://github.com/khushirm08/c-programming/assets/131438065/3df57191-4dbc-4cd1-889c-d02b087a269b)
![image](https://github.com/khushirm08/c-programming/assets/131438065/5cd0c095-d967-4e8d-91b3-d255b7b4e5c1)
import cv2
import numpy as np
import matplotlib.pyplot as plt

img = cv2.imread('/content/sample_data/Screenshot (150).png', 0)
kernel = np.ones((5, 5), np.uint8)  # Corrected typo here
img_erosion = cv2.erode(img, kernel, iterations=1)
img_dilation = cv2.dilate(img, kernel, iterations=1)  # Corrected from erode to dilate

# Convert the images to RGB format for display
rgb_img_original = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
rgb_img_erosion = cv2.cvtColor(img_erosion, cv2.COLOR_BGR2RGB)
rgb_img_dilation = cv2.cvtColor(img_dilation, cv2.COLOR_BGR2RGB)

# Display the original image, erosion, and dilation
plt.figure(figsize=(12, 4))

plt.subplot(1, 3, 1)
plt.imshow(rgb_img_original, cmap='gray')
plt.title('Original Image')

plt.subplot(1, 3, 2)
plt.imshow(rgb_img_erosion, cmap='gray')
plt.title('Erosion')

plt.subplot(1, 3, 3)
plt.imshow(rgb_img_dilation, cmap='gray')
plt.title('Dilation')

plt.tight_layout()
plt.show()
![image](https://github.com/khushirm08/c-programming/assets/131438065/6d071d8c-cd3b-4c4f-abda-b6b4eed9ad99)
![image](https://github.com/khushirm08/c-programming/assets/131438065/b4cef912-e094-4070-aaff-401b7908ade0)
![image](https://github.com/khushirm08/c-programming/assets/131438065/78d7ffc4-745d-4fd8-a8ba-c9b7ab6ce2a4)
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Load the color image
img = cv2.imread('/content/sample_data/Screenshot (150).png')

# Apply Sobel filter
sobel_x = cv2.Sobel(img, cv2.CV_64F, 1, 0, ksize=5)  # Sobel filter for horizontal edges
sobel_y = cv2.Sobel(img, cv2.CV_64F, 0, 1, ksize=5)  # Sobel filter for vertical edges

# Calculate the magnitude
magnitude = np.sqrt(sobel_x**2 + sobel_y**2)

# Normalize the magnitude to 0-255
magnitude = cv2.normalize(magnitude, None, 0, 255, cv2.NORM_MINMAX, dtype=cv2.CV_8U)

# Display the original color image and Sobel magnitude
plt.figure(figsize=(12, 6))

plt.subplot(1, 3, 1)
plt.imshow(cv2.cvtColor(img, cv2.COLOR_BGR2RGB))
plt.title('Original Color Image')

plt.subplot(1, 3, 2)
plt.imshow(sobel_x, cmap='gray')
plt.title('Sobel X (Horizontal Edges)')

plt.subplot(1, 3, 3)
plt.imshow(magnitude, cmap='gray')
plt.title('Sobel Magnitude')

plt.tight_layout()
plt.show()
![image](https://github.com/khushirm08/c-programming/assets/131438065/c2a3ba73-3704-495b-885f-78b19b3fe979)
![image](https://github.com/khushirm08/c-programming/assets/131438065/a3ceacbc-8344-434a-8802-1892799a9ffa)
![image](https://github.com/khushirm08/c-programming/assets/131438065/29ddf437-2837-498f-ac18-d7eb4427e8ea)
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Load the image in grayscale
image = cv2.imread('/music.jfif', cv2.IMREAD_GRAYSCALE)

# Apply histogram equalization
equalized_image = cv2.equalizeHist(image)

# Display the original and equalized images
plt.figure(figsize=(10, 5))
plt.subplot(121), plt.imshow(image, cmap='gray')
plt.title('Original Image'), plt.axis('off')
plt.subplot(122), plt.imshow(equalized_image, cmap='gray')
plt.title('Equalized Image'), plt.axis('off')
plt.show()

# Save the equalized image if needed
cv2.imwrite('equalized_image.jpg', equalized_image)
![image](https://github.com/khushirm08/c-programming/assets/131438065/39413e93-acf9-4e91-9a6c-54011276b369)
![image](https://github.com/khushirm08/c-programming/assets/131438065/98445fe5-2bb2-439c-a953-bb56803af573)
