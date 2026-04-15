# Artwork-Classification
ARTWORK CLASSIFICATION USING  MACHINE LEARNING
<h3>AIM</h3> 
To classify paintings into three major art styles— Impressionism, Cubism, and Baroque—
using handcrafted visual features and classical machine learning algorithms (SVM and 
Random Forest), and to develop a comparative evaluation framework for style classification 
accuracy.


<img width="654" height="312" alt="image" src="https://github.com/user-attachments/assets/0dbe40ef-da8b-4848-bcda-178b21e6ca8c" />


 <h3> IMPLEMENTATION DETAILS </h3>
The system in implemented in Python 3.12 in Google Colab, utilizing a modular architecture that 
separates feature extraction from classification to ensure efficiency. 
<h5>Key Technology Stack:</h5> 
<ul>
  <li>
<b>Image Processing: OpenCV and Pillow handle image resizing ($256 \times 
256$), color space conversion, and Gaussian filtering.     
  </li> 
  <li>
<b>Feature Engineering: Mahotas and scikit-image generate advanced texture 
descriptors, including GLCM properties and Zernike moments.    
  </li> 
  <li>
<b>Data Management: NumPy and Pandas perform high-performance numerical 
operations and structure the 37-dimensional feature vectors into datasets.      
  </li> 
  <li>
<b>Machine Learning: scikit-learn manages the entire pipeline, including 
MinMaxScaler for normalization, PCA for dimensionality reduction, and the 
training of SVM and Random Forest classifiers.    
  </li> 
  <li>
<b>Visualization: Matplotlib is used to plot confusion matrices and PCA variance 
ratios.     
  </li> 
</ul>
 
This modular design allows the classification models to be swapped or retrained without 
repeating the computationally expensive feature extraction process.

<h3>RESULTS</h3>

<img width="924" height="808" alt="Screenshot 2026-04-15 154248" src="https://github.com/user-attachments/assets/33083f59-ca32-4527-b8b1-2d20f167a8e4" />

<img width="692" height="820" alt="Screenshot 2026-04-15 154305" src="https://github.com/user-attachments/assets/27128ae4-250f-45e1-80e6-ed9dda810e37" />

<img width="733" height="841" alt="image" src="https://github.com/user-attachments/assets/0bf0de7a-986a-4520-aa4c-628c299ab4fd" />
