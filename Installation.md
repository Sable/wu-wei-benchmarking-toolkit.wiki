### Install dependencies

1. [Node.js](https://nodejs.org/)

### Install toolkit
   
    git clone https://github.com/Sable/wu-wei-benchmark-toolkit
    cd wu-wei-benchmark-toolkit
    npm link # (you may need to do sudo)


### Testing the installation
   
    wu help

### Installing a wu-compatible benchmark suite

For now, only the Ostrich Benchmark Suite (https://github.com/Sable/Ostrich) is supported on the 'matlab-version' branch. In a different directory from the wu-wei-benchmarking-toolkit repository, do:
    
    git clone https://github.com/Sable/Ostrich
    cd Ostrich
    git checkout matlab-version

The suite may require additional dependencies, follow the installation instructions [here] (https://github.com/Sable/Ostrich/wiki/Installation).

### Configure the local installation

Add a 'setup.json' file in the '.wu' directory with the following properties:

    {
        "platform": "mba-2011" # Replace 'mba-2011' with the 'short-name' you used for your own platform
    }

### Testing the suite installation

From the Ostrich directory:
    
    wu list

Should list all available artifacts.