The Population Factory class is a class with only static methods that is used to customize the processes used by the genetic algorithm. These processes include crossover, mutation, selection, etc. This class can be found in the directory ``lib/genetic_algorithm/population/``

## Get Classic Population Method Breakdown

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

The Crossover Manager represents the part of the genetic algorithm that decides which crossover function will be used in the genetic algorithm. This manager can be found at ``lib/genetic_algorithm/population/managers/``. It uses the functions defined at ``lib/genetic_algorithm/crossover_functions/`` in order to perform crossover.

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

### Mutation Manager

The mutation manager works very similarly to the crossover manager. It can be found at ``lib/genetic_algorithm/population/managers/`` and the mutation functions can be found at ``lib/genetic_algorithm/mutation_functions/``. An example of these functions is the regular mutation function, which is implemented as follows:

``````python
import random
from lib.genetic_algorithm.mutation_functions.MutationFunction import MutationFunction


class RegularMutationFunction(MutationFunction):
    """
    Mutation Function class that mutates an individual given a mutation probability
    """

    def __init__(self, mutation_prob):
        """
        :param mutation_prob: <float> the probability of any indivual to mutate
        """
        self.mutation_prob = mutation_prob

    def mutate(self, individual):
        """
        mutates an individual, given the probability
        :param individual: <InputIndividual> the individual to perform mutation on
        """
        if random.random() < self.mutation_prob:
            individual.mutate()

``````

The mutate method in this function is called always after a new individual is produced through crossover. Given the mutation probability given in the constructor it may or not mutate. As this process can be done in a lot of ways it was encapsulated with the mutation manager instead of being coded directly in the genetic algorithm's reproduction code.

A mutation function can be set to the manager using the method ``set_mutation_fun`` as shown in the implementation of the ``get_classic_population`` method.

### Selection Manager

Works he same as the managers shown before. It can also be found at ``lib/genetic_algorithm/population/managers/`` and the selection functions can be found in ``lib/genetic_algorithm/selection_functions/``. An example of an implemented selection function is the Tournament Selection Function:

```python
import random
from lib.genetic_algorithm.selection_functions.SelectionFunction import SelectionFunction


class TournamentSelectionFunction(SelectionFunction):
    """
    Selection function that selects individuals using the tournament algorithm
    """

    def __init__(self, size, p=0.9):
        """
        :param size: <int> the number of participants in the tournament
        """
        self.size = size
        self.p = p

    def select(self, population):
        """
        Selects an individual, it picks a number (given by self.size) of random individuals of the 
        population and picks
        the best of that set
        :param population: <Population> The population of the genetic algorithm to select an individual from
        :return: <InputIndividual> The selected individual
        """
        individuals = population.get_individuals()
        individuals_fitness = population.get_fitnesses()

        individual_array = list()

        for i in range(self.size):
            random_index = random.randint(0, len(individuals) - 1)
            individual_array.append(
                (individuals[random_index], individuals_fitness[random_index], random_index)
            )

        def sortFitness(individual):
            return individual[1]

        individual_array.sort(key=sortFitness, reverse=True)

        for individual_entry in individual_array:
            if random.random() < self.p:
                return individual_entry[0]

        return individual_array[-1][0]
```

The select method is called every time the genetic algorithm wants to select an individual from the population. A selection function can be set to the manager using the method ``set_selection_fun`` as shown in the implementation of the ``get_classic_population`` method.

### Tester Manager

This manager is different from the other managers because changing it should cause no differences in the result of the genetic algorithm. However, it is included in order to make optimizations to the testing process. This is the element of the genetic algorithm that allows for parallel individual testing.

In the implementation of the ``get_classic_population`` method, this manager is set when the population is created. It is defined as a single tester that tests every individual sequentially. The code for the different tester managers can be found in ``lib/genetic_algorithm/population/managers/``.

## Customize the Genetic Algorithm's Processes

In order to customize the genetic algorithm, a new static method for the Population Factory must be made. This can be done by copying the ``get_classic_population`` and changing the functions of each manager.

If you want to customize individual processes of the genetic algorithm, you can make new functions for the managers. The functions must have redefined the core methods for each manager. This means the *crossover* method for the crossover manager, the *mutation* method for the mutation manager and the *selection* method for the selection manager.

Remember that for good methodologies these methods should be compatible with every individual to be used. This means that when implementing a k-point crossover function for example, this function must be compatible with every individual to test. This can be done by implementing this crossover as a method in the individuals as how its done with the single point crossover method.