In order to create a new individual its important to understand how genes are defined. Every implemented gene in the software can be found in ``lib/genetic_algorithm/genes`` and the implemented individuals can be found in ``lib/genetic_algorithm/individuals``. In this page it will be explained how genes and individuals are organized in order to create new individuals.

## Input Key Individuals

Input Key Individuals are the most simple of the implemented individuals. They represent a sequence of single inputs injected frame by frame. They are composed exclusively by Single Key Genes, which represent a single key press that lasts one frame. As every individual, Input Key Individuals take only a list of genes in their constructor:

``````python
class InputKeyIndividual(InputIndividual):
    """
    An individual for the genetic algorithm, it represents an input script. Its composed by only single key 
    genes
    """

    def __init__(self, genes):
        """
        :param genes: <list(SingleKeyGene)> The list of genes of the current individual
        """
        InputIndividual.__init__(self, genes)
``````

These individuals inherit from the Input Individual class that contains every method of the API.

### Crossover method

The crossover method takes an individual and returns the resulting individual of performing crossover between them and the current individual. The crossover methods Input Key Individuals use is inherited by the Input Individual class. These crossover methods are called ``single_point_cross_over``, ``k_point_cross_over`` and ``uniform_cross_over``.

Each one of these methods are different, standard ways of preforming crossover. What each one does will not be explained here but can be found in the following [link](http://www.tomaszgwiazda.com/wstep.htm). Its important to note that in the previous link "*Single Point Crossover*" is referred as ""*1-Point Crossover*".

If you want to implement a different crossover method for your individuals you can do it by creating a method in your new individual class and then creating a **Crossover Manager** so the genetic algorithm uses your function. 