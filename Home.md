Welcome to the ppap4lmp wiki!

## Setup on Docker

- Use [continuumio/miniconda3](https://hub.docker.com/r/continuumio/miniconda3)
- Run the following commands inside a container:

  ```shell
  $ apt update
  $ apt install build-essential
  $ conda update -c conda-forge --all
  $ conda install -c conda-forge cmake eigen=3.3.9 nlohmann_json pybind11 numpy scipy # Cannot use eigen>=3.4.0
  $ git clone https://github.com/irisTa56/ppap4lmp.git
  $ cd ppap4lmp
  $ pip install .
  ```