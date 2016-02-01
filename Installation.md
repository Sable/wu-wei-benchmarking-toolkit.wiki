### Install dependencies

1. [Node.js](https://nodejs.org/)

### Install toolkit
   
    git clone https://github.com/Sable/wu-wei-benchmark-toolkit
    cd wu-wei-benchmark-toolkit
    npm link

You might need to do 'sudo npm link' for the last step depending on your platform and file system permissions.

### Testing the installation
   
    wu help

### Installing a wu-compatible benchmark suite

For now, only the Ostrich Benchmark Suite (https://github.com/Sable/Ostrich) is supported on the 'matlab-version' branch:
    
    git clone https://github.com/Sable/Ostrich
    cd Ostrich
    git checkout matlab-version

The suite may require additional dependencies, follow the installation instructions [here] (https://github.com/Sable/Ostrich/wiki/Installation).

### Configure the local installation

Add a 'setup.json' file in the '.wu' directory with the following properties:

    {
        "platform": <short-name of the platform description file in 'platforms/'>
    }

### Testing the suite installation

From the Ostrich directory:
    
    wu list

Should list all available artifacts.