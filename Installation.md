### Install dependencies

1. [Node.js](https://nodejs.org/)

### Install toolkit
   
    git clone https://github.com/Sable/wu-wei-benchmarking-toolkit
    cd wu-wei-benchmarking-toolkit
    # Install all of Wu Wei dependencies
    npm install
    # (you may need to do sudo for the following command)
    npm link 


### Testing the installation
   
    wu help

### Installing a wu-compatible benchmark suite

For now, only the Ostrich Benchmark Suite version 2 (https://github.com/Sable/Ostrich2) is supported. In a different directory from the wu-wei-benchmarking-toolkit repository, do:
    
    git clone https://github.com/Sable/Ostrich2

The suite may require additional dependencies, follow the installation instructions [here] (https://github.com/Sable/Ostrich2/wiki/Installation).

### Configure the local installation

Add a 'setup.json' file in the '.wu' directory with the following properties. Replace 'mba-2011' with the 'short-name' you used for your own platform:

    {
        "platform": "mba-2011"
    }

See more about how to [add local platform information](Add local platform information).

### Testing the suite installation

From the Ostrich directory:
    
    wu list

Should list all available artifacts.