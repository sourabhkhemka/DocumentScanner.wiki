# Scan

RScan provides three different scan modes,
* GCMODE
* RMODE
* SMODE

> **GCMODE** uses high pass filter (hpf) followed by white point & black point select. This mode is best suited to scan documents that don't contain images. hpf ensures that output image only contains the information written on the document and it eliminates most of the background color like color of the sheet of paper as well as noise such as shadow is also taken care of to a great extent. 

> **RMODE** uses black point select followed by white point select to ouput scanned documents. RMODE acheives the famous magic color effect

> **SMODE** outputs black & white scanned image. SMODE uses LAB color space to sort of binarize the scanned image as the output image from SMODE primarily contains pixels of value 0 & 255 only

First lets get an intution about white-point and black-point select operations which seem to be the backbone of whole project. After that I will write in brief about the high pass filter followed by detailed explanation on how these processing techniques are implemented using OpenCV.

### Black-Point

### White-Point
