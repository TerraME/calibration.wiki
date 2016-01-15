#Introduction#
The Calibration [package](https://github.com/TerraME/terrame/wiki/Packages) was developed, to facilitate the calibration process of environmental models, offering a complete interface to calibrate, test, and evaluate [models](https://github.com/TerraME/terrame/wiki/Models).

This tool was developed as a package for the [TerraME](https://github.com/TerraME/terrame/wiki) modelling and simulation platform, developed by INPE. This package can be used to calibrate Amazon forest deforestation models, testing the model and to compare its results with real scenarios, adjusting its parameters.

#Classes#
 A class definition was implemented for each of the [package](https://github.com/TerraME/terrame/wiki/Packages) functionalities:
***
Goodness-Of-Fit, SaMDE (Self-Adaptive Mutation in the Differential Evolution), and Multiple-Runs.
***
 The [Goodness-of-Fit](https://github.com/pedro-andrade-inpe/calibration/wiki/1.1---Goodness-of-Fit) metrics evaluate the accuracy of a [model](https://github.com/TerraME/terrame/wiki/Models) when compared to a given reference. The code of the package is open-source and is available in the project page at GitHub.

 The [SaMDE](https://github.com/pedro-andrade-inpe/calibration/wiki/1.2-SaMDE) type execute the automatic calibration of a [model](https://github.com/TerraME/terrame/wiki/Models) using genetic algorithms, returning the best parametrization according to criteria defined by the user.

 The [Multiple-Runs](https://github.com/pedro-andrade-inpe/calibration/wiki/1.3-MultipleRuns) type has a variety of strategies to simulate a [model](https://github.com/TerraME/terrame/wiki/Models), allowing the modeler to compare results of different tests to analyze the behavior of a model under different scenarios.

#The Calibration Package#
 To illustrate the use of our package, we will use a model that simulates a fire in a forest as an example. The calibration package has classes to help with each of steps of calibrating a Model TerraME type. 

 First the fireInTheForest `Model` can be calibrated with the genetic algorithm in SaMDE. SaMDE receives some information such as the fireInTheForest `Model`, the possible range of parameters for the model arguments and a fitness function defined by the user. The fit function is used by the genetic algorithm to evaluate the model and find the result with the best fitness.

 To help in the creating of a fitness function there's the goodness-of-fit class, which implements various methods for evaluating a model result in comparison to the real world (or other reference data). These goodness-of-fit methods receive a `cellularSpace` as an argument, a TerraME useful for storing model results.
***
 A `cellularSpace` is a table of cell or agents, capable of storing arguments and interact with each other, displayed in a 2 dimensional grid.

`cellularSpace`: "A multivalued set of Cells. It can be retrieved from databases, files, or created directly within TerraME. Every Cell of a CellularSpace has an (x, y) location. The Cell with lower (x, y) represents the upper left location."

`Cell`: "A spatial location with homogeneous internal content. It is a table that may contain nearness relations as well as persistent and runtime attributes. Persistent attributes can be loaded from databases using CellularSpace, while runtime attributes can be created along the simulation."
***
 Finally, after the model has been calibrated the MultipleRuns class can be used to execute the model using different strategies and scenarios to study the model results.
 The MultipleRuns function receives a Model type, a table of possible parameters for the model, strategy for the model execution and output function, defined by the user, that receives an executed model and may be used to save and compare their results. 
 When executed, it creates a new model for each of the parameters combination defined by the selected strategy. It executes each of these model using the TerraME modeling platform, the executed model is passed to the user defined output functions so it's result can be saved.

 The MultipleRuns type returns a table indexed by the parameters names, with it's initial value in each of the instantiated models. The MultipleRuns function get can be used to return a table with the initial parameters for a single instantiated model given it's index in the execution order.
#Usage#
 To use any of the functions and types in this [package](https://github.com/TerraME/terrame/wiki/Packages), you must first download and install this package in your terrame plataform.This package is avaliable for download on the releases tab of the git hub project.

 After downloading the .zip file, open the terrame platform, select "install new package" and choose the "calibration.zip" file. To be able to use an installed package in your programs, you must first import it using:
> import("calibration")