---
title: "ML Chronologically: From Linear Regression to World Models"
showTableOfContents: true
date: 2026-08-31
draft: false
description: "Explore the evolution of machine learning, from linear regression and neural networks to transformers, generative AI, and modern world models."
tags:
  - machine-learning
  - deep-learning
  - artificial-intelligence
  - neural-networks
  - machine-learning-algorithms
  - transformers
  - generative-ai
  - world-models
  - jepa
  - computer-vision
  - natural-language-processing
  - reinforcement-learning
---

## Introduction

The tech industry is on steroids with ML. Developments that used to take more than 10 years now happen in less than a year because of AI. Many things are taken for granted and treated as magic, but I do not want to treat them as a black box. I want to understand it all from the beginning.

## Motivation

I was semi-unemployed and bored, so I dedicated a week to ML. I wanted to learn everything from linear regression to multimodal models and state-of-the-art research on world models. This is my attempt to document things, since I still do not have the habit of documenting digitally. I wrote notes in a physical notebook during that week and am typing this up afterward. Hope you like it; if not, I don't even care, it's for me.

## Linear Regression (1800)

Linear Regression is the simplest fundamental supervised learning algorithm, used to model the relationship between a dependent variable and one or more independent variables. The goal is to find the best-fitting straight line or hyperplane that represents the association between these variables.
![linearregression](/imgs/linearregression.png)

The training process starts with a random line, calculates the error (using MSE or RSS), and iteratively minimizes that error by adjusting the slope and intercept.

## K-Nearest Neighbors (1951)

K-Nearest Neighbors (KNN) is another simple supervised learning algorithm used for both classification and regression. It is a lazy learner algorithm, which means it does not learn a model during training. Instead, it computes predictions at inference time.

Main principle: "If it walks like a duck and quacks like a duck, it is a duck."

KNN Classification → majority vote of the nearest neighbors.
KNN Regression → average of the nearest neighbors' values.
![knn](/imgs/knn.png)

In the example above, the value of $k$ was 5. What if $k$ were 3? It would be classified as a circle instead. So $k$ is a hyperparameter tuned according to the data during the validation step. Another use case is clustering using a distance matrix.

{{< katex >}}

## Perceptron (1958)

A Perceptron is one of the simplest forms of an artificial neuron and is commonly used for binary classification. It works when data is linearly separable by a line (or hyperplane).
![perceptron](/imgs/perceptron.png)

### How Does a Perceptron Learn?

Unlike KNN, which mainly stores the training data, a perceptron actually **learns parameters**.

During training, it learns:

1. The weights $w_i$
2. The bias $b$

#### 1. Compute the Weighted Sum

$$
z = \sum_{i=1}^{n} w_i x_i + b
$$

#### 2. Apply the Step Function

$$
\hat{y} =
\begin{cases}
1 & \text{if } z \geq 0 \\
0 & \text{otherwise}
\end{cases}
$$

#### 3. Calculate the Error

$$
\text{error} = y - \hat{y}
$$

#### 4. Update the Weights

$$
w_i \leftarrow w_i + \eta (y - \hat{y})x_i
$$

where $\eta$ is the **learning rate**.

#### 5. Update the Bias

$$
b \leftarrow b + \eta (y - \hat{y})
$$

#### 6. Repeat for Multiple Epochs

The perceptron processes the training dataset repeatedly.

One complete pass through the entire training dataset is called an **epoch**.

## Naive Bayes (1960)

Naive Bayes is also a supervised learning algorithm based on Bayes' theorem. Here, "naive" means every feature is assumed to be conditionally independent of the others given the class.

Bayes' theorem describes how we update the probability of an event when we obtain new evidence.

The formula is:

$$
P(A \mid B) = \frac{P(B \mid A)P(A)}{P(B)}
$$

Where:

- $P(A \mid B)$: probability of $A$ given $B$ (**posterior**)

- $P(B \mid A)$: probability of $B$ given $A$ (**likelihood**)

- $P(A)$: probability of $A$ before observing the evidence (**prior**)

- $P(B)$: probability of observing $B$ (**evidence**)

With conditional independence assumption (Naive Bayes):

$$P(A|B,C,D,E,\ldots,N) = \frac{P(B|A) \cdot P(C|A) \cdot P(D|A) \cdot P(E|A) \cdots P(N|A) \cdot P(A)}{P(B,C,D,E,\ldots,N)}$$

### Example

| Person | COVID (Yes/No) | Flu (Yes/No) | Fever (Yes/No) |
| ------ | -------------- | ------------ | -------------- |
| 1      | Yes            | No           | Yes            |
| 2      | No             | Yes          | Yes            |
| 3      | Yes            | Yes          | Yes            |
| 4      | No             | No           | No             |
| 5      | Yes            | No           | Yes            |
| 6      | No             | No           | Yes            |
| 7      | Yes            | No           | Yes            |
| 8      | Yes            | No           | No             |
| 9      | No             | Yes          | Yes            |
| 10     | No             | Yes          | No             |

#### Step 1: Prior Probability

$$P(\text{fever} = \text{yes}) = \frac{7}{10}$$

$$P(\text{fever} = \text{no}) = \frac{3}{10}$$

#### Step 2: Conditional Probability

To compute this, for each feature we count how often it appears with `Fever = Yes` and `Fever = No`, and divide by the total number of `Yes` (7) and `No` (3) rows in the data.

|       | Yes           | No            |
| ----- | ------------- | ------------- |
| COVID | $\frac{4}{7}$ | $\frac{1}{3}$ |
| Flu   | $\frac{3}{7}$ | $\frac{1}{3}$ |

#### Bayes' Theorem Formulas

Given Person (Flu, COVID):

$$P(\text{Fever = Yes} \mid \text{Flu, COVID}) = P(\text{Flu} \mid \text{Yes}) \cdot P(\text{COVID} \mid \text{Yes}) \cdot P(\text{Yes})$$

$$= \frac{3}{7} \times \frac{4}{7} \times \frac{7}{10} = \frac{84}{490} = 0.171$$

$$P(\text{Fever = No} \mid \text{Flu, COVID}) = P(\text{Flu} \mid \text{No}) \cdot P(\text{COVID} \mid \text{No}) \cdot P(\text{No})$$

$$= \frac{1}{3} \times \frac{1}{3} \times \frac{3}{10} = \frac{3}{90} = 0.033$$

So here probability of person having fever is more than not having fever when having covid and flu so it's classified as fever.

## Backpropagation (1986)

Let's take an example of a Multi-Layer Perceptron (MLP):
![mlp](/imgs/mlp.png)

It learns through Backpropagation, the algorithm neural networks use to adjust weights and reduce prediction errors. It works backward through the network and calculates how much each weight contributed to the error.

The core idea is:

- Forward Pass: Data flows through the network → prediction
- Calculate Error: Compare the prediction to the actual answer
- Backward Pass: Error flows backward → calculate how much to adjust each weight
- Update Weights: Adjust weights to reduce error

### The Chain Rule

The chain rule tells you how to find the total effect when something changes through multiple steps.

In one sentence: If A affects B, and B affects C, then the total effect of A on C = (effect of A on B) × (effect of B on C).
Let's take a component from our MLP and see how weight $w_{1z}$ affects the cost function.

![chainrule](/imgs/chainrule.png)

The cost depends on $w_{1z}$ through this path: $w_{1z} \rightarrow z \rightarrow a_0 \rightarrow C$

$$\frac{\partial C}{\partial w_{1z}} = \frac{\partial C}{\partial a_0} \cdot \frac{\partial a_0}{\partial z} \cdot \frac{\partial z}{\partial w_{1z}}$$

**Each term:**

- $\frac{\partial z}{\partial w_{1z}} = a_1$ (because $z = w_{1z} \cdot a_1 + b_z$)
- $\frac{\partial a_0}{\partial z} = \sigma'(z)$ (activation slope)
- $\frac{\partial C}{\partial a_0} = 2(a_0 - y)$ (because $C = (a_0 - y)^2$)

**Final gradient:**
$$\frac{\partial C}{\partial w_{1z}} = 2(a_0 - y) \cdot \sigma'(z) \cdot a_1$$
We can apply the chain rule in the same way to compute the gradient with respect to the bias.
Similarly, we can derive the gradient for $w_{11}$:
![chainrule](/imgs/chainrule2.png)
**Path**: $x_1 \rightarrow H_1 \rightarrow a_1 \rightarrow z \rightarrow a_0 \rightarrow C$
$$\frac{\partial C}{\partial w_{11}} = \frac{\partial C}{\partial a_0} \cdot \frac{\partial a_0}{\partial z} \cdot \frac{\partial z}{\partial a_1} \cdot \frac{\partial a_1}{\partial H_1} \cdot \frac{\partial H_1}{\partial w_{11}}$$

## Decision Trees (1986)

A decision tree is a method for making decisions based on conditions at parent nodes. If a decision tree classifies items, it's called a classification tree; if it predicts continuous values, it's a regression tree.

Example:
![decisiontree](/imgs/decisiontree.png)
This is an example of a regression tree, as it predicts continuous values.

### How to Build a Decision Tree (How It Learns)

The key problem is deciding which feature to split on first. There are several criteria to measure this:

1. **Information Gain (Entropy)** - Measures entropy reduction
2. **Gini Gain (Gini Index)** - Measures impurity reduction
3. **Gain Ratio** - Corrects for features with many values
4. **Chi-Square Test** - Tests statistical significance
5. **Variance Reduction** - For regression trees

---

#### Formulas

| Metric                 | Formula                                                            |
| ---------------------- | ------------------------------------------------------------------ |
| **Information Gain**   | $IG(D,A) = Entropy(D) - \sum_v \frac{\|D_v\|}{\|D\|} Entropy(D_v)$ |
| **Gini Gain**          | $GiniGain(D,A) = Gini(D) - \sum_v \frac{\|D_v\|}{\|D\|} Gini(D_v)$ |
| **Gain Ratio**         | $GR(D,A) = \frac{IG(D,A)}{SplitInfo(D,A)}$                         |
| **Chi-Square**         | $\chi^2 = \sum_{i,j} \frac{(Observed - Expected)^2}{Expected}$     |
| **Variance Reduction** | $VR(D,A) = Var(D) - \sum_v \frac{\|D_v\|}{\|D\|} Var(D_v)$         |

---

### Example: Finding the Root Node Using Information Gain

| Outlook  | Temperature | Humidity | Windy | Play?   |
| -------- | ----------- | -------- | ----- | ------- |
| sunny    | hot         | high     | false | **No**  |
| sunny    | hot         | high     | true  | **No**  |
| overcast | hot         | high     | false | **Yes** |
| rain     | mild        | high     | false | **Yes** |
| rain     | cool        | normal   | false | **Yes** |
| rain     | cool        | normal   | true  | **No**  |
| overcast | cool        | normal   | true  | **Yes** |
| sunny    | mild        | high     | false | **No**  |
| sunny    | cool        | normal   | false | **Yes** |
| rain     | mild        | normal   | false | **Yes** |
| sunny    | mild        | normal   | true  | **Yes** |
| overcast | mild        | high     | true  | **Yes** |
| overcast | hot         | normal   | false | **Yes** |
| rain     | mild        | high     | true  | **No**  |

**Summary**: 14 total, 9 Yes, 5 No

---

#### Step 1: Calculate Initial Entropy

$$Entropy(D) = -\frac{9}{14}\log_2\left(\frac{9}{14}\right) - \frac{5}{14}\log_2\left(\frac{5}{14}\right)$$

$$= -0.643(-0.644) - 0.357(-1.485) = 0.94 \text{ bits}$$

---

#### Step 2: Try Splitting on "Outlook"

#### Sunny (5 records): 2 Yes, 3 No

$$Entropy(Sunny) = -\frac{2}{5}\log_2\left(\frac{2}{5}\right) - \frac{3}{5}\log_2\left(\frac{3}{5}\right) = 0.971$$

#### Overcast (4 records): 4 Yes, 0 No

$$Entropy(Overcast) = 0 \text{ (Pure!)}$$

#### Rain (5 records): 3 Yes, 2 No

$$Entropy(Rain) = -\frac{3}{5}\log_2\left(\frac{3}{5}\right) - \frac{2}{5}\log_2\left(\frac{2}{5}\right) = 0.971$$

---

#### Step 3: Calculate Information Gain

$$IG(Outlook) = Entropy(D) - \left[\frac{5}{14}(0.971) + \frac{4}{14}(0) + \frac{5}{14}(0.971)\right]$$

$$= 0.94 - 0.694 = 0.246$$

---

#### Step 4: Compare with Other Features

| Feature     | Information Gain |
| ----------- | ---------------- |
| **Outlook** | **0.246**        |
| Humidity    | 0.151            |
| Windy       | 0.049            |
| Temperature | 0.029            |

---

#### Result

**The root node should split on "Outlook"** because it has the highest information gain (0.246).

![decisiontree2](/imgs/decisiontree2.png)

## Recurrent Neural Network (1986)

We saw neural networks for fixed-size inputs, but what if the input has variable length like time-series data (e.g., stock data, power consumption, etc.)? In these cases, we use Recurrent Neural Networks (RNNs).

### RNN Architecture

![rnn](/imgs/rnnarch.png)

Despite this breakthrough, standard RNNs are not used widely on long sequences because of the **vanishing gradient** problem. When we unroll an RNN over many time steps, gradients can shrink toward zero during backpropagation.

### RNN Unrolling (Vanishing/Exploding Gradient)

RNNs are unrolled as follows during training and inference:
![rnnun](/imgs/rnnunrolling.png)

During backpropagation through time, we repeatedly multiply by the recurrent weight at each step: if it is $< 1$, the gradient shrinks exponentially and vanishes when unrolled too far.

The term $W_2$ appears in the multiplication because, by the chain rule, taking partial derivatives through the unrolled time steps multiplies the local derivatives together. Similarly, if the weight in the unrolling step is $> 1$, it causes an **exploding gradient**.

## Support Vector Machine (1992-1995)

Support Vector Machine (SVM) is another supervised learning technique for classification and regression tasks. It tries to find the best hyperplane that separates different classes in the data. The main goal of SVM is to maximize the margin between the two classes. The larger the margin, the better the model generalizes to new, unseen data.
![svm](/imgs/svm.png)
Using SVM, we try to maximize $d$ as much as possible. The closest data points to the hyperplane are called **support vectors**.

If data is not linearly separable, we use the kernel trick to map it into a higher-dimensional space and then apply SVM.

## Bagging (1994)

Bagging (Bootstrap Aggregating) is a parallel ensemble learning technique. The idea is to train multiple base models independently and in parallel on different bootstrapped samples of the training data, and then aggregate their predictions.
![bagging](/imgs/bagging.png)

## Boosting (1995)

Boosting is a sequential ensemble learning technique that combines multiple weak learners to form a strong learner in order to improve model accuracy.

The basic principle behind boosting is to train weak learners sequentially and combine their predictions into one strong rule.
![boosting](/imgs/boosting.png)
If a base learner misclassifies a data point, that point is given a higher weight for the next base learner.
The example above is a type of boosting called **AdaBoost** (Adaptive Boosting).

## Long Short-Term Memory (1997)

To solve the vanishing gradient problem, **LSTM** (Long Short-Term Memory) was introduced as an improved type of RNN. An LSTM uses two state paths: a cell state for long-term memory and a hidden state for short-term memory.

![lstm](/imgs/lstm.png)

It looks complicated, I know, but take it one gate at a time and you'll get it. The forget and input gates control what gets removed from and added to the cell state (long-term memory), while the output gate controls what goes into the hidden state (short-term memory), using sigmoid and tanh activations.

LSTMs are also unrolled for time-varying data or sequences of variable length.

## CNNs (1998)

CNNs were introduced by Yann LeCun through the famous LeNet-5. The need for CNNs comes down to two main reasons:

- In a fully connected network, connections become massive and computationally inefficient for large images.
- A fully connected network doesn't naturally understand that nearby pixels are spatially related.

### High-Level Design of Convolutional Neural Networks

![conv](/imgs/conv.png)
Images pass through convolutional layers to extract feature maps, and the flattened feature vector is passed to a fully connected layer for prediction.

### Components of CNNs

#### Padding

Since edge pixels contribute less to features (because the filter visits them fewer times), we use padding. Padding adds an extra border of pixels, usually 0.

#### Stride

Stride is the step size the filter takes when moving horizontally and vertically across the input.

#### Filters

Filters are used for purposes like edge detection, blur, sharpen, Gaussian blur, etc., and their values are learned during the training process.

Input Image (6×6)

|     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- |
| 10  | 20  | 30  | 40  | 50  | 60  |
| 15  | 25  | 35  | 45  | 55  | 65  |
| 20  | 30  | 40  | 50  | 60  | 70  |
| 25  | 35  | 45  | 55  | 65  | 75  |
| 30  | 40  | 50  | 60  | 70  | 80  |
| 35  | 45  | 55  | 65  | 75  | 85  |

Filter (3×3)

|     |     |     |
| --- | --- | --- |
| -1  | 0   | 1   |
| -2  | 0   | 2   |
| -1  | 0   | 1   |

Output (4×4)

Input \* filter =

|     |     |     |     |
| --- | --- | --- | --- |
| 80  | 80  | 80  | 80  |
| 80  | 80  | 80  | 80  |
| 80  | 80  | 80  | 80  |
| 80  | 80  | 80  | 80  |

##### Formula for Output Height and Width

$$N_{out,h} = \left\lfloor \frac{N_{in,h} - F_h + 2P}{S} \right\rfloor + 1$$

$$N_{out,w} = \left\lfloor \frac{N_{in,w} - F_w + 2P}{S} \right\rfloor + 1$$

where $F$ is filter size, $S$ is stride size, and $P$ is the number of padding layers.

#### Pooling Layer

Pooling reduces the spatial size of feature maps while keeping the most important information. The two main types are **Max Pooling** and **Average Pooling**.

##### Input Matrix

|     |     |     |     |
| --- | --- | --- | --- |
| 8   | 5   | 6   | 2   |
| 3   | 9   | 1   | 4   |
| 7   | 2   | 8   | 5   |
| 1   | 6   | 3   | 9   |

Pool size 2×2 and stride of 2

##### Output Matrix

|     |     |
| --- | --- |
| 9   | 6   |
| 7   | 9   |

##### Output Size

$$N_{out,h} = \left\lfloor \frac{N_{in,h} - F_h}{S} \right\rfloor + 1$$

$$N_{out,w} = \left\lfloor \frac{N_{in,w} - F_w}{S} \right\rfloor + 1$$

Padding is generally not used in pooling.
![convg](/imgs/convgenerally.png)
When designing a convolutional neural network, we repeat stacks of convolution and pooling layers.

## Gradient Boosting Machine (2001)

Gradient Boosting is a type of boosting (explained above). Base learners are generated sequentially so that each new learner corrects the errors of the previous ones by optimizing the loss function (using gradient descent on residuals).

The 3 main components are:

- A loss function to be minimized
- A weak learner for making predictions
- An additive model with regularization to prevent overfitting (adding an extra penalty to the loss so the model is discouraged from becoming unnecessarily complex or having overly large weights)

## Restricted Boltzmann Machine (2002)

A Restricted Boltzmann Machine (RBM) is a probabilistic unsupervised learning technique historically used in areas like recommendation systems.
It has two layers (visible and hidden) that are fully connected to each other, with no intra-layer connections.
![rbm](/imgs/rbm.png)
For example, in video recommendations, the visible input can be videos watched, and the hidden layer learns latent features like genre or style.

## Random Forests (2004)

Random Forests is a bagging method (parallel ensemble learning) where we create bootstrapped datasets and build a decision tree on each, repeating this multiple times and aggregating (voting/averaging) their outputs at inference. (Building decision trees and bagging are explained above.)

For evaluation, we can use out-of-bag (OOB) samples.

We can also tune the number of features considered at each split, evaluate the resulting forest, and pick the configuration with the highest accuracy.

Random forests can also be used for imputing missing values and clustering.

## Deep Belief Network (2006)

A Deep Belief Network (DBN) is a stack of unsupervised networks such as Restricted Boltzmann Machines.
The hidden layer of the first RBM serves as the visible layer for the second RBM, and so on.
Connections exist between layers of adjacent RBMs, not within the same layer.
![dbn](/imgs/dbn.png)

## AlexNet (2012)

One of the landmark CNN architectures, AlexNet has 8 learned layers and roughly 60M parameters.
![alexnet](/imgs/alexnetarch.png)
Use [this](https://tensorspace.org/index.html) for visualization.

## Word2Vec and GloVe (2013-2014)

Word2Vec is a **neural network-based** method that learns word embeddings from large text corpora, developed by Google in 2013.

**Main idea:** A word is best understood by the company it keeps (the context words around it).
![word2vec](/imgs/word2vec.png)

In training, we feed a word (e.g., as a one-hot vector) and ask the network to predict the surrounding or next word. We calculate the error using cross-entropy loss and adjust the weights through backpropagation. After training, the weights in the hidden or projection layer give us the word embeddings. (Also, it's not a teddy bear, it's softmax, haha.)
After training, we see:
![word2vecg](/imgs/word2vecgraph.png)
As shown above, words like "Dhoom" and "Dhoom" end up close together because the words before and after them are similar.

GloVe stands for Global Vectors. GloVe is a **matrix factorization-based** method that combines:

- Global matrix factorization (captures global corpus statistics)
- Local context windows (captures local context)

#### Data

**Sentence 1:** I love physics
**Sentence 2:** I love geeking

**Vocabulary:** [I, love, physics, geeking]

---

#### Window Size = 1

#### Co-occurrence Matrix

|             | I   | love | physics | geeking |
| ----------- | --- | ---- | ------- | ------- |
| **I**       | 0   | 2    | 0       | 0       |
| **love**    | 2   | 0    | 1       | 1       |
| **physics** | 0   | 1    | 0       | 0       |
| **geeking** | 0   | 1    | 0       | 0       |

#### Matrix Factorization

$$X \approx WC^T$$

Where $W$ contains the word vectors (reduced to 2 dimensions):
We first randomly initialize $W$ and $C$, try to reconstruct the co-occurrence matrix $X$, calculate the error, and update our matrices.

| Word    | Vector         |
| ------- | -------------- |
| I       | $[0.48, 0.52]$ |
| love    | $[0.72, 0.75]$ |
| physics | $[0.71, 0.74]$ |
| geeking | $[0.70, 0.73]$ |

#### Key Observation

**physics** and **geeking** have identical co-occurrence patterns → **similar vectors**,
because both appear only with **love** in a window of 1.

#### The Intuition

$$\text{Text} \rightarrow \text{Co-occurrence} \rightarrow \text{Matrix} \rightarrow \text{Factorization} \rightarrow \text{Embeddings}$$

**A word's meaning is learned from the company it keeps.**

## VGG16 and GoogLeNet (2014)

Both are CNN-based architectures; VGG16 has 16 weight layers and around 138M parameters.
![vgg16](/imgs/vgg16.png)

## Sequence to Sequence (2014)

Sequence to Sequence (Seq2Seq) is an encoder-decoder neural network. Internally, it uses LSTMs inside both the encoder and decoder stacks, commonly for tasks like translation. In our example, we look at English-to-Spanish translation.
![seq2seq](/imgs/seq2seq.png)
It is sequential and slow; we unroll the LSTM to retain longer context.

#### Teacher Forcing

Feeding the known ground-truth target token as the next input during training, rather than feeding the model's own (potentially wrong) predicted token.

## XGBoost (2014)

An advanced implementation of gradient boosting designed for computational speed and model efficiency. It supports distributed computation, out-of-core computing, parallelization, and cache optimization.

## Attention (2015)

The problem with basic Seq2Seq is that unrolling LSTMs compresses the entire input sentence into a single fixed-size context vector, causing it to forget early words in long inputs (like a 1,000-page document).

The main idea of Attention is to add direct paths from all encoder states to the decoder (one per input token), so each step of the decoder can look directly at relevant parts of the input.
![attention](/imgs/attention.png)
The benefit is giving the decoder direct access to different parts of the input sequence instead of forcing all information through one final encoder state.

## ResNet (2015)

- ResNet is a CNN architecture (up to 152 layers in the original paper) that overcomes the degradation/vanishing gradient problem in very deep networks.
- It introduces "skip connections" (residual connections), enabling the training of very deep networks without gradients vanishing.
  ![resnet](/imgs/resnet.png)

## Transformer "Attention Is All You Need" (2017)

### Architecture

The Transformer is a neural network with a different mechanism for processing sequences in parallel. It also contains an encoder-decoder stack.
![attention](/imgs/transformer.png)

### Components

#### Word Embeddings

I won't go into detail here. Representing words as numbers was covered in the Word2Vec/GloVe section above.

#### Positional Encoding

Word order matters in sentences: "I eat chicken" and "Chicken eat me" have the exact same words but completely different meanings. So we add unique positional values to word embeddings, computed using alternating sine and cosine waves.

#### Self-Attention

With self-attention, we calculate how strongly each word relates to every other word (including itself). The Query, Key, and Value vectors are computed by multiplying the (word embedding + positional encoding) by learned weight matrices.
![selfatt](/imgs/selfattention.png)

#### Residual Connection

The self-attention output is added back to its input (word embedding + positional encoding). This is called a residual connection. It is useful because:

1. It prevents information loss
2. It makes learning an identity function easy
3. It helps gradients flow through deep Transformers

#### Encoder-Decoder Attention

Similar to self-attention, except Keys and Values come from the encoder while Queries come from the decoder. This lets the decoder focus on the most relevant parts of the input sentence (e.g., deciding which word to translate next).

In the paper *"Attention Is All You Need"*, 6 stacked layers with 8 attention heads were used.

## BERT "Encoder-Only Transformer" (2018)

- Encoder-only Transformer.
- Useful for clustering similar sentences or documents.
- Uses bidirectional self-attention to create context-aware embeddings.
- The ability to embed and cluster similar sentences/documents is a key foundation for Retrieval-Augmented Generation (RAG).
- Another common use case is sentiment analysis.

#### Training

Training typically happens in 2 phases:

1. Pretraining to understand language
2. Fine-tuning to learn a specific task

## GPT Series "Decoder-Only Transformer" (2018 onward)

- Decoder-only Transformer.

### Training

It uses a transfer learning approach:

1. Pretraining: Train the GPT architecture to predict next tokens and understand language structure
2. Fine-tuning: Use transfer learning to adapt the model to a specific task

#### Problems with Fine-Tuning

- Still requires a lot of labeled data
- Easy to overfit
- Not how humans learn
- Less fluid for general-purpose language tasks

### In-Context / Meta-Learning

1. Zero-shot learning
   Introduced prominently with GPT-2: performing a specific task given only an instruction and input.
2. One-shot learning
   Giving 1 example in the prompt.
3. Few-shot learning
   Giving multiple examples in the prompt.

GPT-3 popularized all of these prompting techniques.

## Diffusion Models (2015 theory, 2020 practical products)

Diffusion models are generative models used for image generation, video generation, and more.
They are quite mathematically heavy; I'll study them more deeply and write about them in the future.

### CLIP (by OpenAI)

CLIP (Contrastive Language-Image Pre-Training) is a model by OpenAI that contains an image encoder and a text encoder. An image and its matching caption are mapped close together in a shared multimodal embedding space.
![clip](/imgs/clip.png)

### General Algorithm for Training Diffusion Models

![diffusion](/imgs/diffusion.png)

## Multimodal Models (2020)

- Here, "multimodal" refers to handling different data modalities (text, image, audio, etc.).
- Different techniques are used to support multimodality, including:

1. Feature-level fusion
   ![flvlf](/imgs/featurelvlfusion.png)
2. Native multimodality
   ![native](/imgs/native.png)

## Lightweight Distillation & Quantization (2020)

### Distillation

The process of transferring knowledge from a larger, more complex model (referred to as the teacher) to a smaller, more efficient model (the student).
![distillation](/imgs/distillation.png)

### Quantization

Quantization maps values from a high-precision set to a smaller, lower-precision set. It reduces the precision of weights (and often activations) in neural networks.
For example, reducing from FP32 to INT8. One cool engineering project using it is [AirLLM](https://github.com/lyogavin/airllm).

## World Models and JEPA (2022)

LeCun's philosophy: "Real intelligence does not start in language. It starts in the world."
The development of JEPA builds on stepping stones like Siamese Networks, avoiding representation collapse, and Barlow Twins.

**World Model:** Put simply, common sense can be seen as a collection of internal models of the world that tell an agent what is likely, what is plausible, and what is impossible. Using such models, an agent can learn new skills with very few trials, predict consequences, reason, and plan.

**JEPA** stands for Joint Embedding Predictive Architecture.

As the name suggests, we observe the environment at time $x(t)$, pass it through an encoder to get an embedding, and try to predict the embedding at $x(t+1)$. We also encode the actual $x(t+1)$ and minimize prediction error in embedding space. Through this process, the network learns a world model (for example, predicting what happens next in dashcam video).
![jepa](/imgs/jepa.png)

### V-JEPA, VLMs, VLAs, and VL-JEPA

LeCun asks an interesting question: "How can an agent perform a task if it doesn't know the consequences of its actions?"

He argues that JEPA-style architectures are suited for physical intelligence and visual understanding rather than purely text-based LLMs, noting that humans develop intelligence through vision and physical experience (gravity, touch, etc.) before language.

#### V-JEPA and VLM

Both aim to understand images and video. CLIP from OpenAI is an example of a VLM. In V-JEPA, the network does not learn language, only visual representations.
JEPA/VL-JEPA research has demonstrated strong parameter/data efficiency in specific controlled benchmarks, while V-JEPA itself is primarily a visual representation/world-modeling approach rather than a direct VLM competitor.

#### Problems with VLA

- Difficulty of scaling behavior cloning
- Lack of explicit planning

World models aim to solve both of these issues.

## Reference

1. [StatQuest with Josh Starmer](https://www.youtube.com/@statquest)
2. [3Blue1Brown](https://www.youtube.com/@3blue1brown)
3. [Datamining](https://comp.ku.edu.np/)
