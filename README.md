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

To run the notebooks locally, Python needs to be installed. To create a virtual environment and install the dependencies listed in `requirements.txt` one possibility is using `venv`:

```bash
   python3 -m venv .venv
   source .venv/bin/activate # Linux/MacOS
   python -m pip install -r requirements.txt
   ```

Then open a notebook (or launch a local Jupyter server). Note only the kernel (`ipykernel` - for running the notebooks) is included in the listed dependencies. If needed, install the `notebook` package for rendering first:

```bash
python -m pip install notebook
jupyter notebook [nn.ipynb]
```

In either interface, choose the `.venv` kernel when prompted.