#Tipo Multiple Runs.

The Multiple Runs type has various model execution strategies, that can be used by the modeler
to compare the results of a model and analyze it's behaviour in different scenarios.

## Output:
It returns a MultipleRuns table with the results:
- simulations A table with the Model instances after the simulation. It is indexed by numbers according to the execution order.
- parameters A table with parameters used to instantiate the model in this simulation.

### Examples:
- Complete Example:

![](http://i.imgur.com/yZztLLV.png)
![](http://i.imgur.com/XD9q3Zv.png)

- Factorial Example:

![](http://i.imgur.com/jKchRK9.png)

This should run the model 2*66 times to test all the possibilities for the parameters quantity times.
- Repeated Example:

[]!(http://i.imgur.com/7Zm3qG1.png)
[]!(http://i.imgur.com/UVu40Bj.png)

 This should run the model 10 times with the same parameters.
- Sample Example:

![](http://i.imgur.com/nkuPo7q.png)

 This should run the model 5 times selecting random values from the defined parameters
 (if they are choice, otherwise use the only available value).
- Selected Example:

![](http://i.imgur.com/XKXiliY.png)

#### Parameters
- quantity: Quantity of runs that must be executed with the same parameters. The default value is 1.
- model: The Model to be instantiated and executed several times.
- parameters: A table with the parameters to be tested. These parameters must be a subset
of the parameters of the Model with a subset of the available values.
- output: An optnional user defined funtion that receives a defined and tested Model, which is executed after each simulation. Useful if the modeler wants to save the results of each of the multiple runs of the model.
- Additional functions: The type also supports additional user-defined fucntions, such as output() that receives a Model instance after each simulation, to be created and passed as parameters to the multiple runs type. They may have any name the modeler chooses.
- folderName: Name or file path of the folder where the simulations output will be saved.
- strategy: Strategy to be used when testing the model. See the list below:

Strategies:
- "factorial"  Simulate the Model with all combinations of the argument parameters. 
- "repeated"  Simulate the Model a given number of times with the defined parameters.
- "sample"  Run the model with a random combination of the possible parameters & parameters.
- "selected"  This should test the Model with a given set of parameters values. In this case, the argument parameters must be a named table, where each position is another table describing the parameters to be used in such simulation.