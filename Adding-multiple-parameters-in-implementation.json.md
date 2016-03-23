
## Single parameter

If a program only has one parameter, the configuration of "runner-arguments" is simple.

```json
"runner-arguments": [
    { "expand": "/experiment/input-size" }
]
```

## Multiple paramters

However, it is more common that a program may have more than one parameters.  To make the configuration file clear, we introduce the "path" along side with expand to specify the designated parameters for the program.  Here is an example below with two parameters: **parameter1** and **parameter2**.

```json
"runner-arguments": [
        {   
            "expand": "/experiment/input-size",
            "path": "/parameter1"
        },  
        {   
            "expand": "/experiment/input-size",
            "path": "/parameter2"
        }
    ],  
```

## With additional data files

If there are data files in your program like this:

```matlab
fileID = fopen('image.data', 'r');
...
```

The wu benchmark doesn't copy the data file, instead it simply passes the directory of data files.  Therefore, it is recommended to change the constant string name to a variable which is prompted to a parameter later.  In the example below, we could change `'image.data'` to `image_file` which becomes a new parameter in there example.  To see the complete example, please check our Ostrich2/pagerank.


```json
"runner-arguments": [
        {   
            "expand": "/experiment/input-size",
            "path": "/nb-pages"
        },  
        {   
            "expand": "/experiment/input-size",
            "path": "/nb-iterations"
        },  
        {   
            "expand": "/experiment/input-size",
            "path": "/threshold"
        },  
        {   
            "expand": "/experiment/input-size",
            "path": "/divisor"
        },  
        { "file": "./pagerank.data"}
    ],  
```
