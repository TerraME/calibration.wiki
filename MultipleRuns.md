#1.2 Tipo Multiple Runs.

The Multiple Runs type has various model execution strategies, that can be used by the modeler
to compare the results of a model and analyze it's behaviour in different scenarios.

## Output:
It returns a MultipleRuns table with the results:
- simulations A table with the Model instances after the simulation. It is indexed by numbers according to the execution order.
- parameters A table with parameters used to instantiate the model in this simulation.

### Examples:
- Complete Example:

>
import("calibration")
local MyModel = Model{
	x = Choice{-100, -1, 0, 1, 2, 100},
	y = Choice{min = 1, max = 10, step = 1},
	finalTime = 1,
	init = function(self)
		self.timer = Timer{
			Event{action = function()
				self.value = 2 * self.x ^2 - 3 * self.x + 4 + self.y
			end}
	}
	end
}
c = MultipleRuns{
	model = MyModel,
	strategy = "sample",
	quantity = 5,
	parameters = {
		x = Choice{-100, -1, 0, 1, 2, 100},
		y = Choice{min = 1, max = 10, step = 1},
		finalTime = 1
 	},
	output = function(model)
		return model.value
	end,
	additionalFunction = function(model)
		return model.value/2
	end
}

- Factorial Example:

>
MultipleRuns{
	model = MyModel,
	strategy = "factorial",
	parameters = {
		water = Choice{min = 10, max = 20, step = 1},
 		rain = Choice{min = 10, max = 20, step = 2},
		finalTime = 1
	},
	quantity = 2
}

This should run the model 2*66 times to test all the possibilities for the parameters quantity times.
- Repeated Example:

>
local RainModel = Model{
	water = Choice{min = 0, max = 100},
	rain = Choice{min = 0, max = 20},
	init = function(self)
		self.timer = Timer{
			Event{action = function()
				self.water = self.water + (self.rain - 150)
			end}
	}
	end
}
r = MultipleRuns{
	model = RainModel,
	strategy = "repeated",
	parameters = {water = 10, rain = 20, finalTime = 1},
	quantity = 10,
}

 This should run the model 10 times with the same parameters.
- Sample Example:

>
MultipleRuns{
	model = MyModel,
	strategy = "sample",
	parameters = {
		water = Choice{min = 10, max = 20, step = 1},
 		rain = Choice{min = 10, max = 20, step = 2},
		finalTime = 10,
	},
	quantity = 5
}

 This should run the model 5 times selecting random values from the defined parameters
 (if they are choice, otherwise use the only available value).
- Selected Example:

>
x = MultipleRuns{
	model = RainModel,
	strategy = "selected",
	parameters = {
		scenario1 = {water = 10, rain = 20, finalTime = 10},
 		scenario2 = {water = 5, rain = 10, finalTime = 10}
	}
}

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
1. "factorial"  Simulate the Model with all combinations of the argument parameters. 
2. "repeated"  Simulate the Model a given number of times with the defined parameters. & model.
3. "sample"  Run the model with a random combination of the possible parameters & parameters.
4. "selected" & This should test the Model with a given set of parameters values. In this case,
the argument parameters must be a named table, where each position is another table describing
the parameters to be used in such simulation.