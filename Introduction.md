_Definition:_ [Discrete Tomography](https://en.wikipedia.org/wiki/Discrete_tomography) focuses on the problem of reconstruction of binary images from a small number of their projections. The problem of tomography is to reconstruct an object from a set of projections. The object corresponds to a function and the problem posed is to reconstruct this function from its integral or sum over subsets of its domain.
A special case of discrete tomography delas with the problem of the reconstruction of a binary image from a small number of projections 

**Discrete Tomography**

We assume that reconstruction to be in 2D. The slice’s size of the reconstructed object is represented by an n x n sized image. We also assume that we are in the condition of a parallel beam therefore the projection values are the linear integration along the X-rays.
The general discrete reconstruction problem can be represented by the system of linear equations:

    Ax=b, where A∈R^(mxn^2 ), x ∈ L^(n^2 ), b ∈R^m

Where:

* x is the vector of all n^2 unknown image pixels
* 	b is the vector of all m measured projections
* 	A describes the projection geometry where a_ij is the length of the line segment of the i-th projection line through the j-th pixel
* 	L = {l_0,l_1,…,l_c} is the set of possible intensity (assuming that  l_0<l_1<⋯<l_c)

If we assume that L = {0,1} we arrive to the well-known model of binary tomography [4]
