#1.4 Goodness of Fit metrics.#

The Calibration package contains some goodness of fit metrics, that can be used to verify the accuracy of a model simulation when compared to real data or other reference data.

In addition to simple metrics to compare two discrete or continuous cellular spaces cell by cell, the method proposed in Costanza's paper (Costanza, R, 1989) was also implemented. In this method, two cell spaces are initially compared cell by cell inside a 1x1 square representing a pixel, and the percentage difference is calculated, but every next step the squares dimensions are doubled. For example, in the next step, each 2x2 dimension square would be considered as a single pixel in the cellular spaces, and the percentage differences between those pixels will be compared again.

At the end of the process all the different percentages are considered for the final fitness value, giving higher priority to those originating from smaller pixels comparison. The goal of the process is to consider the proportions between the data during the evaluation of a model. For example, in a deforestation model, besides the positions of the deforested regions, the deforested area ratios by district would be considered in assessing the accuracy of a model.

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
multiLevel{cs1 = cs, cs2 = cs2, attribute = "Costanza", continuous = false, graphics = true}