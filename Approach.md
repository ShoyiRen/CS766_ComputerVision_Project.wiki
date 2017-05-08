# Feature Extraction
The feature we used in ths project is a 15-D appearance feature, and the extraction approach is on account of the method in [Lu 2011](http://ieeexplore.ieee.org/abstract/document/6126237/). Here we will explain the method step by step, and show the intermediate result of each step.

### 1. Flip the image horizontally if the input image if for the right eye

In the [MPIIGaze](https://www.mpi-inf.mpg.de/departments/computer-vision-and-multimodal-computing/research/gaze-based-human-computer-interaction/appearance-based-gaze-estimation-in-the-wild-mpiigaze/) dataset, there are left and right eye images for 15 people in different days. Based on the symmetry, we flip the right eye images horizontally so as to make them share the same model with left eye images. This method can reduce the number  of model trained, which can decrease the computation time to some extent. 

![Data image](https://github.com/ShoyiRen/CS766_ComputerVision_Project/blob/master/wiki%20imgs/data_img.png)     Figure 1

This iamge is an example left eye image/flipped right eye image in the dataset.

### 2. Do the bilateral filtering on the image

According to the paper, the image should be bilateral filtered before the other steps. We take advantages of the codes in [this page](http://www.mathworks.com/matlabcentral/fileexchange/56158-fast-and-accurate-bilateral-filtering), which is based on the paper [Fast and Provably Accurate Bilateral Filtering](https://arxiv.org/abs/1603.08109).

![Bilateral image](https://github.com/ShoyiRen/CS766_ComputerVision_Project/blob/master/wiki%20imgs/bilateral_img.png) Figure 2

The above image is the result got after the step 2. We do not want to lose many details in the image. As a result, the difference between Figure 1 and Figure 2 is not quite obvious. However, we can still find the Figure 2 is smoother than Figure 1 due to the bilateral filtering.

### 3. Do the template matching

This is the start to find a better region of eye image. Before this step, we acquire the templates of inner/outer eye corners from the dataset. Then the classical template matching method is applied to find the location of inner/outter eye corners in the new image. 

![Template matching](https://github.com/ShoyiRen/CS766_ComputerVision_Project/blob/master/wiki%20imgs/template_matching.png)   Figure 3

In Figure 3, the red dots are the positions of inner/outer images we got with the help of template matching method. We can find that the positions we find is reasonable. Actually, the template matching step is the basis of all following steps, and the performance of this step will significantly affect the final results. Intuitively, finding more robust algorithms to locate the inner/outer eye corner may be a potential research diretion for the gaze estimation.

### 4. Align the image

The width of better region of eye image is decided by the horizontal distance between two eye corners, and this step is to decide the height of such a bounding box as where it should be.

In the paper, the ratio of height to width is 3:5, and here we just follow this idea. Then which 3:5 bounding box should we choose?

![Cropped region](https://github.com/ShoyiRen/CS766_ComputerVision_Project/blob/master/wiki%20imgs/croppedregion.png)   Figure 4

Obviously, the inner corner(the left one in the given example) should be on the left edge of that bounding box, and the outer corner(the right one in the given example) should be on the right edge of that bounding box. Consequently, the potential bounding box is the sliding window having such left/right edges. Two possible choices are given in Figure 4 (green and yellow).

Here comes the decision. According to the paper, we would like to choose the bounding box whose 1/3 quantile of left edge is just at the inner eye corner. In other words, the length of left edge above the inner corner should be the twice of that below the inner corner. In the Figure 4, the green bounding box is the one we choose as the better region of eye image.

### 5. Subdivide the cropped image

The Figure 5 is the crooped image based on the green bounding box. Further, to get the 15-D appearance feature, we need to subdivide the cropped image in to a 3x5 grid evenly, just as showed in Figure 6

![Cropped img](https://github.com/ShoyiRen/CS766_ComputerVision_Project/blob/master/wiki%20imgs/cropped_img.png)   Figure 5

![Subdibide](https://github.com/ShoyiRen/CS766_ComputerVision_Project/blob/master/wiki%20imgs/subdivide.png)   Figure 6

### 6. Get the feature vector
The way to get the feature vector from Figure 6 is quite simple. We sum up the intensity of pixels in each cells, and then get a 15-D vector. Afterwards, we do the L1-normalization to that vector to get our 15-D feature. The feature we get from this example image is showed in Figure 7

![Descriptor](https://github.com/ShoyiRen/CS766_ComputerVision_Project/blob/master/wiki%20imgs/descriptor.png)   Figure 7

For considering headpose, we directly concatenated the 3-D headpose information after the 15-D feature to get a 18-D feature.

Note:Figure 3,5,6,7 are got by screenshots, so those qualities may be not as good as others.

[Back to Home](https://github.com/ShoyiRen/CS766_ComputerVision_Project/wiki)