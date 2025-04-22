As of release v5.4 a new way of running SQANTI3 has been introduced, through the use of a wrapper script and configuration file. The aim of this release is to simplify the execution of SQANTI3, allowing the user to have in one file all the parameters for a given run, from QC until rescue. The new script to call 

## Recommended setup

To simplify the execution of SQANTI3, it is recommended to have at least the script in the PATH, either by adding the SQANTI3 directory to the PATH or creating a symbolic link of the  gile `sqanti3` in a directory within the path. Another recommendation is to generate one configuration file per experiment, since it can be tweaked directly from the command line in any given run.

## Configuration file

The configuration file is written yalm style (it has to end with a `.yaml` extension). It contains all the arguments and parameters needed by the different modules in SQANTI3, as well as flags to selet wichh modules (qc, filter or rescue) you wish to run and within filter and rescue, if the rules or machine learning approach will be used.

The file is divided between common options, which are shared among all modules, like the reference genome or maximum number of threads to be used, and the specific options of each module. In order to create the template file for your experiment, you will run:

```bash
sqanti3 init -c <filename>
```