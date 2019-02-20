                                          
## Python Deep Learning

**Name**: Rahul Reddy Yerva

**Student ID**: 16231559


**1.)Implementing Naïve Bayes method using scikit-learn libraryUse iris dataset available in https://umkc.box.com/s/pm3cebmhxpnczi6h87k2lwwiwdvtxyk8Use cross validation to create training and testing partEvaluate the model on testing part?**


**Objective**:- To Implement Naïve Bayes method using scikit-learn library Use iris dataset 

**Approach:-** Here we are using the Naive Bayes method method on given iris dataset .i.e we are implementing P(A|B) = (P(B|A)*P(A)) / P(B) algorithm to determine the accuracy of the test data.

**Workflow:-**
![](https://github.com/rahulyerva/Python_ICP_4/blob/master/Screenshots/1.JPG)

![](https://github.com/rahulyerva/Python_ICP_4/blob/master/Screenshots/1-o.JPG)

**Conclusion:-** Hence the train accuracy is approximately 0.5 and test accuracy is approximately 0.93.


**2.) Implement linear SVM method using scikit libraryUse the same dataset above Which algorithm you got better accuracy? Can you justify why?**

**Objective**:- To implement linear SVM method using scikit library using the same data set and to determine which algorithm is accurate.

**Approach:-**
Here we are using the SVM method on given iris dataset .i.e we are drawing an linear line between the two classes such that there is a maximum perpendicular distance from the linear line between two classes using SVM method and then classifiying the test data and then we determine the accuracy of the test data.

**Workflow:-**

![](https://github.com/rahulyerva/Python_ICP_4/blob/master/Screenshots/2.JPG)

![](https://github.com/rahulyerva/Python_ICP_4/blob/master/Screenshots/2-o.JPG)

**Conclusion:-**
Hence using SVM the train accuracy is 0.59 and test accuracy is 0.9

**3.) use the SVM with RBF kernel on the same dataset. How the result changed?**

**Objective**:- To implement linear SVM with RBF method using scikit library using the same data set and to determine which algorithm is accurate.

**Approach:-**Here we are using the SVM method with RBF(Radial Basis Function) on given iris dataset .i.e we are using Gaussian RBF Kernel method between the two classes using SVM with RBF method and then classifiying the test data and then we determine the accuracy of the test data.

**Workflow:-**

![](https://github.com/rahulyerva/Python_ICP_4/blob/master/Screenshots/3.JPG)

![](https://github.com/rahulyerva/Python_ICP_4/blob/master/Screenshots/3-o.JPG)

**Conclusion:-**
Here using the SVM using RBF method we are getting train accuracy as 0.903 approximately and test accuracy as 0.96 approx.

**In comparision with both rbf kernel svm is always MORE ACCURATE than linear svm.**

Using the Occam’s Razor  principle, prefer the simplest solution to your problem. Linear SVM is much faster to train that a nonlinear (like the RBF kernel), so the performance can greatly improve. If your data has already lots of features, or you know that it’s linearly separable, most of the times there’s no reason to use non linear kernels.

However, if you analyze the performance of the linear case and the cross validation error isn’t low as you wanted, try the non linear kernels. The kernel trick in SVMs just maps the features of your dataset to a higher dimension space where the data is linearly separable.The iris data is having lot of features so RBF kernel is having high accuracy




