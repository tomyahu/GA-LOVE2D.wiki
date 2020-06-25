In this page it will be explained what are and how input sequences are created and structured. For now only keyboard inputs are supported by the input sequences.

## Idea of an Input Sequence

An input sequence can be represented as a dictionary where the keys are the frames where some inputs are injected and the values are those inputs. A simple idea of an input sequence file would be:

```''
1:
	press 'x' key
	press 'up' key

4:
	release 'x' key

7:
	press 'a' key

11:
	release 'a' key
	release 'up' key
```

Its pretty simple to understand this input sequence. On frame 1 the *'x'* and *'up'* keys will be pressed. Later on frame 4 the *'x'* key will be released. On frame 7 the *'a'* key will be pressed and finally on frame 11 both the *'a'* and *'up'* keys will be released.

## The Structure

Now that the idea is expressed the structure comes next. The actual input sequences are not very different from the idea presented in the previous part. In fact an actual input sequence that does the same as the one before would look like this (except all in one line):

``````
{
	1:{
		"x" : true,
		"up" : true
	},
	
	4:{
		"x" : false
	},
	
	7: {
		"a" : true
	},
	
	11: {
		"a" : false,
		"up" : false
	}
}
``````

Here we use a boolean to check if a key is being pressed or released, *true* means pressed and *false* means released. The keys strings must be the same strings LÖVE2D uses for the `love.keyboard.isDown` function.

This structure is similar to a json file except in json files there can be numbers as keys. This format may change to pure json in the future.