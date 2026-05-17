# Task 6: CNN Concept Explanation


## 1. What is convolution?
Convolution is a mathematical operation used in CNNs to extract important visual features from images, such as edges, textures, shapes, and defect patterns. A small filter called a kernel slides over the image and performs element-wise multiplication to generate feature maps. These feature maps help the CNN learn meaningful image patterns automatically.

## 2. Why is Pooling Used?
Pooling is used to reduce the size of feature maps while preserving important information. Max pooling selects the maximum value from a small region of the feature map, which helps reduce computational complexity, improve training speed, and reduce overfitting.

## 3. Why is ReLU Commonly Used?
ReLU (Rectified Linear Unit) is commonly used because it introduces non-linearity into the CNN model while remaining computationally efficient. ReLU converts all negative values to zero and keeps positive values unchanged, which helps the model learn complex patterns and reduces the vanishing gradient problem.

## 4. Why are CNNs Better Than Regular Feed-Forward Networks for Images?
CNNs are better suited for image data because they automatically learn spatial and visual features directly from images using convolution operations. Unlike regular feed-forward neural networks, CNNs preserve spatial relationships between pixels and require fewer parameters due to weight sharing. This makes CNNs more efficient and effective for image classification tasks.



# Task 7 : Business Use Case Mapping

## 1. Retail
Computer vision systems can be used in retail stores for product recognition, automated billing, inventory monitoring, and customer behavior analysis. CNN-based models help identify products from images and improve operational efficiency in smart retail environments.

## 2. Manufacturing
In manufacturing industries, computer vision solutions can be used for automated quality inspection and defect detection. CNN models can identify defects such as dents, scratches, and stains on products, reducing manual inspection effort and improving product quality.

## 3. Healthcare
Computer vision is widely used in healthcare for medical image analysis, disease detection, and diagnostic support. CNN models can analyze X-rays, MRI scans, and CT scans to help doctors identify abnormalities and improve diagnostic accuracy.

## 4. Agriculture
In agriculture, computer vision systems can monitor crop health, detect plant diseases, identify weeds, and estimate crop yield. CNN models help farmers improve productivity and reduce crop damage through automated monitoring.

## 5. Security
Computer vision solutions are used in security systems for facial recognition, surveillance monitoring, intrusion detection, and suspicious activity detection. CNN-based models help improve safety through real-time video analysis.

## 6. Autonomous Vehicles
Autonomous vehicles use computer vision for lane detection, obstacle detection, traffic sign recognition, and pedestrian detection. CNN models help self-driving systems understand the surrounding environment and make driving decisions safely.