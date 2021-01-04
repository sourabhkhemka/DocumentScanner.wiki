RMODE which gives the famous "magic color" effect is achieved using black point selection followed-by white point selection.

Now, to obtain an awesome black & white scanned image we will perform some **processing stuffs on image outputed by the RMODE** after converting it to **LAB color space** (mind that I'm not talking about talking about simply changing scanned image obtained from RMODE into grayscale mode ! its something much better !). I have named this mode as **SMODE**.

Firstly, we will convert the output of RMODE from RGB to LAB using `cv2.cvtColor` in Python & `Imgproc.cvtColor` in Java.

Now, split the three L,A & B channels of image using `cv2.split` in Python & `Core.split` in Java. In Java L, A & B channels are stored in an ArrayList whereas the three channels are stored in three different numpy arrays in Python.

Now, subtract the **A** channel from **L** channel and store it in a new Mat object pointed by instance **subA** and also subtract the **B** channel from **L** channel and store it in **subB**. 

The two instances subA & subB are added and stored back in the instance processedImg. SMODE implementation successful !

***Following lines of code implement these operations:***
```
List <Mat> lab = new ArrayList<>();
Mat subA = new Mat();
Mat subB = new Mat();

/* NOTE: processedImg is the image obtained from RMODE */

Imgproc.cvtColor(processedImg, processedImg, Imgproc.COLOR_BGR2Lab);
Core.split(processedImg, lab);

Core.subtract(lab.get(0), lab.get(1), subA);
Core.subtract(lab.get(0), lab.get(2), subB);

Core.add(subA, subB, processedImg);
```

**Note** that subA & subB are of type **CvType.CV_8UC1** _i-e_ they are single channel images just like a grayscale image and when these two are added together and stored back in processedImg, processedImg also now becomes a single channel image of type CvType.CV_8UC1. Hence, the output image of SMODE is a grayscale image (yet it looks more like a binarized image).

### Example of SMODE:

**Input image :**

[[https://github.com/sourabhkhemka/DocumentScanner/blob/main/wiki_images/INPUT.jpg]]


**Output image after processing in SMODE :**

[[https://github.com/sourabhkhemka/DocumentScanner/blob/main/wiki_images/SMODE.jpg]]