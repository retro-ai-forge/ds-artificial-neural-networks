# Artificial Neural Networks

In this repo we will have a look at artificial neural networks.

## Task

Please work in pairs through all the notebooks in this particular order:

### Day 1

On day 1 you will built your own deep neural network with some assistance. This should help you to get a better understanding what is going on when "training" a NN.
Therefore, you will even compute your own back-propagation algorithm.

1. [DNN from scratch](day_1/01_DNN_from_scratch.ipynb) 

### Day 2

No one is normally creating their own DNN from scratch in python. Typical libraries are pytorch, TensorFlow & Keras. We will use TensorFlow & Keras in this course. The following notebooks will show you how to implement DNN for regression and classification problems. Additionally, you can find the notebooks for dealing with over- and underfitting. And you will find a notebook on how to save and load models.

2. [Regression with TensorFlow & Keras](day_2/02_Regression_TensorFlow_Keras.ipynb)
3. [Classification with TensorFlow & Keras](day_2/03_Classification_TensorFlow_Keras.ipynb)
4. [Over- and Underfitting](day_2/04_Overfit_Underfit.ipynb)
5. [Load Models](day_2/05_Load_saved_Models.ipynb)

### Day 3

On day 3 you have the possibility to implement a Neural Network for of your second project.

6. [DNN Assignment](day_3/06_DNN_Assignment.ipynb)

## Environment

We have to install hdf5:

```BASH
 brew install hdf5
 brew install graphviz
```
With the system setup like that, we can go and create our environment and install tensorflow

```BASH
pyenv local 3.9.8
python -m venv .venv
source .venv/bin/activate
```
If you already have hdf5
```BASH
export HDF5_DIR=/opt/homebrew/Cellar/hdf5/1.12.2
```
otherwise, if you have just installed hdf5 with brew, then
```BASH
export HDF5_DIR=/opt/homebrew/Cellar/hdf5/1.12.2_2
```

```BASH
pip install -U pip
pip install --no-binary=h5py h5py
pip install -r requirements.txt
```

