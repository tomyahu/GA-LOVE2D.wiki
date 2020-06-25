The Population Factory class is a class with only static methods that is used to customise the processes used by the genetic algorithm. These processes include crossover, mutation, selection, etc. This class can be found in the directory ``lib/genetic_algorithm/population/``

## Get Classic Population Method

The methods created in this class have to create a population of individuals defining the crossover manager, the mutation manager, the selection manager and the testing manager. This method is defined as follows:

``````python
	@staticmethod
	def get_classic_population(individuals, tester, mutation_prob, elitism_ratio):
		population = Population(individuals, TesterManager(tester), elitism_ratio)

		# Regular Mutation Function
		mutation_manager = population.get_mutation_manager()
		mutation_manager.set_mutation_fun(RegularMutationFunction(mutation_prob))

		# Tournament Selection with tournaments of size 4
		selection_manager = population.get_selection_manager()
		selection_manager.set_selection_fun(TournamentSelectionFunction(4))

		# Single Point Crossover Function
		crossover_manager = population.get_crossover_manager()
		crossover_manager.set_crossover_fun(SinglePointCrossoverFunction())

		return population
``````

Each one of the managers will be now explained.

### Crossover Manager

The Crossover Manager represents the part of the genetic algorithm that decides which crossover function will be used in the genetic algorithm. This manager can be found  ``lib/genetic_algorithm/population/managers/``. It uses the functions defined at ``lib/genetic_algorithm/crossover_functions/`` in order to perform crossover.

The only crossover function implemented by default is the single point crossover and its implemented as follows:

``````python
from lib.genetic_algorithm.crossover_functions.CrossoverFunction import CrossoverFunction


class SinglePointCrossoverFunction(CrossoverFunction):
    """
    A Crossover Function class that uses single point crossover
    """

    def cross_over(self, individual1, individual2):
        """
        returns the result of the first individual making single point crossover with the second
        :param individual1: <InputIndividual> the first individual to do crossover
        :param individual2: <InputIndividual> the second individual to do crossover
        :return: <InputIndividual> the resulting individual to do single point crossover
        """
        return individual1.single_point_cross_over(individual2)

``````

It can be observed that this class only defines the cross_over method. This method must take two individuals and return a new of individual. The crossover function can be set to the manager by calling the  ``set_crossover_fun`` as shown in the implementation of the ``get_classic_population`` method.