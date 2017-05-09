# Result
## Comparison of training methods
### 1. kNN
The kNN method is based on the matlab function 'knnsearch'. The mean error and the standard deviation of this method is:

| |leave one person out |ten-fold cross validation|
|---|---|---|
|without headpose|7.64 ± 3.97 |7.47 ± 3.98|

Here adding head pose when using kNN method will not help according to our experiments, and one possible reason is as follows. The way we consider the head pose it to directly concatenate it to the 15-D feature. However, the head pose and the 15-D feature may be not in the same scale. As a result, directly calculating the Euclidean distance between 18-D features when applying kNN is not reasonble. In other words, if we want to apply head pose to the kNN method, we need to search for another measure of the distance between 18-D features, which may be done in our future work.

### 2.Linear Regression 
This is a quite simple method since it is related to the matrix opertaion. The result of it is:

| |leave one person out |ten-fold cross validation|
|---|---|---|
|without headpose|7.32 ± 3.82 |7.07 ± 3.70|
|with headpose|7.33 ± 3.82 |7.04 ± 3.68|

As we can see here, although we try to add head pose, it does not give obvious improvements to the performance. We believe that this is due to the linear method. In other word, the head pose may help increase the performance in non-linear way, so the LR method can not handle it well.

### 3. Support vector Regrssion
In this method, we use the 'rbf' kernel in matlab function 'fitrsvm' to handle non-linear problem, and the result is:

| |leave one person out |ten-fold cross validation|
|---|---|---|
|without headpose|7.30 ± 3.91 |6.95 ± 3.76|
|with headpose|7.20 ± 3.85 |6.64 ± 3.64|

This method is better than the previous two from the perspective of mean error. And, the addition of head pose gives obvious improvements since it can handle non-linear case better.


### 4. Simplified ALR(Adaptive linear regrssion)
The ALR is the method used in [Inferring human gaze from appearance via adaptive linear regression](http://ieeexplore.ieee.org/abstract/document/6126237/). As we have said before, it is not suitable to handle large dataset since it needs to solve the convex optimization problem to decide parameters and weights. However, if we presuppose those parameters as that showed in the paper and only use 1/4 dataset, it will only do optimization work to decide weights. In this situation, it will return a comparable result with twice long time as SVR. So, if the time is not taken into consideration, the ALR methods may yield a better result.

### 5. Visualization
Here we show some results we get using the image in the [MPIIGaze](https://www.mpi-inf.mpg.de/departments/computer-vision-and-multimodal-computing/research/gaze-based-human-computer-interaction/appearance-based-gaze-estimation-in-the-wild-mpiigaze/). To draw the result, we change the 2-D prediction back to the 3-D space and project it onto the x-y plane.

In the following images:

 green line: groudtruth

 red line: Support Vector Regression(SVR)

 blue line: Linear Regression(LR)

 yellow line: k-Nearest-Neighbor(kNN)

![result4](https://github.com/ShoyiRen/CS766_ComputerVision_Project/blob/master/result/4.png)
![result5](https://github.com/ShoyiRen/CS766_ComputerVision_Project/blob/master/result/5.png)
![result11](https://github.com/ShoyiRen/CS766_ComputerVision_Project/blob/master/result/11.png)

![result15](https://github.com/ShoyiRen/CS766_ComputerVision_Project/blob/master/result/15.png)
![result19](https://github.com/ShoyiRen/CS766_ComputerVision_Project/blob/master/result/19.png)
![result23](https://github.com/ShoyiRen/CS766_ComputerVision_Project/blob/master/result/23.png)

You can find some more results [here](https://github.com/ShoyiRen/CS766_ComputerVision_Project/tree/master/result)

[Back to Home](https://github.com/ShoyiRen/CS766_ComputerVision_Project/wiki)

