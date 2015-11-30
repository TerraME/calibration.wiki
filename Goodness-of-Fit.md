#Goodness of Fit metrics.#

The Calibration package contains some goodness of fit metrics, that can be used to verify the accuracy of a model simulation when compared to real data or other reference data. In addition to simple metrics to compare two discrete or continuous cellular spaces cell by cell, the method proposed in Costanza's paper (Costanza, R, 1989) was also implemented.

 In this method, two cell spaces are initially compared cell by cell inside a 1x1 square representing a pixel, and the percentage difference is calculated, but every next step the squares dimensions are doubled.  For example, in the next step, each 2x2 dimension square would be considered as a single pixel in the cellular spaces, and the percentage differences between those pixels will be compared again.

![](http://i.imgur.com/Pk9UE29.png)
_Comparing two cellular spaces considering a 2x2 pixel._

At the end of the process all the different percentages are considered for the final fitness value, giving higher priority to those originating from smaller pixels comparison. The goal of the process is to consider the proportions between the data during the evaluation of a model. For example, in a deforestation model, besides the positions of the deforested regions, the deforested area ratios by district would be considered in assessing the accuracy of a model.

#PixelByPixel Metric.#

 Compares two CelluarSpace pixel by pixel and returns
a number with the average precision between the values in each cell of both CelluarSpace.
This precision is either 1 or 0, it's 1 if both values are equal and 0 if they aren't.
If both maps are equal, the final result will be 1.

If the cellular spaces are continuous:
The difference is calculated by subtracting the value of a cell in the first cellular space,
with the value of the same cell in the second cellular space. 
And the precision of each cell is (1 - difference).
The final result is the sum of the precisions divided by the number of cells

If the cellular spaces are discrete:
This precision is either 1 or 0, it's 1 if both values are equal and 0 if they aren't equal.
The final result is the sum of the precisions divided by the number of cells in the CelluarSpace.
in the CelluarSpace.

Parameters:
- cs1 First Cellular Space.
- cs2 Second Cellular Space.
- attribute1 attribute from the first cellular space that should be compared.
- attribute2 attribute from the second cellular space that should be compared.
- continuous boolean that indicates if the model is continuous
(default: false, discrete model).

`
import("calibration")
local cell = Cell{a = 0.8, b = 0.7}
local cs = CellularSpace{xdim = 10, instance = cell}
pixelByPixel(cs, cs, "a", "b")
`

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

>
import("calibration")
local cs = CellularSpace{
			database = file("Costanza.map", "calibration"),
			attrname = "Costanza"
		}
local cs2 = CellularSpace{
				database = file("Costanza2.map", "calibration"),
				attrname = "Costanza"
		}
multiLevel{cs1 = cs, cs2 = cs2, attribute = "Costanza", continuous = false, graphics = true

***

Costanza paper: http://1drv.ms/1LI8Fvb