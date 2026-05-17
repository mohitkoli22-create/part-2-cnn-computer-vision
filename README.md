### Task 6: CNN Concept Explanation

1. What is Convolution?
Convolution is a mathematical operation where small filters scan across an image to detect patterns such as:
1.edges
2.textures
3.shapes
The CNN automatically learns useful filters during training.


2. Why is Pooling Used?
Pooling reduces image feature dimensions.
Benefits:
1.Reduces computation
2.Reduces overfitting
3.Keeps important features

Example:
MaxPooling selects the maximum value from a region.


3. Why is ReLU Commonly Used?
ReLU stands for:
Rectified Linear Unit

Formula:
f(x)=max(0,x)

Advantages:
1.Fast computation
2.Avoids vanishing gradient problem
3.Helps deep networks learn efficiently


4. Why are CNNs Better than Feed-Forward Networks for Images?

CNNs are better because they:
1.Preserve spatial relationships
2.Detect local patterns
3.Require fewer parameters
4.Learn hierarchical features automatically

Regular neural networks flatten images and lose spatial structure.



### Task 7: Business Use Case Mapping
Domain: Manufacturing 
This computer vision solution can be used in the manufacturing industry for automatic defect detection and quality inspection.
In factories, products move through production lines at very high speed, making manual inspection difficult and time-consuming. A CNN-based image classification system can automatically analyze product surface images and identify defects such as scratches, dents, and stains.

# How the System Works:
Cameras capture images of manufactured products.
The CNN model processes the images.
The model classifies the product into categories such as:
normal
scratch
dent
stain
Defective products are automatically removed from the production line.

# Real-World Example

Automobile and electronics manufacturing companies use computer vision systems to inspect:

car body surfaces
smartphone screens
metal parts
packaging materials

This helps industries maintain high product quality and improve customer satisfaction.
