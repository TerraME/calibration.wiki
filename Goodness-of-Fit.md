#Goodness of Fit metrics.#

`The Calibration package contains some goodness of fit metrics, which are used to verify the accuracy of a model simulation, by comparing it to real data or other reference data. In addition to simple metrics to compare two, discrete or continuous, cellular spaces cell by cell, the method proposed in Costanza's paper (Costanza, R, 1989) was also implemented.

`The Calibration package contains some goodness of fit metrics, which are used to verify the accuracy of a model simulation, by comparing it to real data or other reference data. The package provides simple cell by cell metrics, which can be used for discrete and continuous data. It also provides a multi-level comparison, proposed by Constanza (Constanza, R, 1989).`

 In this method, two cell spaces are initially compared cell by cell inside a 1x1 square representing a pixel, and the percentage difference is calculated, but every next step the squares dimensions are doubled.  For example, in the next step, each 2x2 dimension square would be considered as a single pixel in the cellular spaces, and the percentage differences between those pixels will be compared again.

`In Constanza's method, the percentage difference between the cell spaces is calculated. Initially this difference is calculated by a 1x1 pixel window, but after each iteration, the window area is doubled. In the image below, a 2x2 window comparison can be seen.`

![](http://i.imgur.com/Pk9UE29.png)
_Comparing two cellular spaces considering a 2x2 pixel._

At the end of the process all the different percentages are considered for the final fitness value, giving higher priority to those originating from smaller pixels comparison. The goal of the process is to consider the proportions between the data during the evaluation of a model. For example, in a deforestation model, besides the positions of the deforested regions, the deforested area ratios by district would be considered in assessing the accuracy of a model.

`At the end of this process, all the different percentages calculated are considered for the final fitness value. A higher priority is given for those differences calculated from smaller windows.`

`The goal of this process is to consider the proportions between the data during the evaluation of a model. For example, in a deforestation model we want to consider both the precise positions of deforested regions and the deforested area ratios of different districts when assessing the accuracy of a model.`


#PixelByPixel Metric.#

Compares two CellularSpace pixel by pixel and returns a number with the average precision between the values in each cell of both CellularSpace. This precision is either 1 or 0, it's 1 if both values are equal and 0 if they aren't. If both maps are equal, the final result will be 1.

`Compares two CellularSpace objects pixel by pixel, and returns a number with the average precision value. This precision is a value between 0 and 1. Two identical pixel maps, when compared, should return a value of 1.`

### If the cellular spaces are continuous:
The difference is calculated by subtracting the value of a cell in the first cellular space,
with the value of the same cell in the second cellular space. 
And the precision of each cell is (1 - difference).
The final result is the sum of the precisions divided by the number of cells

`We compare two cells by calculating the absolute difference between them. The precision of a cell is 1 minus this difference. The final result for the map is the sum of the precision by all cells, divided by the number of cells.`

### If the cellular spaces are discrete:
This precision is either 1 or 0, it's 1 if both values are equal and 0 if they aren't equal.
The final result is the sum of the precisions divided by the number of cells in the CelluarSpace.
in the CelluarSpace.

`The precision between two cells is 1 if the value of both cells is equal, and 0 otherwise. The 
total precision for the maps is the sum of the cell precisions, divided by the number of cells`


Parameters:
- cs1 First Cellular Space.
- cs2 Second Cellular Space.
- attribute1 attribute from the first cellular space that should be compared.
- attribute2 attribute from the second cellular space that should be compared.
- continuous boolean that indicates if the model is continuous
(default: false, discrete model).

![](http://i.imgur.com/8QAcvoN.png)

#MultiLevel Costanza Metric#
- Compares two CelluarSpace according to the calibration method described in Costanza's
paper and returns a number with the average precision between the values of both CelluarSpace.

Parameters:
 A table with the described values.
- cs1 First Cellular Space.
- cs2 Second Cellular Space.
- attribute An attribute present in both cellular space, which values should be compared.
- continuous Boolean that indicates if the model to be calibrated is continuous.
- graphics Boolean argument that indicates whether or not to draw a Chart with each square fitness.
(Default = False, discrete model).

![](http://i.imgur.com/U8a707z.png)
***

Costanza paper: http://1drv.ms/1LI8Fvb