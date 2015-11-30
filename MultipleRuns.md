2.2.2. Multiple Runs Type.
-- The Multiple Runs type has various model execution strategies, that can be used by the modeler
-- to compare the results of a model and analyze it's behaviour in different scenarios.
-- It returns a MultipleRuns table with the results.
-- @output simulations A table with the Model instances
-- after the simulation. It is indexed by numbers
-- according to the execution order.
-- @output parameters A table with parameters used to instantiate the model
-- in this simulation.
-- (If MultipleRuns
-- is executed twice with the same parameters, this table
-- will be the same, even if the simulations produce different
-- outputs. - To guarantee that, the algorithm must always call
-- forEachOrderedElement. Is it true?
-- ANSWER: Yes it's true.)
-- @usage
-- -- Complete Example:
-- import("calibration")
-- local MyModel = Model{
-- 	x = Choice{-100, -1, 0, 1, 2, 100},
-- 	y = Choice{min = 1, max = 10, step = 1},
-- 	finalTime = 1,
-- 	init = function(self)
-- 		self.timer = Timer{
-- 			Event{action = function()
-- 				self.value = 2 * self.x ^2 - 3 * self.x + 4 + self.y
-- 			end}
-- 	}
-- 	end
-- }
-- c = MultipleRuns{
-- 	model = MyModel,
-- 	strategy = "sample",
-- 	quantity = 5,
-- 	parameters = {
-- 		x = Choice{-100, -1, 0, 1, 2, 100},
-- 		y = Choice{min = 1, max = 10, step = 1},
-- 		finalTime = 1
--  	},
-- 	output = function(model)
-- 		return model.value
-- 	end,
-- 	additionalFunction = function(model)
-- 		return model.value/2
-- 	end
-- }
-- -- Factorial Example:
-- MultipleRuns{
-- 	model = MyModel,
-- 	strategy = "factorial",
-- 	parameters = {
-- 		water = Choice{min = 10, max = 20, step = 1},
--  		rain = Choice{min = 10, max = 20, step = 2},
-- 		finalTime = 1
-- 	},
-- 	quantity = 2
-- }
-- -- This should run the model 2*66 times to test all the possibilities for the parameters quantity times.
-- -- Repeated Example:
-- local RainModel = Model{
-- 	water = Choice{min = 0, max = 100},
-- 	rain = Choice{min = 0, max = 20},
-- 	init = function(self)
-- 		self.timer = Timer{
-- 			Event{action = function()
-- 				self.water = self.water + (self.rain - 150)
-- 			end}
-- 	}
-- 	end
-- }
-- r = MultipleRuns{
-- 	model = RainModel,
-- 	strategy = "repeated",
-- 	parameters = {water = 10, rain = 20, finalTime = 1},
-- 	quantity = 10,
-- }
-- -- This should run the model 10 times with the same parameters.
-- -- Sample Example:
-- MultipleRuns{
-- 	model = MyModel,
-- 	strategy = "sample",
-- 	parameters = {
-- 		water = Choice{min = 10, max = 20, step = 1},
--  		rain = Choice{min = 10, max = 20, step = 2},
-- 		finalTime = 10,
-- 	},
-- 	quantity = 5
-- }
-- -- This should run the model 5 times selecting random values from the defined parameters
-- -- (if they are choice, otherwise use the only available value).
-- -- Selected Example:
-- x = MultipleRuns{
-- 	model = RainModel,
-- 	strategy = "selected",
-- 	parameters = {
-- 		scenario1 = {water = 10, rain = 20, finalTime = 10},
--  		scenario2 = {water = 5, rain = 10, finalTime = 10}
-- 	}
-- }
-- -- This should run the model 2 times with the same parameters defined in the vector of parameters.
-- @arg data.quantity Quantity of runs that must be executed with the same parameters.
-- The default value is 1.
-- @arg data.model The Model to be instantiated and executed several times.
-- @arg data.parameters A table with the parameters to be tested. These parameters must be a subset
-- of the parameters of the Model with a subset of the available values.
-- @arg data.output An optional user-defined output function. See MultipleRuns:output().
-- @arg data.folderName Name or file path of the folder where the simulations output will be saved.
-- @arg data.strategy Strategy to be used when testing the model. See the table below:
-- @tabular strategy
-- Strategy  & Description & Mandatory arguments & Optional arguments \
-- "factorial" & Simulate the Model with all combinations of the argument parameters. 
-- & parameters, model & quantity, output, folderName \
-- "repeated" & Simulate the Model a given number of times with the defined parameters. & model,
-- quantity, parameters &
-- output, folderName \
-- "sample" & Run the model with a random combination of the possible parameters & parameters,
-- quantity, model & output, folderName \
-- "selected" & This should test the Model with a given set of parameters values. In this case,
-- the argument parameters must be a named table, where each position is another table describing
-- the parameters to be used in such simulation. &
-- model, parameters & output, folderName, quantity The Multiple Runs type has various model execution strategies, that can be used by the modeler
to compare the results of a model and analyze it's behaviour in different scenarios.
It returns a MultipleRuns table with the results.
@output simulations A table with the Model instances
after the simulation. It is indexed by numbers
according to the execution order.
@output parameters A table with parameters used to instantiate the model
in this simulation.
(If MultipleRuns
is executed twice with the same parameters, this table
will be the same, even if the simulations produce different
outputs. - To guarantee that, the algorithm must always call
forEachOrderedElement. Is it true?
ANSWER: Yes it's true.)
@usage
-- Complete Example:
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
-- Factorial Example:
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
-- This should run the model 2*66 times to test all the possibilities for the parameters quantity times.
-- Repeated Example:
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
-- This should run the model 10 times with the same parameters.
-- Sample Example:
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
-- This should run the model 5 times selecting random values from the defined parameters
-- (if they are choice, otherwise use the only available value).
-- Selected Example:
x = MultipleRuns{
	model = RainModel,
	strategy = "selected",
	parameters = {
		scenario1 = {water = 10, rain = 20, finalTime = 10},
 		scenario2 = {water = 5, rain = 10, finalTime = 10}
	}
}
-- This should run the model 2 times with the same parameters defined in the vector of parameters.
@arg data.quantity Quantity of runs that must be executed with the same parameters.
The default value is 1.
@arg data.model The Model to be instantiated and executed several times.
@arg data.parameters A table with the parameters to be tested. These parameters must be a subset
of the parameters of the Model with a subset of the available values.
@arg data.output An optional user-defined output function. See MultipleRuns:output().
@arg data.folderName Name or file path of the folder where the simulations output will be saved.
@arg data.strategy Strategy to be used when testing the model. See the table below:
@tabular strategy
Strategy  & Description & Mandatory arguments & Optional arguments \
"factorial" & Simulate the Model with all combinations of the argument parameters. 
& parameters, model & quantity, output, folderName \
"repeated" & Simulate the Model a given number of times with the defined parameters. & model,
quantity, parameters &
output, folderName \
"sample" & Run the model with a random combination of the possible parameters & parameters,
quantity, model & output, folderName \
"selected" & This should test the Model with a given set of parameters values. In this case,
the argument parameters must be a named table, where each position is another table describing
the parameters to be used in such simulation. &
model, parameters & output, folderName, quantity 
strategy: Define a estratégia a ser utilizado para as simulações do modelo:

o factorial: Testa todas as possíveis combinações de um parâmetro executando uma simulação para cada uma delas.

o repeat: Roda o modelo com os mesmos parâmetros repetidamente pela quantidade de vezes definida no parâmetro quantity.

o selected: Executa o modelo uma vez com cada uma das tabelas com possíveis combinações de parâmetros, que estiverem no parâmetro parameters.

o sample: Executa o modelo repetidamente, cada uma com parâmetros aleatórios dentro das combinações de parâmetros permitidas, pela quantidade de vezes definida pelo parâmetro quantity.

quantity: Parâmetro usado pelas estratégias repeated e sample que define a quantidade de vezes que o modelo vai ser executado.

output(model): Função que recebe um modelo definido e testado, que é executada, após cada uma das simulações, útil caso o modelador queira guardar o resultado das múltiplas simulações em um arquivo ou comparar cada um deles.

Funções Adicionais: O tipo também suporta, que outras funções adicionais, que assim como a output ( ) serão executadas após cada uma das simulações recebendo o modelo testado como parâmetro, sejam criadas e passadas como parâmetros para o tipo.

O tipo Multiple Runs retorna uma tabela contendo os nomes de cada simulação e os parâmetros escolhidos para cada uma delas.