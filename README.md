# DL intro

An introduction to deep learning, presented as a collection of Jupyter notebooks.

## Contents

The notebooks introduce neural-network fundamentals, then explain and implement simple examples with different types of neural networks. Examples use TensorFlow and Keras.

- Deep-learning, neural networks, and optimization.
- Feed-forward neural networks.
- Convolutional neural networks.
- Recurrent neural networks and LSTMs.
- Model training and evaluation.

### Repository structure

- `intro.ipynb` — introduction, concepts, and references.
- `ffnn.ipynb` — feed-forward neural-network example.
- `cnn.ipynb` — convolutional neural-network examples.
- `rnn.ipynb` — recurrent neural-network and text-generation example.
- `img/` — diagrams used in the notebooks.

### Reproducibility

The notebooks set a random seed, but results may still vary across library versions, software, and hardware.

## Quickstart

Text and code live together in interactive Jupyter notebooks. There are different options to access them.

### Google Colab

[Google Colaboratory](https://colab.research.google.com/notebooks/intro.ipynb) is a hosted environment for python notebooks.
- [Open the introduction in Colab](https://colab.research.google.com/github/alexmadrinanfdez/dl-intro/blob/main/intro.ipynb)
- [Open the FFNN notebook in Colab](https://colab.research.google.com/github/alexmadrinanfdez/dl-intro/blob/main/ffnn.ipynb)
- [Open the CNN notebook in Colab](https://colab.research.google.com/github/alexmadrinanfdez/dl-intro/blob/main/cnn.ipynb)
- [Open the RNN notebook in Colab](https://colab.research.google.com/github/alexmadrinanfdez/dl-intro/blob/main/rnn.ipynb)

### GitHub

GitHub renders Jupyter notebooks, including saved outputs. But code cells cannot be run.

- [View the introduction on GitHub](intro.ipynb)
- [View the FFNN notebook on GitHub](ffnn.ipynb)
- [View the CNN notebook on GitHub](cnn.ipynb)
- [View the RNN notebook on GitHub](rnn.ipynb)

### Local installation

To run the notebooks locally, Python and their dependencies need to be installed.
Then launch Jupyter and open a notebook (or open it on launch):

```bash
jupyter notebook [nn.ipynb]
```
