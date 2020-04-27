For running an input sequence first an existing input sequence file is required. This file can be generated using the genetic algorithm or created by hand (check out the file's structure).

For running a file run the ```run.py``` file with the following arguments (where ``<file_path>`` is the path of the input sequence file):

```
$ python run.py <file_path>
```

When the input sequence finishes being run; the fitness, metrics and errors will be printed in the standard output.

### Global Consts Parameters

There are parameters in the ``consts.py`` file inside the ``ga_settings`` folder that control certain aspects of how the input sequence is run. These parameters are:

| Name            | Description                                                  |
| --------------- | ------------------------------------------------------------ |
| love_path       | The path of the love executable file to run.                 |
| frames_to_test  | The number of frames that the game will be ran while calculating the fitness function. These frames occur after *frames_to_skip*. |
| frames_to_skip  | The number of frames that the game will be ran without calculating the fitness function. These frames occur in the beginning when the game is run and before the *frames_to_test*. |
| frames_interval | The interval of frames that occurs between each time it is drawn on the screen. This value is very important as each time it is drawn on the screen LOVE's garbage collector is called. For running an input sequence it is recommended a value of 1. |

These parameters can be edited at will.