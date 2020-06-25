To create a custom fitness function a new file with the fitness function class must be created. That class must inherit from the default fitness function class which is the following:

```lua
local class = require("love_ga_wrapper.lib.classes.class")
local extend = require("love_ga_wrapper.lib.classes.extend")
-------------------------------------------------------------

-- class: FitnessFun
-- a fitness function that calculates something about the state of the game and individual
local FitnessFun = class(function(self)
    self.individual_tas = nil
end)

-- setter
function FitnessFun.setLoveWrapper(self, love_wrapper)
  self.love_ga_creator = love_wrapper
end

-- init: TASInput -> None
-- The initialization function for the fitness calculation
function FitnessFun.init(self, individual_tas)
    self.individual_tas = individual_tas
    self:initAux()
end

-- initAux: None -> None
-- The auxiliary initialization function for the fitness calculation
function FitnessFun.initAux(self)    
end

-- mainFun: None -> num
-- The main fitness function
function FitnessFun.mainFun(self)
  return 0
end

-- stepFun: None -> None
-- The step fitness function
function FitnessFun.stepFun(self)
end

return FitnessFun
```

### Fitness Function API

The fitness functions used in the software are composed of three methods that can be reimplemented:

#### initAux

This is a method that is run just before the first frame tested and is created to set values for the variables that will be used in the computation of the final fitness. It can be used to define initial values internal accumulators and other variables.

#### stepFun

This method is run at the end of each frame to test. With this property it can be used to accumulate values, save the value of an internal variable each frame, etc.

#### mainFun

This method returns the final computation of the fitness of an individual and it is run at the end of the last frame to test after *stepFun*.

### Lets make a New Fitness Function

In this part we are going to make a new fitness function that will serve as an example. For this lets say that there's a global table called *player* that has an horizontal position variable *x*. Lets call the new fitness function *MeanPosFitnessFun* and we will return the mean of the horizontal position of the player during frames to test. (The complete code of this example is at the end of the page).

First we start from the header of the file:

```lua
local class = require("love_ga_wrapper.lib.classes.class")
local extend = require("love_ga_wrapper.lib.classes.extend")
local FitnessFun = require("love_ga_wrapper.fitness_functions.FitnessFun")
-------------------------------------------------------------
```

Here we import the internal implementation of classes the software uses. We also import the *FitnessFun* class in order to inherit from it. Now we will declare our new class with its constructor.

```lua
-- class: MeanPosFitnessFun 
-- A fitness function that calculates the mean of the horizontal position of the player
local MeanPosFitnessFun = extend(FitnessFun,

function(self)
    -- This is the constructor
    -- We declare a new list to save the horizontal position of the player each frame
    self.h_positions = {}
end)
```

Now lets reset the new variable ``h_positions`` in the *initAux* method. We do this again in case the fitness calculation must be restarted.

```lua
-- initAux: None -> None
-- The auxiliary initialization function for the fitness calculation. Resets the internal 
-- horizontal position list
function MeanPosFitnessFun.initAux(self)
    self.h_positions = {}
end
```

Next lets save the horizontal position each frame using the *stepFun* method.

```lua
-- stepFun: None -> None
-- The step fitness function. Saves the current value of the horizontal position of the
-- player
function MeanPosFitnessFun.stepFun(self)
    table.insert(self.h_positions, player.x)
end
```

Finally lets return the mean of the values accumulated in the *mainFun* method.

```lua
-- mainFun: None -> num
-- The main fitness function. Returns the mean of the horizontal positions accumulated.
function MeanPosFitnessFun.mainFun(self)
    local acc = 0
	
    for i = 1, (# self.h_positions) do
	acc = acc + self.h_positions[i]
    end
    
    return acc / (# self.h_positions)
end
```

At the end of the file we return the class we just created and we are done.

```lua
return MeanPosFitnessFun
```

### How do I use my New Fitness Function?

Save your fitness function file in the directory ``love_ga_wrapper/love_ga_wrapper/fitness_functions`` as ``MeanPosFitnessFun.lua``. After that open to edit the ``run_tas.lua`` file in the directory ``love_ga_wrapper/love_ga_wrapper/run.lua``. In the line that puts:

```lua
local FitnessFun = require("love_ga_wrapper.fitness_functions.FitnessFun")
```

Modify the string so instead of saying ``FitnessFun`` at the end it says the name of your fitness function. Following the example from before we would rename it to:

```lua
local FitnessFun = require("love_ga_wrapper.fitness_functions.MeanPosFitnessFun")
```

And we are done, next time the genetic algorithm is run, the fitness function used will be the one you just declared.

### Complete Example code

```lua
local class = require("love_ga_wrapper.lib.classes.class")
local extend = require("love_ga_wrapper.lib.classes.extend")
local FitnessFun = require("love_ga_wrapper.fitness_functions.FitnessFun")
-------------------------------------------------------------

-- class: MeanPosFitnessFun 
-- A fitness function that calculates the mean of the horizontal position of the player
local MeanPosFitnessFun = extend(FitnessFun,

function(self)
    -- This is the constructor
    -- We declare a new list to save the horizontal position of the player each frame
    self.h_positions = {}
end)

-- initAux: None -> None
-- The auxiliary initialization function for the fitness calculation. Resets the internal 
-- horizontal position list
function MeanPosFitnessFun.initAux(self)
    self.h_positions = {}
end

-- stepFun: None -> None
-- The step fitness function. Saves the current value of the horizontal position of the
-- player
function MeanPosFitnessFun.stepFun(self)
    table.insert(self.h_positions, player.x)
end

-- mainFun: None -> num
-- The main fitness function. Returns the mean of the horizontal positions accumulated.
function MeanPosFitnessFun.mainFun(self)
    local acc = 0
	
    for i = 1, (# self.h_positions) do
		acc = acc + self.h_positions[i]
    end
    
    return acc / (# self.h_positions)
end

return MeanPosFitnessFun
```

