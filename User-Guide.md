# Index
* Fundamentals
* Prerequisites
* Installation
* Usage

***

# Fundamentals
## Repository
For contributors, a deep-dive is available at the Contributor Guide wikis' page.
### Structure
The repository contains the following elements:
* **src/** : Python project containing all the modules and submodules from the library
* **config/** : Example of configuration files for interacting with the library and its dependencies and integrations
* **docs/** : Further documentation of the library and its components, including additional follow ups from this wiki

### Branches
There are two branches consider as sources of truth: **main**, and **dev**
* **Main**: Contains the latest code ready for production. This branch mimics the current deployed state of Ayllu platform
* **Dev**: Contains the latest stable code that has yet to be merge to main. This one will be aggregating the different development branches before the decision to do a major release on production. 
Other branches will contain work in progress for different scopes such as: features, bugs, styling, and devops.

_NOTE: There can be difference between the elements from main and dev. The current wiki only refers to those available at the main branch._

***

# Prerequisites
## Cardano Components
**Further reading at** [Cardano Docs](https://docs.cardano.org/introduction/)

### Cardano Node
<< The cardano-node is the top-level repository for the node, which also aggregates components from other packages: consensus, ledger and networking, configurations, CLI, and logging and monitoring. >> 


You can find our example installation steps at [Cardano Node Installation](###cardano-node-installation)

## Python
1. You can find pip dependencies at our [repository](https://github.com/AylluAcademy-org/CardanoPython/blob/main/requirements.txt)

_NOTE: Our testing pipelines implement from py3.6 to py3.9. Our current development environment is based on Python 3.9. We cannot guarantee the correct function of the code with python versions under 3.6 nor python2_

***

# Installation
## Cardano Components

### Cardano Node Installation
Find the steps to install a Cardano Node in our [repository](https://github.com/AylluAcademy-org/CardanoPython/blob/main/docs/cardano_installation.md)
You can also use a cardano node that is already running. Or look for other solutions to spinoff a node, for example:
* [Cardano Testnets](https://testnets.cardano.org/en/testnets/cardano/get-started/installing-and-running-the-cardano-node/)
* [Cardano Documentation](https://testnets.cardano.org/en/testnets/cardano/get-started/installing-and-running-the-cardano-node/)

_NOTE: We are currently working on a dockerfile to provide a modular access and quick setup to our codebase_

## Python
Find the steps to setup a virtualenv at our [repository](https://github.com/AylluAcademy-org/CardanoPython/blob/main/docs/virtualenv.md)
Under any circumstance is recommended to use a virtual environment to interact with our codebase. 
For further reading and tools for python environments you can explore the following links:
* [Pyenv](https://github.com/pyenv/pyenv)
* [Virtualenv](https://virtualenv.pypa.io/en/latest/)

***

# Usage
## Setup
1. Clone the repository available at [GitHub](https://github.com/AylluAcademy-org/CardanoPython.git)
2. You can decide to checkout to **dev** if you want to test our the latest additions of the development, or stay at **main** (default branch) to make use of our latest stable release.
3. From this point onwards there are different approaches to work with the library. Some examples include:
    * Make use of our built-in service (still on development) and configure your own IoT devices to interact with cardano _[requires a Linux machine running with systemd]_
    * Create another service to interact with cardano using its corresponding module and ignoring the IoT module or reimplementing it.

_Note: Further examples will be documented as the team and community continue to interact with the library_