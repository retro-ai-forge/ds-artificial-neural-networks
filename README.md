# Artifical Neural Networks

In this repo we will have a look at artifical neural networks.

## Task

Please work in pairs through all the notebooks in this particular order:

1. [DNN from scratch](01_DNN_from_scratch.ipynb)      
1.2. [SOLUTION for DNN from scratch](01_SOLUTION_DNN_from_scratch.ipynb)       
2. [Regression with TensorFlow & Keras](02_Regression_TensorFlow_Keras.ipynb)
3. [Classification with TensorFlow & Keras](03_Classification_TensorFlow_Keras.ipynb)
4. [Over- and Underfitting](04_Overfit_Underfit.ipynb)
5. [Load Models](05_Load_saved_Models.ipynb) 
6. [DNN Assignment](06_DNN_Assignment.ipynb)

In this branch you find the regression and classification notebooks. Additionally, you can find the notebooks for dealing with over- and underfitting. And you will find a notebook on how to save and load models.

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