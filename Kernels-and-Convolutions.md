Kernels small n by n matrices, where n is usually odd. In image processing, kernels modify or extract information from images through a process called convolution.

# Types of Kernels
## The Identity
### Example
0 0 0  
0 1 0  
0 0 0

### Description
The number one surrounded by zeros.

### Purpose
It keeps the image as it is.

## Edge Detection Kernels
### Example
0 -1  0  
-1  4 -1  
0 -1  0  

-1 -1 -1  
-1  8 -1  
-1 -1 -1  

### Description
Edge detection kernels often sum to zero.

### Purpose
They look for sharp changes in intensity, which suggests the existence of edges.

## Sharpening Kernels
### Example
0 -1  0  
-1  5 -1  
0 -1  0  

### Description
It is the often just the sum of the identity kernel and the edge detection kernel.

The sum of its entries is usually one.

### Purpose
This kernel amplifies any changes in intensity to give a sharper look.

# Convolution
Convolution is a process that takes a kernel and multiplies it with a window centred at every point in an image. The sum of the entries of the resulting matrix is an entry in the convolved image.

If the window was centred at position (i, j) in the image, then the sum of the entries of the resulting matrix, is the value of the convolved image at (i, j).

Note: The matrix multiplication here is pointwise, so the kernels should be of the same shape.
