#Introduction#
The Calibration [package](https://github.com/TerraME/terrame/wiki/Packages) was developed, to facilitate the calibration process of environmental models, offering a complete interface to calibrate, test, and evaluate [models](https://github.com/TerraME/terrame/wiki/Models).

This tool was developed as a package for the [TerraME](https://github.com/TerraME/terrame/wiki) modelling and simulation platform, developed by INPE. This package can be used to calibrate Amazon forest deforestation models, testing the model and to compare its results with real scenarios, adjusting its parameters.

#Classes#
 A class definition was implemented for each of the [package](https://github.com/TerraME/terrame/wiki/Packages) functionalities:
***
Goodness-Of-FitMultiple-Runs, SaMDE (Self-Adaptive Mutation in the Differential Evolution), and Multiple-Runs.
***
 The [Goodness-of-Fit](https://github.com/pedro-andrade-inpe/calibration/wiki/1.1---Goodness-of-Fit) metrics evaluate the accuracy of a [model](https://github.com/TerraME/terrame/wiki/Models) when compared to a given reference. The code of the package is open-source and is available in the project page at GitHub.

 The [SaMDE](https://github.com/pedro-andrade-inpe/calibration/wiki/1.2-SaMDE) type execute the automatic calibration of a [model](https://github.com/TerraME/terrame/wiki/Models) using genetic algorithms, returning the best parametrization according to criteria defined by the user.

 The [Multiple-Runs](https://github.com/pedro-andrade-inpe/calibration/wiki/1.3-MultipleRuns) type has a variety of strategies to simulate a [model](https://github.com/TerraME/terrame/wiki/Models), allowing the modeler to compare results of different tests to analyze the behavior of a model under different scenarios.

#Usage#
 To use any of the functions and types in this [package](https://github.com/TerraME/terrame/wiki/Packages), you must first download and install this package in your terrame plataform.This package is avaliable for download on the releases tab of the git hub project.

 After downloading the .zip file, open the terrame platform, select "install new package" and choose the "calibration.zip" file. To be able to use an installed package in your programs, you must first import it using:
> import("calibration")