# Introduction

*Deep learning* is a subfield of *machine learning*. When traditional machine learning techniques lack strength, deep learning comes as an excellent alternative. The great flexibility of its models makes them ideal for complex tasks.

Machine learning models are built to reproduce a certain relationship between a **response** and a set of **predictors**. Given that a true relationship between the two parts, function $f(\cdot)$, exists, the model learns a function $\hat{f}(\cdot)$ that approximates $f(\cdot)$ using a method specific to that model.

While traditional machine learning approaches involve making certain assumptions about $f(\cdot)$ and rely on hand-engineered features, deep learning approaches learn the form of $\hat{f}(·)$ without explicit assumptions about its form. In the process, deep learning models are able to also perform the task known as *feature extraction*, this is, transforming the original predictors to fill the needs of the problem.
The trade-off is computational cost, which generally increases with model complexity.

This repository introduces several basic deep-learning architectures that form the foundation for more complex, state-of-the-art models.

## Neural Network

Deep-learning models are often called *neural networks*, inspired by an analogy with the brain. The basic learning unit in a neural network is called a neuron.
Much like a biological neuron, an artificial neuron receives inputs and transforms them before passing a signal onward.

<img src="img/schemes-human-brain-neuron-and-artificial-neural-network.png" style="display:block; max-width:80%; margin:auto;" />

Specifically, neurons apply an **activation function** $h(\cdot)$ to a linear combination of their input signals $x_i$.

$$ y = f(\mathbf{x}) = h \left( \sum_i x_i w_i + b \right) = h ( \mathbf{x}^T \mathbf{w} + b ) $$

The activation function has as input the dot product of the vector of inputs, $\mathbf{x}$, and the vector of *weights* given to those inputs $\mathbf{w}$. Additionally, before the activation function, a certain amount of bias ($b$) is added to the signal.

Many activation functions exist, but the three most universal examples are:

- *Sigmoid*: a traditional activation function with useful computational properties. Its output satisfies $y \in (0, 1)$.

$$ h_{sigmoid}(x) = \frac{e^x}{1 + e^x} = \frac{1}{1 + e^{-x}} = \sigma(x) $$

- *Rectified Linear Unit* (ReLU): its major advantage is that is able to deactivate neurons when the input is not significant.

$$ h_{relu}(x) = \bigg\{ \begin{matrix} x & x \gt 0 \\ 0 & x \leq 0 \end{matrix} = \max(0, x) $$

- *Hyperbolic tangent* (tanh): similar to the sigmoid function, but its output ranges between $y \in (-1, 1)$, adding freedom to the learning process.

$$ h_{tanh}(x) = \frac{e^x - e^{-x}}{e^x + e^{-x}} = \frac{\sinh(x)}{\cosh(x)} = \tanh(x) $$

<!-- matplotlib plot -->
<!-- <img src="" alt="" align="left" width="" style="padding: 0 15px; float: left;"/> -->

Neurons are connected with each other forming a network and the signals change as they travel through it.

<img src="img/biological-neurons-comparison-to-artificial-neural-network.png" style="display:block; max-width:80%; margin:auto;" />

Neural networks consist of layers, each containing a defined number of neurons. The first and last layers are called the input and output layers respectively; the layers in between are hidden layers.

The term **deep** learning is inspired by the high number of hidden layers that in some cases these models have. The depth of a model is measured by its number of layers.

## Optimization

Deep learning problems can be formulated as optimization problems. Optimization strategies consist of minimizing a loss function or maximizing a gain function. Note these are mathematically equivalent since flipping the sign of the function converts a minimization problem into maximization and vice versa.

Similarly to other supervised learning systems in machine learning, the following cost (minimization) functions are used:

-  MLE (maximum likelihood estimation) or cross-entropy in classification. Minimizing cross-entropy is the same as maximizing the likelihood of the correct class $\theta_{MLE}$.

$$ CE = - \log( \theta_{MLE} ) $$

- MSE (mean squared error) or MAE (mean absolute error) in regression. These average the distance between predicted and true values based on the $\ell_2$ and $\ell_1$ norm respectively.

### Algorithms

There is a large number of alternatives for learning the optimal set of weights for each neuron. And, as a general rule, there is no algorithm that outperforms the rest.

Many of these methods have in common that are based on moving model parameters in the opposite direction of the gradient of the cost function ($\nabla E$). For a parameter vector $\theta$, a basic update is

$$ \theta_{t+1} = \theta_t - \alpha \nabla_{\theta} E $$

Two important choices in this update are:

- The size of the step $\alpha$, also called the learning rate. It's the distance traveled by the algorithm each iteration. A value that is too small will make the learning slow, while one that is too large may cause the algorithm to diverge. A usual compromise is to make the step size adaptive, shrinking with each iteration $t$.

$$ \alpha_t = \frac{\alpha}{\sqrt{t}} $$

- *Momentum*. An additional term that can be added to imitate the effect of actual physical momentum on the search process.

Note most of the time it is not possible to ensure that the algorithm will reach the *global* minimum instead of a *local* one.

### Backpropagation

Optimizations algorithms generally require the gradient of the loss (or gain) function. *Backpropagation* offers an efficient method to compute it. It is based on the chain rule to compute partial derivatives.

$$
\nabla_a E = \frac{\partial E}{\partial a} =
\frac{\partial E}{\partial z} \frac{\partial z}{\partial y}\frac{\partial y}{\partial x} \cdots
\frac{\partial b}{\partial a}
$$

First, the algorithm sweeps through the network, starting from the inputs of the network until it reaches the end. Then it computes the cost (or error) function $E(·)$, and makes the way back using the chain rule to compute the gradients at each step.
The key idea is that intermediate derivatives can be reused across different paths through the network.

The computed gradients can then be used to minimize the cost.
For a specific weight $w_i$, an update moves its value in the opposite direction of the gradient of the cost function a distance controlled by the learning rate $\alpha$.

$$ *w_i = w_i - \alpha \frac{\partial E}{\partial w_i} $$

## Size of the data

The amount of data matters matters more in deep learning than in any other field of machine learning. Models can reach a vast number of parameters, and the available data may not be sufficient for them to generalize well. More data can improve model performance.

One way of improving the performance without increasing the amount of data is *transfer learning*. It consists of using already trained networks for similar or more generic tasks and tune just the upper layers (those closer to the output) with problem-specific data.  The feature-extraction layers can be retained, reducing the number of parameters that need to be trained.

An alternative way of gathering more data is generating it from the original samples. This is called *data augmentation*. It involves preprocessing the original data to add noise or perform transformations that generate new samples. It has the additional advantage of increasing the robustness of the model.

Because datasets can be large, training data is usually divided into batches rather than fed to the optimization algorithm all at once. This approach, called *minibatch training*, can reduce computational costs and may improve convergence. In *batch training*, the entire dataset is processed as a single batch.

At the same time, because the training process demands massive amounts of data and it is iterative, it is useful to pass the same data to the optimization algorithm more than once. An *epoch* is one complete pass through all training batches. The number of epochs indicates how many times the model processes the training data.

# The big picture

The architectures described in this notebook (FFNNs, CNNs and RNNs) are only the foundations of supervised deep learning. More complex solutions build on the concepts explained here.
And also inside deep learning there are other fundamentally different approaches to learning.
- Unsupervised learning models work with unlabeled data: there is no target output. These models explore the data and assign labels themselves based on uncovered relationships.
- Reinforcement learning models (called *agents*) learn through trial and error by interacting with a dynamic environment.

<img src="img/areas-of-machine-learning.png" style="display:block; max-width:80%; margin:auto;" />

# References
1. García, Mariano, Santiago Zazo, and Miguel Ángel García. 2019. *Signal Analysis for Communications. Second Part: Statistical Signal Processing*. ETSIT - UPM (Dpto. de Señales, Sistemas y Radiocomunicaciones).
1. Géron, Aurélien. 2017. *Hands-on Machine Learning with Scikit-Learn and Tensorflow : Concepts, Tools, and Techniques to Build Intelligent Systems*. Sebastopol, CA: O’Reilly Media.
1. Artley, Brendan. 2022. *Training a Neural Network by Hand*. Towards Data Science. https://towardsdatascience.com/training-a-neural-network-by-hand-1bcac4d82a6e/
1. Brownlee, Jason. 2017. *Long Short-Term Memory Networks With Python: Develop Sequence Prediction Models With Deep Learning*. https://machinelearningmastery.com/lstms-with-python/
1. R. R. Selvaraju, M. Cogswell, A. Das, R. Vedantam, D. Parikh and D. Batra. 2017. *Grad-CAM: Visual Explanations from Deep Networks via Gradient-Based Localization*. IEEE International Conference on Computer Vision (ICCV), Venice, 2017, pp. 618-626. doi: 10.1109/ICCV.2017.74.
1. Olah, et al. *The Building Blocks of Interpretability*, Distill, 2018. https://distill.pub/2018/building-blocks
1. Karen Simonyan and Andrew Zisserman. *Very Deep Convolutional Networks for Large Scale Image Recognition*. 2014. https://arxiv.org/pdf/1409.1556.pdf
1. Sebastian Ruder. *An overview of gradient descent optimization
algorithms*. 2016. https://arxiv.org/pdf/1609.04747
1. R2RT. *Written Memories: Understanding, Deriving and Extending the LSTM*. 2016. https://r2rt.com/written-memories-understanding-deriving-and-extending-the-lstm.html
1. Olah, Christopher. *Understanding LSTM networks*—colah’s blog. 2015. https://colah.github.io/posts/2015-08-Understanding-LSTMs/
1. Tensorflow. *Text generation with an RNN*. https://www.tensorflow.org/tutorials/text/text_generation
