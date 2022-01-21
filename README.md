# Artifical Neural Networks

In this repo we will have a look at artifical neural networks.

## Task

You have 1 day to complete this notebooks. Please work in pairs through all the notebooks in this particular order:

1. [DNN from scratch](01_DNN_from_scratch.ipynb)

If you are finished with the first notebook you can switch the branch into: 

2. ```classification-regression``` next to the Solution notebook for the DNN from scratch you will find the next notebooks regarding classification and regression (planned for the second day). 
3. ```asignment``` regarding over- and underfitting, how to save and load models and an assignment (planned for day 3)

## Environment
Make sure you have the latest version of macOS (currently Monterey) installed.
Also make sure that xcode is installed and updated: 

```BASH
xcode-select --install
```

Then we can go on to install hdf5:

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
pip install tensorflow-macos
pip install tensorflow-metal
pip install -r requirements.txt
```

