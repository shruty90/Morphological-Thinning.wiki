Welcome to the Morphological-Thinning wiki!

###Morphological thinning- An Image Processing Module in C.   
####matlab equivalent :bwmorph(img,'thin','inf');   
Function declaration: unsigned char** MorphThinning(unsigned char **,int width,int height)  
  
The function has three inputs:  
1.Unsigned char type input (PBM) binary image( where the background is white (0) and foreground is black(1) )  
2.the width of the image  
3.the height of the image  
Two conditional checks are performed (which are logical operations).Please [refer the Mathworks website] (http://www.mathworks.com/help/images/ref/bwmorph.html) and [further, this IEEE paper] (http://www.uel.br/pessoal/josealexandre/stuff/thinning/ftp/lam-lee-survey.pdf) for condition checks.       
In brief, the foreground image pixels are shortlisted.A 4x4 image mask is overlapped over these pixels and its neighbors are observed and certain logical operations are performed.If the result of the logical operations results in 'true' the value of the central pixel is made 0.    
The procedure continues (the while condition check in the code takes care of this)till it erodes the boundaries of the foreground object except the pixels at the end of lines.As a result, only the edge of the foreground remains.  
The output image is a thinned (1 pixel thick edge) image.

Alternatively, A PGM image that is thresholded can be fed as the input to this module. Care has to be taken while changing the pixel representation for the background and the foreground of the image.  
Also, the while condition can be changed if the user does not want a 1 pixel thick thinning.
This module can be added to a project that can read and write a PBM file or PGM file that is thresholded.  
Don't forget to include the header file/s while using it in a VS project.

#####Disclaimer:I have only ported the code with slight modifications from [MATLAB](http://www.mathworks.com/matlabcentral/fileexchange/27291-thinning-image) to C, and have not included any image processing libraries.





