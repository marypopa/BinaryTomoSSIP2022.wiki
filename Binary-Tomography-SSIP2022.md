# Binary Tomography Project - SSIP 2022

**Task**: Calculate projections of binary images in few directions. The problem can be solved by optimization. To improve the reconstruction quality, we can use some prior knowledge.

# Introduction
_Definition:_ [Discrete Tomography](https://en.wikipedia.org/wiki/Discrete_tomography) focuses on the problem of reconstruction of binary images from a small number of their projections. The problem of tomography is to reconstruct an object from a set of projections. The object corresponds to a function and the problem posed is to reconstruct this function from its integral or sum over subsets of its domain.
A special case of discrete tomography delas with the problem of the reconstruction of a binary image from a small number of projections 

**Discrete Tomography**

We assume that reconstruction to be in 2D. The slice’s size of the reconstructed object is represented by an n x n sized image. We also assume that we are in the condition of a parallel beam therefore the projection values are the linear integration along the X-rays.
The general discrete reconstruction problem can be represented by the system of linear equations:

    Ax=b, where A∈R^(mXn^2), x ∈ L^(n^2), b ∈R^m

Where:

* x is the vector of all n^2 unknown image pixels
* 	b is the vector of all m measured projections
* 	A describes the projection geometry where a_ij is the length of the line segment of the i-th projection line through the j-th pixel
* 	L = {l_0,l_1,…,l_c} is the set of possible intensity (assuming that  l_0<l_1<⋯<l_c)

If we assume that L = {0,1} we arrive to the well-known model of binary tomography [4]

**Optimization Method**
A possible way to solve the equation:
    Ax=b
At least approximatively is to reformulate as an optimization problem. We have to find the minimum of the following objective function:
    
    C(x)=||Ax-b||^2+γ⋅ϕ(x)

The first term ensures that we have an x satisfying the equation, at least approximatively. The second term allows us to include some prior information about x  into the optimization if there are several good binary candidates that keep `||Ax-b||2 `low.

# Approach & Results
## Simulated Annealing (SA)

SA is a widely known method used in optimization problems. For this task, the following algorithm was used. For more details, see [5].
  >  <img src="https://user-images.githubusercontent.com/49620476/178982001-c5aa8d1d-f3e4-4d71-8a90-5d8984ea0f81.png" alt="image" width='400px' height='300px'>


The implementation was done in Python, using Numpy and Scikit-image.

## Dataset

Three binary images were used as phantom, which were downloaded as .png format. Some processing was required, including resizing. The images could be found under the .... directory.

## Results
For the testing purposes three images were used. The algorithm was tested on the resized images 64x64 and also some noise was applied. The difference between the original image and the reconstructed could be see in the ResultsImages directory.

The error for each image with the noise applied could be seen in the following table, where Noise1 means Gaussian noise with mean 0, and Noise3 means Gaussian noise with variance 3. 
  > <img src="https://user-images.githubusercontent.com/49620476/178984443-8dbca430-736e-4d5d-b479-3a0b7034e9fb.png" alt="image" width='500px' height='300px'>


# Bibliography
[1] A. Kadu and T. van Leeuwen, ‘A Convex Formulation for Binary Tomography’, IEEE Trans.Comput. Imaging, vol. 6, pp. 1–11, 2020, doi: [10.1109/TCI.2019.2898333](https://doi.org/10.1109/TCI.2019.2898333).

[2] N. Hantos, S. Iván, P. Balázs, and K. Palágyi, ‘Binary image reconstruction from a small number of projections and the morphological skeleton’, Ann Math Artif Intell, vol. 75, no. 1–2, pp. 195–216, Oct. 2015, doi: [10.1007/s10472-014-9440-8](https://doi.org/10.1007/s10472-014-9440-8).

[3] W. Cai and L. Ma, ‘Comparison of approaches based on optimization and algebraic iteration for binary tomography’, Computer Physics Communications, vol. 181, no. 12, pp. 1974–1981, Dec. 2010, doi: [10.1016/j.cpc.2010.09.004](https://doi.org/10.1016/j.cpc.2010.09.004).

[4] L. Varga, P. Balázs, and A. Nagy, ‘Discrete tomographic reconstruction via adaptive weighting of gradient descents’, Computer Methods in Biomechanics and Biomedical Engineering: Imaging & Visualization, vol. 3, no. 2, pp. 101–109, Apr. 2015, doi: [10.1080/21681163.2013.853624](https://doi.org/10.1080/21681163.2013.853624).

[5] Weber S., Nagy A., Schüle T., Schnörr C. and Kuba, A., ‘A Benchmark Evaluation of Large-Scale Optimization Approaches to Binary Tomography’. In: Kuba, A., Nyúl, L.G., Palágyi, K. (eds) Discrete Geometry for Computer Imagery. DGCI 2006. Lecture Notes in Computer Science, vol 4245. Springer, Berlin, Heidelberg, 206, https://doi.org/10.1007/11907350_13