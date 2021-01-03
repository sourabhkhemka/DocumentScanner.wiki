Code to automatically crop the documents will be discussed in documentation's next edition.

I have uploaded the code for automatic cropping in both Python & Java languages and have named this technique as **RCrop**.

RCrop uses houghLine transform and contours in combintion to crop documents.

RCrop uses following OpenCV functionalities for its implementation:
* Bilateral filter
* Gaussian blur
* Laplacian filter
* median blur
* adaptiveThreshold
* HoughLine transform
* Contours
* Perspective transform