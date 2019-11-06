# Workflow Steps

The ``edw`` library is currently built around several "run scripts" that perform specific tasks. 

The purpose of this Wiki page is to describe what they are and how to run them.

**WARNING**: Reducing the complexity of ``edw`` by combining/harmonizing these scripts is on the to-do list. I have not done it yet with hopes of delegating most of the functionality of these tools to other software packages.

## General Notes

Notes that pertain to all of the steps.

### Python Environment

All scripts require the environment specified in the ``environment.yml`` file included with this library. 
See the docs for the Miniconda provided at different HPC centers for advice on installing this environment.
You will need to activate the environment before running it on your 

### Database Connection

Each script checks-in/checks-out work from a database.
You will need to connect to this sever via an SSH tunnel, as I intentionally do not expose external ports from the resource running it.
For example, use the following script to forward the MongoDB port on this report machine to your HPC center with:

```bash
ssh -L 37018:localhost:27017 mongo
```

Email Logan for the actual host name.


## Running Individual Scripts

All of the subapplications are listed in the [`./scripts`](https://github.com/exalearn/electrolyte-design/tree/master/scripts) folder of the repository. 

The scripts are all built as command line applications that have similar arguments.
For example, ``--mongo-host`` controls where the application looks for the MongoDB. 
Call ``--help`` to get a listing of the options.

At present, the HPC-center-specific settings are hard-coded into the script/library source code.
Adapting it to a new environment will require:

1. Editing the command used to invoke Gaussian/NWChem
1. Changing the Parsl configuration for how to interact submit calculation (see [examples](https://parsl.readthedocs.io/en/stable/userguide/configuring.html))
1. Changing the run directory for NWChem/Gaussian

## Potential Issues

The output files for the codes are stored in a database without reporting exit codes/outcomes to users.
Logan will be working on making a quick tool for checking outputs.

Post-processing the calculation outputs to compute properties is not yet done either.
