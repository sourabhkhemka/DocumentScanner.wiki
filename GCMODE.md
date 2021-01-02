Very often we scan documents like purchase invoice, class notes, books, office documents etc. and such documents account for the majority of scanning we do. Such documents mostly contain characters, alphabets, numbers, diagrams (printed or hand-written) and less often they contain pictures.

When a document's image is passed through a high pass filter; sentences, characters, numbers, diagrams printed on the sheet of paper pass through the filter whereas low frequency contents like shadow, color of the sheet of paper, etc are filtered out. Long story short, high pass filter allows features of the images that have well defined boundaries to pass through it. 

Using high pass filter subsequently followed by white point selection & black point selection, outputs very soothing scanned images of documents and I have named this scanning technique as the **GCMODE** (_"GC" in the name "GCMODE" has no technical significance_). Firstly, I'll be talking about how to implement a high pass filter using OpenCV and then on how the GCMODE works.

## High Pass Filter

**High Pass Filter can be designed with help of low pass filter (LPF) functions (eg: average filter, Gaussian filter) of OpenCV**. Subtracting output of a low pass filter from the input image itself, gives high pass filtered (HPF) image as the final output. Following representation makes the things clear,
> HPF(img) = img - LPF(img)

Now, I'll be talking about how to actually implemented the HPF in Python as well as in Java. Even though the implementation of HPF in both languages are based on the same fundamentals, codes in this repo for the two languages might appear to be a bit different.

### Python

Luckily I came across the perfect Stackoverflow question to help myself out with high pass filters for images. [This question](https://stackoverflow.com/questions/50508452/implementing-photoshop-high-pass-filter-hpf-in-opencv) has pretty much everything that one needs to implement the HPF. In the given link, the question itself discusses the code to implement a HPF and the Python code in this repo is refered from things written in the question only.
```
# HIGH PASS FILTER 
blur = cv.GaussianBlur(img, (21,21), 0)

img = img - blur
img = img + 127
```
Using lower kernel size gives high pass filter with higher cutoff frequency _i-e_ very small kernels like (3,3) will only allow very high frequency features like very sharp boundaries to pass through the high pass filter whereas a using a (101,101) kernel will allow almost the complete image to pass through.

### Java

Luckily I came across the perfect Stackoverflow question to help myself out with high pass filters for images. [This post](https://stackoverflow.com/questions/50508452/implementing-photoshop-high-pass-filter-hpf-in-opencv) has pretty much everything that one needs to implement the HPF. 

In the link given above, Jason Mayo's [answer](https://stackoverflow.com/a/64302373/9112578) shows us one of the ways to implement HPF on Python. I have implemented the exact same thing on Java and the only difference is OpenCV-Java is based on `Mat` whereas in Python it uses `numpy`


**EXAMPLE of high pass filter :**

The same Stackoverflow [link](https://stackoverflow.com/questions/50508452/implementing-photoshop-high-pass-filter-hpf-in-opencv) has a perfect example of how the HPF's output will look like.


## The GCMODE

GCMODE works in three steps,
1. High Pass Filter
2. White point selection
3. Black point selection

Hence, to process an image in GCMODE, we need to execute the above operations one after other. 

**In Java**, we need to read the image in the `main` method and create an object of `Scan` class. The object for Scan class takes the image as an input to its constructor along with kernelSize, black point & white point values. Scan class contains all the methods we have discussed to scan documents. Following is the code from the `main` method,
```
public static void main(String[] args) {

    System.loadLibrary(Core.NATIVE_LIBRARY_NAME);

    Mat image = Imgcodecs.imread("C:/Users/Sourabh Khemka/Desktop/RScan/ML/dataset/data_img_078.jpg");

    Crop autoCrop = new Crop(image, 0.125f, 305);
    Mat croppedImg = autoCrop.cropImage();

    Scan scanner = new Scan(croppedImg, 51, 50, 160);
    Mat scannedImg = scanner.scanImage(Scan.ScanMode.GCMODE);
}
```
Last line in the above code snipet calls the `scanImage` method of Scan class which then processes the image in desired mode. `Crop` class helps to automatically crop the input image & will be discussed in following the sections.

Second argument of the Scan class' constructor is `kernelSize`. 
```
Scan scanner = new Scan(image, 51, 50, 160);
```
Third argument is the black point value and the fourth argument is the white point value. White point value provided in the contructor has no significance in GCMODE as **GCMODE uses a fixed value of 127 for white point**.

**Unlike the other two modes**, in GCMODE white point selection is performed before black point selection and value for white point is 127 whereas black point value needs to be provided as input to scan class' constructor.