import cv2
import numpy as np
import matplotlib.pyplot as plt

# Load the color image
image = cv2.imread('/music.jfif')

# Split the color image into its RGB channels
b, g, r = cv2.split(image)

# Apply histogram equalization to each channel separately
equalized_b = cv2.equalizeHist(b)
equalized_g = cv2.equalizeHist(g)
equalized_r = cv2.equalizeHist(r)

# Merge the equalized channels back into a color image
equalized_image = cv2.merge((equalized_b, equalized_g, equalized_r))

# Display the original color image and the equalized color image
plt.figure(figsize=(12, 6))
plt.subplot(121), plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.title('Original Color Image'), plt.axis('off')
plt.subplot(122), plt.imshow(cv2.cvtColor(equalized_image, cv2.COLOR_BGR2RGB))
plt.title('Equalized Color Image'), plt.axis('off')
plt.show()

# Save the equalized color image if needed
cv2.imwrite('equalized_color_image.jpg', equalized_image)
![image](https://github.com/khushirm08/c-programming/assets/131438065/513ad5a0-93c1-43ee-97ff-03df6cbfb270)
![image](https://github.com/khushirm08/c-programming/assets/131438065/34255e80-68d1-473b-945c-621575dbc32e)
import cv2
import matplotlib.pyplot as plt

class ImageConverter:
    @classmethod
    def rgb_to_gray(cls, rgb_image):
        """
        Convert an RGB image to grayscale.

        Args:
            rgb_image (numpy.ndarray): An input RGB image represented as a NumPy array.

        Returns:
            numpy.ndarray: The grayscale version of the input image.
        """
        # Ensure that the input image is in RGB format
        if len(rgb_image.shape) == 3 and rgb_image.shape[2] == 3:
            # Convert RGB to grayscale using cv2.cvtColor
            gray_image = cv2.cvtColor(rgb_image, cv2.COLOR_RGB2GRAY)
            return gray_image
        else:
            raise ValueError("Input image must be in RGB format")

# Example usage:
if __name__ == "__main__":
    # Load an example RGB image
    rgb_image = cv2.imread("/content/sample_data/Music-Note-Desktop-Background.jpg")

    # Create an instance of the ImageConverter class
    converter = ImageConverter()

    # Convert the RGB image to grayscale
    gray_image = converter.rgb_to_gray(rgb_image)

    # Display the original and grayscale images using matplotlib
    plt.figure(figsize=(12, 6))
    plt.subplot(1, 2, 1)
    plt.title("RGB Image")
    plt.imshow(cv2.cvtColor(rgb_image, cv2.COLOR_BGR2RGB))
    plt.axis("off")

    plt.subplot(1, 2, 2)
    plt.title("Grayscale Image")
    plt.imshow(gray_image, cmap='gray')
    plt.axis("off")

    plt.show()
![image](https://github.com/khushirm08/c-programming/assets/131438065/9062e53d-31d8-4b79-b946-a9761f9b18c8)
![image](https://github.com/khushirm08/c-programming/assets/131438065/1c03e686-598f-4334-a0f0-8fad9b004200)
import cv2
import numpy as np
import matplotlib.pyplot as plt

class ImageProcessor:
    @classmethod
    def threshold_image(cls, image, threshold_value):
        """
        Perform image thresholding to segment objects from the background.

        Args:
            image (numpy.ndarray): Input image as a NumPy array.
            threshold_value (int): Threshold value for segmentation.

        Returns:
            numpy.ndarray: The binary segmented image.
        """
        # Ensure that the input image is in grayscale
        if len(image.shape) == 2:
            # Apply thresholding to create a binary image
            _, binary_image = cv2.threshold(image, threshold_value, 255, cv2.THRESH_BINARY)

            return binary_image
        else:
            raise ValueError("Input image must be in grayscale")

# Example usage:
if __name__ == "__main__":
    # Load a simple grayscale image
    grayscale_image = cv2.imread("/content/sample_data/Music-Note-Desktop-Background.jpg", cv2.IMREAD_GRAYSCALE)

    # Define a threshold value (adjust this as needed)
    threshold_value = 128

    # Create an instance of the ImageProcessor class
    processor = ImageProcessor()

    # Perform image thresholding to segment the image
    segmented_image = processor.threshold_image(grayscale_image, threshold_value)

    # Display the original and segmented images using matplotlib
    plt.figure(figsize=(12, 6))
    plt.subplot(1, 2, 1)
    plt.title("Original Image")
    plt.imshow(grayscale_image, cmap='gray')
    plt.axis("off")

    plt.subplot(1, 2, 2)
    plt.title("Segmented Image")
    plt.imshow(segmented_image, cmap='gray')
    plt.axis("off")

    plt.show()
![image](https://github.com/khushirm08/c-programming/assets/131438065/b2464ced-1f33-42cb-b981-3b073979fceb)
![image](https://github.com/khushirm08/c-programming/assets/131438065/249b9c95-4b46-4261-ad8e-e845fbe8ab5e)
import cv2
import numpy as np
import matplotlib.pyplot as plt

class ImageProcessor:
    @classmethod
    def compute_and_plot_histogram(cls, image):
        """
        Compute and plot the histogram of an image.

        Args:
            image (numpy.ndarray): Input image as a NumPy array.

        Returns:
            None
        """
        # Ensure that the input image is in grayscale
        if len(image.shape) == 2:
            # Compute the histogram using cv2.calcHist
            histogram = cv2.calcHist([image], [0], None, [256], [0, 256])

            # Convert histogram to a 1D NumPy array
            histogram = np.ravel(histogram)

            # Create a histogram plot
            plt.figure(figsize=(8, 4))
            plt.title("Image Histogram")
            plt.xlabel("Pixel Value")
            plt.ylabel("Frequency")
            plt.xlim(0, 256)
            plt.plot(histogram, color='black')
            plt.grid(True, linestyle='--', alpha=0.6)
            plt.show()
        else:
            raise ValueError("Input image must be in grayscale")

# Example usage:
if __name__ == "__main__":
    # Load a simple grayscale image
    grayscale_image = cv2.imread("/content/sample_data/Music-Note-Desktop-Background.jpg", cv2.IMREAD_GRAYSCALE)

    # Create an instance of the ImageProcessor class
    processor = ImageProcessor()

    # Compute and plot the histogram of the image
    processor.compute_and_plot_histogram(grayscale_image)
![image](https://github.com/khushirm08/c-programming/assets/131438065/143db6bb-ecee-47c9-898c-c4d6564519d9)
import cv2
import matplotlib.pyplot as plt

class ImageProcessor:
    @classmethod
    def apply_gaussian_filter(cls, image, kernel_size, sigma):
        """
        Apply Gaussian smoothing to an image.

        Args:
            image (numpy.ndarray): Input image as a NumPy array.
            kernel_size (int): Size of the Gaussian kernel (should be an odd number).
            sigma (float): Standard deviation of the Gaussian distribution.

        Returns:
            numpy.ndarray: The smoothed image.
        """
        # Ensure that the input image is in grayscale
        if len(image.shape) == 2:
            # Apply Gaussian smoothing using cv2.GaussianBlur
            smoothed_image = cv2.GaussianBlur(image, (kernel_size, kernel_size), sigma)

            return smoothed_image
        else:
            raise ValueError("Input image must be in grayscale")

# Example usage:
if __name__ == "__main__":
    # Load a simple grayscale image
    grayscale_image = cv2.imread("/content/sample_data/Music-Note-Desktop-Background.jpg", cv2.IMREAD_GRAYSCALE)

    # Define Gaussian filter parameters
    kernel_size = 5  # Should be an odd number
    sigma = 1.0

    # Create an instance of the ImageProcessor class
    processor = ImageProcessor()

    # Apply Gaussian filter to the image
    smoothed_image = processor.apply_gaussian_filter(grayscale_image, kernel_size, sigma)

    # Display the original and smoothed images using matplotlib
    plt.figure(figsize=(12, 6))
    plt.subplot(1, 2, 1)
    plt.title("Original Image")
    plt.imshow(grayscale_image, cmap='gray')
    plt.axis("off")

    plt.subplot(1, 2, 2)
    plt.title("Smoothed Image")
    plt.imshow(smoothed_image, cmap='gray')
    plt.axis("off")

    plt.show()
![image](https://github.com/khushirm08/c-programming/assets/131438065/c9b0bec9-b7c6-4bd0-a91d-751d63e1d9c7)
![image](https://github.com/khushirm08/c-programming/assets/131438065/98ef3fb5-7c76-4c6a-a46b-c900f5decb0a)
import cv2
import numpy as np
import matplotlib.pyplot as plt

class ImageProcessor:
    @classmethod
    def plot_amplitude_and_phase(cls, image):
        """
        Plot the amplitude and phase of the Fourier Transform of an image.

        Args:
            image (numpy.ndarray): Input image as a NumPy array.

        Returns:
            None
        """
        # Ensure that the input image is in grayscale
        if len(image.shape) == 2:
            # Compute the Fourier Transform of the image
            f_transform = np.fft.fft2(image)

            # Shift the zero frequency component to the center
            f_transform_shifted = np.fft.fftshift(f_transform)

            # Compute the magnitude (amplitude) spectrum
            amplitude_spectrum = np.abs(f_transform_shifted)

            # Compute the phase spectrum
            phase_spectrum = np.angle(f_transform_shifted)

            # Plot the amplitude spectrum
            plt.figure(figsize=(12, 6))
            plt.subplot(1, 2, 1)
            plt.title("Amplitude Spectrum")
            plt.imshow(np.log(amplitude_spectrum + 1), cmap='gray')
            plt.axis("off")

            # Plot the phase spectrum
            plt.subplot(1, 2, 2)
            plt.title("Phase Spectrum")
            plt.imshow(phase_spectrum, cmap='gray')
            plt.axis("off")

            plt.show()
        else:
            raise ValueError("Input image must be in grayscale")

# Example usage:
if __name__ == "__main__":
    # Load a simple grayscale image
    grayscale_image = cv2.imread("/content/sample_data/Music-Note-Desktop-Background.jpg", cv2.IMREAD_GRAYSCALE)

    # Create an instance of the ImageProcessor class
    processor = ImageProcessor()

    # Plot the amplitude and phase of the image
    processor.plot_amplitude_and_phase(grayscale_image)
![image](https://github.com/khushirm08/c-programming/assets/131438065/d7c4c648-7b29-4627-a673-f0a78ba01b8a)
![image](https://github.com/khushirm08/c-programming/assets/131438065/404dd9b3-8cb2-44a8-8863-9dc86faced9a)
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Load a sample image (you can replace this with your own image)
image_path = "/content/sample_data/Music-Note-Desktop-Background.jpg"
image = cv2.imread(image_path, cv2.IMREAD_GRAYSCALE)

# Define Sobel kernels for gradient calculation
sobel_x = cv2.Sobel(image, cv2.CV_64F, 1, 0, ksize=5)
sobel_y = cv2.Sobel(image, cv2.CV_64F, 0, 1, ksize=5)

# Calculate gradient magnitude
gradient_magnitude = np.sqrt(sobel_x**2 + sobel_y**2)

# Define a threshold for edge detection (adjust as needed)
threshold_value = 100

# Apply a single threshold to detect edges
edges_vanilla = (gradient_magnitude >= threshold_value).astype(np.uint8) * 255

# Display the original image and the edges
plt.figure(figsize=(12, 6))

plt.subplot(1, 2, 1)
plt.title("Original Image")
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.axis("off")

plt.subplot(1, 2, 2)
plt.title("Edges (Vanilla Threshold)")
plt.imshow(edges_vanilla, cmap="gray")
plt.axis("off")

plt.show()
![image](https://github.com/khushirm08/c-programming/assets/131438065/d428c89a-acb6-4dda-8d72-31491e8f8052)
