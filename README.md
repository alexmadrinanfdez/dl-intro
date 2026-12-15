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

- [`intro.md`](0-intro.md) — introduction, concepts, and references.
- `ffnn.ipynb` — feed-forward neural-network example.
- `cnn.ipynb` — convolutional neural-network examples.
- `rnn.ipynb` — recurrent neural-network and text-generation example.
- `img/` — diagrams used in the notebooks.

### Reproducibility

A random generator provides a stream of random numbers. The notebooks fix their initial state via a *seed* to make the streams repeatable in the same software and hardware environment. But results may still vary across library versions or hardware.

## Quickstart

Text and code live together in interactive Jupyter notebooks. There are different options to access them.

### Google Colab

[Google Colaboratory](https://colab.research.google.com/notebooks/intro.ipynb) is a hosted environment for python notebooks.
- [Open the FFNN notebook in Colab](https://colab.research.google.com/github/alexmadrinanfdez/dl-intro/blob/main/1-ffnn.ipynb)
- [Open the CNN notebook in Colab](https://colab.research.google.com/github/alexmadrinanfdez/dl-intro/blob/main/2-cnn.ipynb)
- [Open the RNN notebook in Colab](https://colab.research.google.com/github/alexmadrinanfdez/dl-intro/blob/main/3-rnn.ipynb)

### GitHub

GitHub renders Jupyter notebooks, including saved outputs. But code cells cannot be run.

- [View the FFNN notebook on GitHub](1-ffnn.ipynb)
- [View the CNN notebook on GitHub](2-cnn.ipynb)
- [View the RNN notebook on GitHub](3-rnn.ipynb)

### Local installation

To run the notebooks locally, Python and their dependencies need to be installed.
Then launch Jupyter and open a notebook (or open it on launch):

```bash
jupyter notebook [nn.ipynb]
```
