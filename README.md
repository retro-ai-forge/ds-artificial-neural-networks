# Artifical Neural Networks

In this repo we will have a look at artifical neural networks.

## Task

Please work in pairs through all the notebooks in this particular order:

1. [DNN from scratch](01_DNN_from_scratch.ipynb)       
2. Regression with TensorFlow & Keras
3. Classification with TensorFlow & Keras
4. Over- and Underfitting
5. Load Models
6. DNN Assignment

In this branch, you find the DNN from scratch. You have 1 day to complete this notebooks. Please work in pairs through all the notebooks in this particular order:


If you are finished with the first notebook you can switch the branch into: 

2. ```classification-regression``` next to the Solution notebook for the DNN from scratch you will find the next notebooks regarding classification and regression. The notebooks regarding over- and underfitting, how to save and load models. (Planned for the second day as far as you get you will also have time for this on the third day)
3. ```assignment``` Assignment (Day 3).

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

