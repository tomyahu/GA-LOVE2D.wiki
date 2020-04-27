To run the genetic algorithm just run ``main.py`` with the following parameters:

* **<out_script_name>:** The name of the auxiliary file that will save the input sequence of each individual as its being tested.
* **<skip_script_path>:** The path of the input sequence file that runs before the fitness calculation starts. This file helps to by-pass the menus to start testing.
* **<clean_script_path>:** The path of the input sequence file that cleans the game environment and is run before each individual is run. This file cleans things like saved data so each individual starts with the same conditions.
* **<out_directory>:** A directory where the best individual from each generation will be saved as an input script file. The data of the experiment will also be saved including fitness, metrics and internal parameters.

```
$ python main.py <out_script_name> <skip_script_path> <clean_script_path> <out_directory>
```

### Global Consts Parameters

In the ``consts.py`` file in the ``ga_settings`` directory there are some editable variables for the genetic algorithm. 

| Name            | Description                                                  |
| --------------- | ------------------------------------------------------------ |
| love_path       | The path of the love executable file to run.                 |
| frames_to_test  | The number of frames that the game will be ran while calculating the fitness function. These frames occur after *frames_to_skip*. |
| frames_to_skip  | The number of frames that the game will be ran without calculating the fitness function. These frames occur in the beginning when the game is run and before the *frames_to_test*. |
| frames_to_clean | The number of frames the clean input sequence takes to clean all save data and clean the environment. |
| frames_interval | The interval of frames that occurs between each time it is drawn on the screen. This value is very important as each time it is drawn on the screen LOVE's garbage collector is called. For running an input sequence it is recommended a value of 1. |
| generations     | The number of generations the genetic algorithm will iterate. |
| individual_num  | The number of individuals the genetic algorithm's population will have during each generation. |
| mutation_prob   | The probability that a newly created individual will experience a mutation. |
| elitism_ratio   | The ratio of the population that will pass to the next generation (prioritizing fitness order). |