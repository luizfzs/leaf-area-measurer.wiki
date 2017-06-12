## Getting to know the software
The application has the goal to need as few human intervention as possible and to achieve it, there are some pre-defined rules.
* The *data* directory is the workspace, so the analysis is done over the files inside it
* The *data* directory (and subdirectories) **must** contain at least one area template
* The *data* directory can have subdirectories, that will be analyzed by its own
* If a subdirectory does not have an area template, the application will use the area template from the closest preceding subdirectory

## Area Template
The area template plays an important role on the analysis. Currently the only shape supported is a rectangle (a Post-It works well). It is important that the shape is of a very contrasting color from the background e.g. pink template over a white paper, so it is easily identified. The area template image name has to be in the following format: **area-template-XXmmxYYmm.jpg** (or png), where XX and YY are the dimensions (no dots or commas allowed here). This step is done so the application can have a area measurement of each pixel on the leaves' images. For example, if the area template has dimensions of 100mm by 100mm and has 10000 pixels on the image containing the leaves, each pixel of the leaves' areas will measure 1mm², thus the leaves' areas can be measured. 

## Images of leaves
The images of leaves must be either **.jpg** or **.png** and may have any name, except *area-template-*. These images **must** also contain the area template (e.g. the Post-It). 

## Measurement
Each processed image will produce a text file with the same name and the area obtained, being further used to generate the directory statistics file, with the name of the directory + *.txt*. The contents of the directory statistics file has the following format:
> image1,12.34
> 
> image2,12.45

Here *image1* and *image2* represents the two *image files processed*, while *12.34* and *12.45* represent the *measured area from the files*, respectively. Since the directory file is CSV (comma-separared value) format, it can be imported to any spreadsheet software. 