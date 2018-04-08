# Pre-requisites
This training is tested on Ubuntu 16.04 LTS. 

# Installations
You will need to install or have access to the following software to complete this training. 

## Anaconda distribution of Python
The [Anaconda Distribution of Python](https://anaconda.org/anaconda/python) will give you access to the Python libraries, Python environment and Jupyter Notebooks. 

## nb_conda extension for Jupyter
* install [nb_conda](https://github.com/Anaconda-Platform/nb_conda) using the `conda install` command so you can select your Python environments from Jupyter. 

## PostgreSQL database
The [PostgreSQL](https://www.postgresql.org/) database is used as the datastore for this training. 

* Install a PostgreSQL database.
* Install a database client like [PGAdmin](https://www.pgadmin.org/) so you can configure the database and write queries against it. 

## Git
You will use [Git](https://git-scm.com/) to step through different versions of the training. 

## Optional installations

### NBExtensions for Jupyter
Some of the [Unofficial Extensions for Jupyter](https://jupyter-contrib-nbextensions.readthedocs.io/en/latest/index.html) may be helpful. In particular, the execution time extension is useful for time consuming machine learning executions. 

* install the extensions following the instructions [here](https://jupyter-contrib-nbextensions.readthedocs.io/en/latest/install.html). Using [Anaconda](https://anaconda.org/anaconda/python) for installation is preferred. 

# Configuration

## GitHub
* you will need a GitHub account so you can access this project code and contribute 

## PostgreSQL
* Set up a .pgpass password file as described [here](https://blog.sleeplessbeastie.eu/2014/03/23/how-to-non-interactively-provide-password-for-the-postgresql-interactive-terminal/) or use an alternative connection method that allows you to avoid writing database credentials into your code.
