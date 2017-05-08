# MATLAB Implementation
## Feature Extraction

We have introduced the details of feature extraction in [Approach](https://github.com/ShoyiRen/CS766_ComputerVision_Project/wiki/Approach) part. In practice, the gaze and head pose informations are extracted from the data set together with the features. 

## Set Building
The [MPIIGaze](https://www.mpi-inf.mpg.de/departments/computer-vision-and-multimodal-computing/research/gaze-based-human-computer-interaction/appearance-based-gaze-estimation-in-the-wild-mpiigaze/) dataset is quite large, so it is too expensive to do experiment on the intergratd dataset. Specefically, we randomly choose 1500 features per eye per person. As a result, the set we used is about 1500x2x15 = 45000 large. (Note: person 13 only has 1498 images per eye in MPIIGaze).

In addition, there are two other things to do before the training expreiment. 
1. Since we have flipped the right eye image horizontally, we also need to flipped the horizontal coordinate of gaze and pose information of right eye images.
2. For the work of gaze estimation, usually 2D gaze is used rather than 3D gaze. So we transform the gaze information using the following formula.
Note that the gaze in the dataset is L2-normalized.

![2D gaze](https://github.com/ShoyiRen/CS766_ComputerVision_Project/blob/master/wiki%20imgs/2Dgaze.png) (*)

## Experiment
Here we take two kind of experiments
### Leave one person out
The MPIIGaze dataset has the eye images for 15 people. In this experiment, we take one person as test and others as training, then do this 15 times iteratively.
### Ten-fold cross validation
For this part, we need to first randomize the order of those 45000 features and divided them into ten groups as evenly as possible. Then take one group as test and others as training and do this 10 times iteratively

## Error estimation
From the Equation (*), we can get that 

![xyz](https://github.com/ShoyiRen/CS766_ComputerVision_Project/blob/master/wiki%20imgs/xyz.png)

then, using the definition of dot product, we can get that 

![cosine_theta](https://github.com/ShoyiRen/CS766_ComputerVision_Project/blob/master/wiki%20imgs/cosine_theta.png)

where g for groundtruth and p for predicted result, and r = 1. 

As a result:

![theta_d](https://github.com/ShoyiRen/CS766_ComputerVision_Project/blob/master/wiki%20imgs/theta_d.png)

[Back to Home](https://github.com/ShoyiRen/CS766_ComputerVision_Project/wiki)