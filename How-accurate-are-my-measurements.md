# What is Computer Vision 
Computer vision is concerned with the automatic extraction, analysis and understanding of useful information from a single image or a sequence of images. It involves the development of a theoretical and algorithmic basis to achieve automatic visual understanding.


# Which algorithms hackAIR COTS sensor uses

The hackAIR COTS sensor utilises, the following algorithms:

## Contrast limited adaptive histogram equalization(CLAHE)
The histogram equalization is a method in image processing of contrast adjustment using the image’s histogram. This method usually increases the global contrast of many images, through transforming the original image histogram to a uniform histogram, that is, trying to make uniform the distribution intensity pixels of the image.
This procedure is based on the assumption that the image quality is uniform over all areas and one unique grayscale mapping provides similar enhancement for all regions of the image. However, when distributions of grayscales change from one region to another, this assumption is not valid. In this case, an adaptive histogram equalization technique can significantly outperform the standard approach. In this case, the image is divided into a limited number of regions and the same histogram equalization technique is applied to pixels in each region.

## The Otsu's method for Thresholding
In image processing, segmentation is often the first step to pre-process images to extract objects of interest for further analysis. Segmentation techniques can be generally categorized into two frameworks, edge-based and region based approaches. As a segmentation technique, Otsu’s method is widely used in pattern recognition, document binarization, and computer vision. In many cases Otsu’s method is used as a pre-processing technique to segment an image for further processing such as feature analysis and quantification. Otsu’s method searches for a threshold that minimizes the intra-class variances of the segmented image and can achieve good results when the histogram of the original image has two distinct peaks, one belongs to the background, and the other belongs to the foreground or the signal. 
The Otsu’s threshold is found by searching across the whole range of the pixel values of the image until the intra-class variances reach their minimum. As it is defined, the threshold determined by Otsu’s method is more profoundly determined by the class that has the larger variance, be it the background or the foreground. As such, Otsu’s method may create suboptimal results when the histogram of the image has more than two peaks or if one of the classes has a large variance.

## Moore-Neighbourhood-Tracing Algorithm

One method of finding and analysing the connected components of an image is to scan that image, in some manner until a border pixel of a component is found and subsequently to trace the boundary of P until the entire boundary is obtained. The boundary thus obtained can be stored as a doubly linked circular list of pixels or as a polygon of the boundary of the pixels in question. Such procedures are generally termed contour tracing. There is frequently no standard formal definition given of the boundary of a connected pattern. In practice, the boundary is what seems appropriate as the boundary to humans and algorithms are judged in accordance to how well they agree with human perception. However, in order to make more precise statements about our algorithms there are two useful definitions of “border” points which are intimately related to the boundary. We say that a black pixel of   is a 4-border point if at least one of its 4-neighbours is white. We say that a black pixel of   is an 8-border point if at least one of its 8-neighbours is white.
The proposed algorithm for the hackAIR COTS sensor, implements the Moore-Neighbourhood-Tracing algorithm, which is presented is the following section.

## Additional Algorithms
Due to the complicated nature of the following algorithms and the writer's desire not to include any mathematical equations in the present wiki, those algorithms will only be mentioned by name, and the curious reader is welcomed for further research on the algorithms below.

1. Boundary Extraction
2. Region Filling
3. Extraction of Connected components