In order to create a new individual its important to understand how genes are defined. Every implemented gene in the software can be found in ``lib/genetic_algorithm/genes`` and the implemented individuals can be found in ``lib/genetic_algorithm/individuals``. In this page the important methods of genes and individuals will be explained.

## Genes

Lets take a look at the most basic implemented gene in the software, the Single Key Gene. Every other gene inherits from this class, as the methods used here can be very general and help in the implementation of many individuals.

This gene represents a single key press that lasts one frame. The implementation is as follows:

```python
from ga_settings.word_list import word_list
from random import random, choice


class SingleKeyGene():
    """
    A single input key gene, represents a key press for one frame
    """

    def __init__(self, key_input):
        """
        :param key_input: <str> the input key to press
        """
        self.key_input = key_input

    def mutate(self):
        """
        Mutates the current gene
        """
        self.key_input = choice(word_list)

    def get_copy(self):
        """
        Returns a copy of the current gene
        :return: <SingleKeyGene> a copy of the current gene
        """
        return SingleKeyGene(self.key_input)

    def get_frames(self):
        """
        getter
        """
        return 1

    def get_key_input(self):
        """
        getter
        """
        return self.key_input
```

None of these methods is used directly by the genetic algorithm's code. Instead, these methods are used by the individuals to generate an input sequence using genes as building blocks.

#### Mutate Method

The mutation process of many individuals consists of simply get a random gene and changing their parameters randomly. The mutation method implemented in this gene takes care of that so the different individuals don't need to implement this operation.

#### Get Copy Method

When generating a new individual with crossover the same genes of the parents can't be used. This is because if two individuals end up having the same gene because one of the parents inherited it to them; when mutating this gene, the mutation will cause both individuals to have the same mutated gene. Thus, when passing genes to the next generations its important to create copies of them so this case doesn't happen.

#### Get Frames Method

This method refers to the duration of a gene's input in frames. This method is not particularly important but it helps to implement the crossover and mutation operations of individuals with a certain structure. It also helps when an individual uses many types of genes and the total length of the produced input sequence needs to be computed.

#### Get Key Input Method

This method just corresponds to a getter. 

## Individuals

As seen before genes do not have any method used directly by the genetic algorithm. This is because the individuals are the responsible of representing input sequences, giving structure to a list of genes.

Input Individuals is the most simple class of individual, and every individual must inherit from this class or their children. This is because this class fully implements default methods for the API of the Genetic Algorithm. The implementation of this class is as follows:

```python
import random


class InputIndividual:
    """
    An individual for the genetic algorithm, it represents an input script
    """

    def __init__(self, genes):
        """
        :param genes: <list(SingleKeyGene)> The list of genes of the current individual
        """
        self.genes = genes
        self.metrics = dict()

    def single_point_cross_over(self, individual):
        """
        Returns the result of a classic crossover between this individual and the passed individual divides 
        the genes of both individuals in 2 and creates a new individual with the first part of the first and
        the second of the second
        :param individual: <InputIndividual> the individual to do crossover with
        :return: <InputIndividual> a new individual that corresponds to the crossover of this individual and 										the individual passed
        """
        new_genes = list()
        gene_number = len(self.get_genes())

        random_cut = random.randint(0, gene_number - 1)

        for i in range(0, random_cut):
            new_genes.append(self.genes[i].get_copy())

        for i in range(random_cut , gene_number):
            new_genes.append(individual.get_genes()[i].get_copy())

        return self.__class__(new_genes)

    def k_point_cross_over(self, individual, k):
        """
        A generalization of the single point crossover, it generatess k random cuts in the individual's 
        genes and intercalates the genos of both individuals to create a new individual
        :param individual: <InputIndividual> the individual to do crossover with
        :param k: <int> the number of cuts of the k-point crossovef
        :return: <InputIndividual> a new individual that corresponds to the crossover of this individual and 										the individual passed
        """
        new_genes = list()
        gene_number = len(self.genes)

        random_cuts = [0]

        for i in range(1, k):
            random_cuts.append(random.randint(1, gene_number))

        random_cuts.sort()
        random_cuts.append(gene_number)

        genes_1 = self.genes
        genes_2 = individual.get_genes()

        for j in range(len(random_cuts) - 1):
            random_cut_1 = random_cuts[j]
            random_cut_2 = random_cuts[j + 1]

            for i in range(random_cut_1, random_cut_2):
                new_genes[i] = genes_1[i].get_copy()

                aux = genes_1
                genes_1 = genes_2
                genes_2 = aux

        return self.__class__(new_genes)

    def uniform_cross_over(self, individual):
        """
        Returns a list of genes that correspond to a mix of the genes of both individuals in the 
        corresponding positions
        :param individual: <InputIndividual> the individual to do crossover with
        :return: <InputIndividual> a new individual that corresponds to the crossover of this individual and 
        							the individual passed
        """
        new_genes = list()

        for i in range(min(len(self.genes), len(individual.get_genes()))):
            if random.random() < 0.5:
                new_genes.append(self.genes[i].get_copy())
            else:
                new_genes.append(individual.get_genes()[i].get_copy())

        return self.__class__(new_genes)

    def mutate(self):
        """
        Mutates a random gene of the individual
        """
        random_gene = random.choice(self.genes)
        random_gene.mutate()

    def get_inputs(self):
        """
        Gets the input script of the individual
        :return: <InputScript> the input script that this individual represents
        """
        raise RuntimeError(
            "This individual's class doesn't have get_inputs method defined. Every individual should have" 
            "this method defined so this is clearly an error, a runtime error if I may add."
        )

    def add_metric(self, key, val):
        """
        Adds a metric to the individual
        :param key: <str> the name of the metric to add to the individual
        :param val: <num> the value of the metric to add to the individual
        """
        self.metrics[key] = val

    def get_metric(self, key):
        """
        Gets the value of a metric of the individual
        :param key: <str> the name of the metric to get
        :return: <num> the value of the metric to get
        """
        return self.metrics[key]

    def get_metrics(self):
        """
        getter
        """
        return self.metrics

    def get_genes(self):
        """
        getter
        """
        return self.genes
```

Its kind of a long class but lets start for the beginning:

#### The Constructor

The constructor takes a list of genes and saves them. Depending of the individual designed, you may need to sort them and save them in different variables.

It also defines a metrics dictionary, these variable is useful to set parameters that correspond to metrics

``````python
def __init__(self, genes):
    """
    :param genes: <list(SingleKeyGene)> The list of genes of the current individual
    """
    self.genes = genes
    self.metrics = dict()
``````

#### Crossover Functions

The ``single_point_cross_over``, ``k_point_cross_over`` and ``uniform_cross_over`` methods are used by the crossover manager of the genetic algorithm in order to produce new individuals through crossover. See the [Using the Population Factory](Using-the-Population-Factory) page for more details.

#### Mutate

Similarly to the crossover methods the ``mutate`` method is used by the mutation manager of the genetic algorithm.

#### Get Inputs

In this case the method ``get_inputs`` throws an exception because the Input Individual is designed as an abstract class. This method should return an Input Script object, an object that represents an input sequence. This method must be implemented for every individual as every individual represents a different way of representing an input sequence.

#### Metric Methods

The ``add_metric``, `get_metric` and `get_metrics` methods all refer to the metric handling of the application. Respectively these methods: add a new metric with a name and a value, gets the metric of an individual, get the whole metric dictionary.

#### Get Genes

A getter method that get the genes the individual has.

## Creating a New Individual

In order to create a new individual you can create a new gene and individual classes in the corresponding directories in the `lib/genetic_algorithm` folder. Then the `get_inputs` method must be implemented in order to get the corresponding input sequence from the new individual.

If necessary the crossover methods and mutation methods can be reimplemented, checking that they can be used by the crossover and mutation managers. There are many individuals implemented to take inspiration from in the code. 