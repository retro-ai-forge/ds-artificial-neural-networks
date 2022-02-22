# Artifical Neural Networks

In this repo we will have a look at artifical neural networks.

## Task

Here you can find the solution notebook for the DNN from scratch:
    
[SOLUTION for DNN from scratch](01_SOLUTION_DNN_from_scratch.ipynb)       


## Environment

We have to install hdf5:

```BASH
 brew install hdf5
```
With the system setup like that, we can go and create our environment and install tensorflow

```BASH
pyenv local 3.9.4
python -m venv .venv
source .venv/bin/activate
export HDF5_DIR=/opt/homebrew/Cellar/hdf5/1.12.1

pip install -U pip
pip install --no-binary=h5py h5py
pip install -r requirements.txt
```
