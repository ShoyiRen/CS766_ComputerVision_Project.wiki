# 1. Motivation
The problem of estimating human gaze from eye appearance is regarded as mapping high-dimensional features to low-dimensional target space. And it is a challenging problem in computer vision to accurately estimate gazes from face images, which often do not provide fine and detailed features for eyes and geometry information for head pose. In this project, we would like to use some traditional methods like kNN, support vector regression and linear regression as baseline experiments to estimate gaze information from eye appearance images. After this, we also want to compare and analyze the performances of these methods, to get a better idea of this problem. In the meanwhile, we are also interested in whether head pose information will be beneficial to estimate gaze, which motivates us to do several pairs of contrast experiments between using head pose or not. 

You can find codes in the [code page](https://github.com/ShoyiRen/CS766_ComputerVision_Project).
# 2. Approach
The feature used in our work is the one in [Lu 2011](http://ieeexplore.ieee.org/abstract/document/6126237/), which is a 15-D appearance feature for each eye image. You can go to the [this page](https://github.com/ShoyiRen/CS766_ComputerVision_Project/wiki/Approach) to see the details of feature extraction.

In [Lu 2011](http://ieeexplore.ieee.org/abstract/document/6126237/), the author used Adaptive Linear Regression(ALR) to do the training, which includes some work of solving covex optimization problem to determine parameters. The number of training samples in that paper is never larger than 35, so this can be valid. However, in this project, we would like to take advantages of the relatively large training dataset in the MPIIGaze. As a result, if we insist on using ALR, the time consumption will be quite high. Taking this into consideration, we choose to use the training method that are suitable for large dataset, such as SVR, LR and kNN.

# 3. Implementation
We use the MATLAB to implement the approach. Please go to [this page](https://github.com/ShoyiRen/CS766_ComputerVision_Project/wiki/Implementation) to see other details about our implementation.

# 4. Result
In [this page](https://github.com/ShoyiRen/CS766_ComputerVision_Project/wiki/Result), we give the results of different kinds of training methods, and we also do some visualizations to compare the prediction and the ground truth.  

# 5. Discussion
This 15-D appearance feature is applied in many research work about gaze estimation, such as[Yu 2016](http://www.cv-foundation.org/openaccess/content_cvpr_2016/html/Yu_Learning_Reconstruction-Based_Remote_CVPR_2016_paper.html). From our work, we can find the SVR method yields the better result using this kind of features, and the simple concatenation of head pose information does help. However, one potential probelm is that the extraction of features relies on the quality of the eye image. If the eye image is not clear or of low resolution, the procudure of template matching may not crop the eye region well. As a result, to make the performance more robust, it is necessary to handle the problem of low image quality.

And, we believe that some complex methods may give better results. You can go to Yunyang's webpage to see the work about HOG+LBP and CNN.

In this project, Zeping is responsible to do the feature extraction, SVR work, LR work, ALR analysis and the construction of this webpage. Minzhen also helps to do the feature extraction, and she completes the kNN and visualization. 

# 6. Reference
[1][Lu, F., Sugano, Y., Okabe, T., & Sato, Y. (2011, November). Inferring human gaze from appearance via adaptive linear regression. In Computer Vision (ICCV), 2011 IEEE International Conference on (pp. 153-160). IEEE.](http://ieeexplore.ieee.org/abstract/document/6126237/)

[2][Chaudhury, K. N., & Dabhade, S. D. (2016). Fast and provably accurate bilateral filtering. IEEE Transactions on Image Processing, 25(6), 2519-2528.](https://arxiv.org/abs/1603.08109)

[3][Appearance-based Gaze Estimation in the Wild, X. Zhang, Y. Sugano, M. Fritz and A. Bulling, Proc. of the IEEE International Conference on Computer Vision and Pattern Recognition (CVPR), June, p.4511-4520, (2015)](https://arxiv.org/abs/1504.02863)

[4][MPIIGaze Dataset](https://www.mpi-inf.mpg.de/departments/computer-vision-and-multimodal-computing/research/gaze-based-human-computer-interaction/appearance-based-gaze-estimation-in-the-wild-mpiigaze/)

[5][Yu, P., Zhou, J., & Wu, Y. (2016). Learning Reconstruction-Based Remote Gaze Estimation. In Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition (pp. 3447-3455).
](http://www.cv-foundation.org/openaccess/content_cvpr_2016/html/Yu_Learning_Reconstruction-Based_Remote_CVPR_2016_paper.html)