# Lecture 5: Deep Learning

> Introduction to Computer Science · VGU · Final Exam Study Notes  
> Source: **Week07 08.pdf** (99 slides). Basic English, concise definitions, formulas, diagrams and examples.

## Contents

| Section | Topic | Slides |
|---|---|---:|
| 1 | Deep Learning, Perceptron and Neural Networks | 1–8 |
| 2 | Learning a Perceptron, Loss Functions and Gradient Descent | 9–21 |
| 3 | Backpropagation and Multi-layer Perceptron | 22–43 |
| 4 | Convolutional Neural Networks (CNNs) | 44–65 |
| 5 | Stride, Padding, Pooling and AlexNet | 66–82 |
| 6 | Training CNNs and Mini-batch Gradient Descent | 83–86 |
| 7 | Preprocessing, Architecture, Initialization and Learning Rate | 87–97 |
| 8 | Dropout | 98–99 |

---

## 1. Deep Learning, Perceptron and Neural Networks

### 1.1. What is Deep Learning?

**Deep Learning (DL)** uses neural networks with multiple layers to learn representations and predictions from data.

The lecture summarizes the rise of deep learning as:

**Deep Learning = Known Algorithms + Computing Power + Big Data**

| Period | Main Development |
|---|---|
| 1950s | Age of the Perceptron; Rosenblatt (1957) |
| 1969 | Perceptrons — Minsky and Papert |
| 1980s | Age of Neural Networks; backpropagation (1986, Hinton and collaborators) |
| 1990s | Age of Graphical Models |
| 2000s | Age of Support Vector Machines (SVMs) |
| 2010s | Age of Deep Networks |

Slide 46 highlights deep learning as one of the breakthrough technologies of 2013, including object recognition and speech translation.

### 1.2. Perceptron

A **perceptron** is a basic computational unit of a neural network. It computes a weighted sum of inputs, adds a bias, and applies an activation function.

$$
z=\sum_{i=1}^{N}w_ix_i+b,\qquad \hat y=f(z)
$$

| Symbol | Meaning |
|---|---|
| $x_i$ | Input feature |
| $w_i$ | Weight: strength of an input connection |
| $b$ | Bias: adjustable offset |
| $z$ | Weighted sum (pre-activation) |
| $f$ | Activation function |
| $\hat y$ | Predicted output |

~~~mermaid
flowchart LR
    X1["Input x1"] -->|w1| S["Weighted sum"]
    X2["Input x2"] -->|w2| S
    XN["Input xN"] -->|wN| S
    B["Bias b"] --> S
    S --> F["Activation f"]
    F --> Y["Output"]
~~~

**Activation function:** Transforms the weighted sum into the output of a neuron. Nonlinear activations allow networks to represent nonlinear relationships.

The lecture lists step, sigmoid, tanh and ReLU. Their standard formulas below are supplementary study aids.

| Activation | Formula | Output |
|---|---|---|
| Step | $f(z)=1$ if $z\geq0$, otherwise $0$ | 0 or 1 |
| Sigmoid | $f(z)=1/(1+e^{-z})$ | (0, 1) |
| Tanh | $f(z)=\tanh(z)$ | (-1, 1) |
| ReLU | $f(z)=\max(0,z)$ | Non-negative |
| Linear | $f(z)=z$ | Any real number |

**Example:** For inputs 2 and 3, weights 0.5 and 1, and bias -1, the weighted sum is $2(0.5)+3(1)-1=3$. ReLU produces 3.

In simplified diagrams the weighted sum and activation may be combined into one neuron and the bias may be hidden.

### 1.3. Neural Network and MLP

A **neural network** is a collection of connected neurons. A **Multi-layer Perceptron (MLP)** has an input layer, one or more hidden layers, and an output layer.

| Layer | Function |
|---|---|
| Input | Receives the input data |
| Hidden | Transforms data and learns useful representations |
| Output | Produces the prediction |

~~~mermaid
flowchart LR
    subgraph Input
        X1((x1))
        X2((x2))
        X3((x3))
    end
    subgraph Hidden
        H1((h1))
        H2((h2))
        H3((h3))
        H4((h4))
    end
    subgraph Output
        Y1((y1))
        Y2((y2))
    end
    X1 & X2 & X3 --> H1 & H2 & H3 & H4
    H1 & H2 & H3 & H4 --> Y1 & Y2
~~~

### 1.4. Counting Learnable Parameters (slides 5–7)

For a fully connected layer with $n_{in}$ inputs and $n_{out}$ neurons:

$$
\text{Weights}=n_{in}n_{out},\quad
\text{Biases}=n_{out}
$$

$$
\text{Parameters}=(n_{in}+1)n_{out}
$$

**Lecture example:** Network with 3 inputs, 4 hidden neurons and 2 outputs.

| Quantity | Calculation | Result |
|---|---|---:|
| All nodes including input nodes | 3 + 4 + 2 | 9 |
| Computational neurons (excluding input nodes) | 4 + 2 | 6 |
| Weights | 3 × 4 + 4 × 2 | 20 |
| Biases (one per computational neuron) | 4 + 2 | 6 |
| Total learnable parameters | 20 + 6 | 26 |

Input nodes receive values; they do not normally have their own learnable weights or biases.

---

## 2. Learning a Perceptron, Loss Functions and Gradient Descent

### 2.1. Learning a Perceptron

Given labeled training samples:

$$
\{(x_1,y_1),(x_2,y_2),\ldots,(x_N,y_N)\}
$$

A model predicts $\hat y=f_{PER}(x;w)$. Training estimates the parameter $w$ so that predictions are close to the true labels $y$.

The lecture's **world's smallest perceptron** has one input, one weight, no bias and a linear output:

$$\hat y=wx$$

It represents a straight line through the origin (linear regression without an intercept).

**Training data from slide 11:**

| x | y |
|---:|---:|
| 10 | 10.1 |
| 2 | 1.9 |
| 3.5 | 3.4 |
| 1 | 1.1 |

A reasonable estimate is $w\approx1$, since the output is approximately equal to the input.

### 2.2. Loss Function

A **loss function** measures how far the prediction $\hat y$ is from the true value $y$. Training aims to minimize loss. Choose a loss suitable for the task.

| Loss | Formula | Main Idea |
|---|---|---|
| L1 (Absolute Error) | $\ell=|\hat y-y|$ | Absolute difference |
| L2 (Squared Error) | $\ell=(\hat y-y)^2$ | Penalizes larger errors more strongly |
| Zero-One Loss | $\ell=\mathbf{1}[\hat y\ne y]$ | 0 for correct classification; 1 for incorrect |
| Hinge Loss | $\ell=\max(0,1-y\hat y)$ | Penalizes incorrect predictions or small margins; typical labels -1 and +1 |

**Example:** If $y=3$ and $\hat y=5$, L1 loss = 2 and L2 loss = 4.

**Important source note:** Slide 17 prints the equality indicator for zero-one loss; the usual loss to minimize is the inequality indicator above. Equality gives a correctness indicator instead. The lecture's hinge formula is retained.

Squared loss is popular because it is smooth and easy to differentiate. Later slides use the half-squared error to simplify its derivative:

$$
L=\frac12(y-\hat y)^2
$$

### 2.3. Gradient Descent

**Gradient descent** is an optimization method that updates parameters in the direction opposite to the gradient of the loss function.

$$
w_{new}=w_{old}-\eta\frac{dL}{dw}
$$

For several parameters:

$$
\theta_{new}=\theta_{old}-\eta\nabla_\theta L
$$

| Symbol | Meaning |
|---|---|
| $L$ | Loss |
| $\theta$ | Vector of learnable parameters |
| $\nabla_\theta L$ | Vector of partial derivatives of the loss |
| $\eta$ | Learning rate (adjustable step size) |

A positive derivative decreases the parameter; a negative derivative increases it. A zero gradient gives no update. Slides 20–21 illustrate movement downhill on a loss surface. Slide 21 omits the learning rate, equivalent to a unit step.

---

## 3. Backpropagation and Multi-layer Perceptron

### 3.1. Training Cycle

**Forward pass:** Calculate the prediction from the input using the current parameters.

**Loss computation:** Compare the prediction with the true label.

**Backpropagation:** Compute the gradient of loss with respect to the parameters, working backwards through the network.

**Gradient update:** Adjust the parameters using gradient descent.

~~~mermaid
flowchart LR
    X["Training sample"] --> F["Forward pass"]
    F --> L["Compute loss"]
    L --> B["Backpropagation"]
    B --> U["Update weights and biases"]
    U -. Repeat .-> F
~~~

### 3.2. One-Parameter Perceptron (slides 23–27)

Model and loss:

$$
\hat y=wx,\qquad L=\frac12(y-\hat y)^2
$$

The derivative describes the rate of change of loss per unit change in the weight.

$$
\frac{dL}{dw}=-(y-\hat y)x=(\hat y-y)x
$$

**Update rule:**

$$
w\leftarrow w+\eta(y-\hat y)x
$$

**Example:** $x=2,\ y=4,\ w=1,\ \eta=0.1$.

- Prediction: $\hat y=2$.
- Loss: $L=2$.
- Gradient: $(2-4)2=-4$.
- New weight: $w=1-0.1(-4)=1.4$.

### 3.3. Two-Parameter Perceptron (slides 28–30)

The second smallest perceptron has two inputs and two weights:

$$
\hat y=w_1x_1+w_2x_2
$$

Using half-squared error:

$$
\frac{\partial L}{\partial w_1}=(\hat y-y)x_1,\qquad
\frac{\partial L}{\partial w_2}=(\hat y-y)x_2
$$

$$
w_1\leftarrow w_1+\eta(y-\hat y)x_1
$$

$$
w_2\leftarrow w_2+\eta(y-\hat y)x_2
$$

Compute both gradients using the same current parameters before updating them.

### 3.4. Forward Pass Through an MLP (slides 32–38)

The lecture shows a network with **four layers** (input, two hidden and output) and **four scalar learnable parameters**: $w_1,w_2,w_3,b_1$. Bias appears only in the first computational layer in this example.

~~~text
                 b1
                  |
Input x --w1--> (a1,f1) --w2--> (a2,f2) --w3--> (a3,f3) --> prediction
                Hidden 1        Hidden 2        Output
~~~

The entire network can be written as a composition of functions:

$$
a_1=w_1x+b_1,\qquad h_1=f_1(a_1)
$$

$$
a_2=w_2h_1,\qquad h_2=f_2(a_2)
$$

$$
a_3=w_3h_2,\qquad\hat y=f_3(a_3)
$$

$$
\hat y=f_3(w_3f_2(w_2f_1(w_1x+b_1)))
$$

Known: training inputs and labels, chosen network structure and activation functions. Unknown: the learnable weights and bias. Slide 38 uses the notation $\theta=\{f,w,b\}$ to describe the model; standard activation functions are normally chosen rather than trained.

### 3.5. Chain Rule and Backpropagation (slides 39–43)

**Chain rule:** The derivative of a composition is the product of the derivatives along its path.

For $y=f(g(x))$:

$$
\frac{dy}{dx}=f'(g(x))g'(x)
$$

Backpropagation applies the chain rule through network layers. The partial derivative $\partial L/\partial w_1$ measures how changing the first weight affects the final loss.

For the four-parameter MLP above, let $g=\partial L/\partial\hat y$. With half-squared error, $g=\hat y-y$.

$$
\delta_3=g f_3'(a_3)
$$

$$
\delta_2=\delta_3w_3 f_2'(a_2)
$$

$$
\delta_1=\delta_2w_2 f_1'(a_1)
$$

The four gradients are:

| Parameter | Partial derivative |
|---|---|
| $w_3$ | $\partial L/\partial w_3=\delta_3h_2$ |
| $w_2$ | $\partial L/\partial w_2=\delta_2h_1$ |
| $w_1$ | $\partial L/\partial w_1=\delta_1x$ |
| $b_1$ | $\partial L/\partial b_1=\delta_1$ |

For example, the full chain for the first weight is:

$$
\frac{\partial L}{\partial w_1}
=g f_3'(a_3)w_3 f_2'(a_2)w_2 f_1'(a_1)x
$$

Update each parameter with $\theta_j\leftarrow\theta_j-\eta\,\partial L/\partial\theta_j$.

**Important source note:** Slide 43 prints a plus sign before the loss gradient. For minimizing loss, use the minus sign in slides 39 and 42 and the negative-gradient rule in slides 20–21. A plus sign is valid only when the quantity being added is already the negative gradient.

**Remember:** Backpropagation computes gradients; gradient descent uses them to update parameters. Computing the numerical loss is also useful for monitoring training.

---

## 4. Convolutional Neural Networks (CNNs)

### 4.1. Before and After Deep Learning (slides 47–48)

| Traditional Image Classification | Deep Learning |
|---|---|
| Input pixels | Input pixels |
| Manually extract features | Network learns features |
| Concatenate features into a vector | Process through multiple neural layers |
| Linear classifier (e.g. SVM) | Usually a final linear classifier |
| Separate stages | Train the whole network end-to-end |

~~~mermaid
flowchart LR
    A["Image pixels"] --> B["Convolution + activation"]
    B --> C["Subsampling / pooling"]
    C --> D["More convolution layers"]
    D --> E["Fully connected classifier"]
    E --> F["Class scores"]
~~~

**Key idea:** Learn a representation in which the classes become linearly separable by the final layer. GoogLeNet is an example of an end-to-end network in the lecture.

### 4.2. 3D Activations

An image naturally has three dimensions: **depth (channels), height and width**. Flattening an image into a 1D vector removes its explicit spatial arrangement.

**CIFAR-10 example:** A color image is $3\times32\times32$ (RGB channels, height, width), containing $3072$ values.

A CNN is a neural network with 3D activations and **weight sharing**. Each convolutional neuron processes a local spatial region across all input channels.

| Term | Meaning |
|---|---|
| Depth / Channels | RGB channels or number of feature maps |
| Height and Width | Spatial dimensions |
| Kernel / Filter | Small array of learnable weights |
| Local Receptive Field | Region of the input used by an output neuron |
| Feature Map / Activation Map | Spatial output produced by one filter |

### 4.3. Convolution

A filter slides over the input. At each location, the neuron multiplies local input values by corresponding weights, adds them across all three axes and adds a bias.

For the input region $x^r$ on slides 54–55:

$$
h^r=\sum_{ijk}x^r_{ijk}W_{ijk}+b
$$

The indices represent channel, row and column.

**Example:** A $3\times32\times32$ input uses a $3\times5\times5$ filter. One filter contains 75 weights and one scalar bias, or 76 parameters.

Simple supplementary numerical example (one input channel):

$$
X=\begin{bmatrix}1&2\\3&4\end{bmatrix},\qquad
W=\begin{bmatrix}1&0\\-1&2\end{bmatrix}
$$

For bias 0, the output at this location is $1(1)+2(0)+3(-1)+4(2)=6$.

### 4.4. Weight Sharing and Output Depth

**Weight sharing:** Reuse the same filter weights and bias at all spatial locations. Different output channels have different filters and biases.

| Layer Type | Connections |
|---|---|
| Fully Connected | Each output connects to every input |
| Locally Connected | Each output uses a local region, but weights are not shared |
| Convolutional | Each output uses a local region and spatial weights are shared |

One filter produces one activation map (one output depth slice). To obtain output depth $D$, use $D$ different filters. Slides 60–62 show practical CNNs using many filters (about 64–1024) and an example with 32 filters of size $3\times5\times5$.

The full filter weight tensor is **4D**:

$$
(C_{out},C_{in},K_h,K_w)
$$

With one bias per filter, the parameter count is:

$$
\text{Parameters}=C_{out}(C_{in}K_hK_w+1)
$$

**Example:** Six $3\times5\times5$ filters have $6(3\cdot5\cdot5+1)=456$ learnable parameters.

### 4.5. ConvNet Structure (slides 63–65)

A **ConvNet** is a sequence of convolutional layers, activation functions (e.g. ReLU), and possibly other types of layers.

The lecture gives the following example (stride 1, no padding):

| Stage | Filters | Output (Depth × Height × Width) |
|---|---|---|
| Input | — | 3 × 32 × 32 |
| CONV + ReLU | 6 filters, 3 × 5 × 5 | 6 × 28 × 28 |
| CONV + ReLU | 10 filters, 6 × 5 × 5 | 10 × 24 × 24 |

Each convolutional filter covers the full input depth. The number of filters determines the output depth.

---

## 5. Stride, Padding, Pooling and AlexNet

### 5.1. Stride

**Stride (s)** is the number of positions a filter moves at each step.

| Stride | Effect |
|---|---|
| 1 | Move one cell each time |
| 2 | Move two cells each time; smaller output |
| Larger stride | Fewer evaluated positions; may leave some input positions uncovered |

Example from slides 68–71: a 3 × 3 filter with stride 2 creates a smaller output than stride 1.

### 5.2. Padding

**Padding (p)** adds extra values (usually zeros) around the input border.

| Padding | Description |
|---|---|
| No / Valid | No border added |
| Same | Choose padding to preserve spatial size when stride is 1 |
| Full | Allow every overlapping filter position; for stride 1, padding = kernel size - 1 on each side |

Padding helps preserve spatial dimensions and allows the filter to process boundary pixels.

### 5.3. Convolution Output Size (slide 76)

For input width $W$, kernel width $K$, padding $P$ on each side and stride $S$:

$$
W_{out}=\left\lfloor\frac{W+2P-K}{S}\right\rfloor+1
$$

Similarly for height:

$$
H_{out}=\left\lfloor\frac{H+2P-K_h}{S}\right\rfloor+1
$$

These formulas assume ordinary convolution with no dilation, symmetric padding and a kernel that fits the padded input. Output depth equals the number of filters.

| Input | Kernel | Padding | Stride | Output spatial size |
|---|---|---:|---:|---|
| 32 × 32 | 5 × 5 | 0 | 1 | 28 × 28 |
| 8 × 8 | 3 × 3 | 0 | 2 | 3 × 3 |
| 8 × 8 | 3 × 3 | 1 | 2 | 4 × 4 |
| 32 × 32 | 3 × 3 | 1 | 1 | 32 × 32 |

For odd kernel size and stride 1, same padding is $P=(K-1)/2$.

### 5.4. Other Convolution Variations (slide 77)

| Type | Purpose |
|---|---|
| Transposed Convolution | Learnable operation often used to increase spatial resolution |
| Dilated Convolution | Introduces gaps between filter elements to increase receptive field without adding kernel weights |

Further reading provided in the lecture: [A guide to convolution arithmetic for deep learning](https://arxiv.org/abs/1603.07285) and [convolution arithmetic animations](https://github.com/vdumoulin/conv_arithmetic).

### 5.5. Pooling

**Pooling** (subsampling / downsampling) creates a smaller feature representation while keeping important information.

| Type | Operation |
|---|---|
| Max Pooling | Select the maximum value in each region |
| Average Pooling | Calculate the average of each region |

Max pooling is common in the lecture: a strong feature response is preserved, while averaging can weaken a strong localized response. Pooling reduces spatial dimensions, not the number of channels, and standard pooling has no learnable parameters.

**Lecture example (slide 81):** Max pooling with 2 × 2 windows and stride 2.

$$
\begin{bmatrix}
1&1&2&4\\
5&6&7&8\\
3&2&1&0\\
1&2&3&4
\end{bmatrix}
\quad\longrightarrow\quad
\begin{bmatrix}
6&8\\
3&4
\end{bmatrix}
$$

A 32 × 32 feature map becomes 16 × 16 using a 2 × 2 window and stride 2.

**Backpropagation through Max Pooling:** During the forward pass, save the index of the maximum value (argmax). During the backward pass, send the upstream gradient to that selected input index; other inputs in the region receive zero from that output.

### 5.6. AlexNet (Krizhevsky et al., 2012)

**AlexNet** is a CNN for image classification. Its convolutional layers extract high-level features and its fully connected layers classify the sample.

Architecture as illustrated in slide 82:

| Layer | Output |
|---|---|
| Input | 3 × 227 × 227 |
| Conv1 | 96 × 55 × 55 |
| Conv2 | 256 × 27 × 27 |
| Conv3 | 384 × 13 × 13 |
| Conv4 | 384 × 13 × 13 |
| Conv5 | 256 × 13 × 13 |
| FC6 | 4096 |
| FC7 | 4096 |
| Final classifier | 1000 class scores |

~~~text
Input → Conv1 → Max Pool / Norm → Conv2 → Max Pool / Norm
      → Conv3 → Conv4 → Conv5 → Max Pool → FC6 → FC7 → Class Scores
~~~

- **max:** Max pooling.
- **norm:** Local response normalization.
- **full / FC:** Fully connected layer.

---

## 6. Training CNNs

### 6.1. Training Workflow (slides 83–85)

The goal is to gather labeled data, choose a ConvNet architecture and minimize the loss.

1. Split and preprocess the data.
2. Choose the network architecture.
3. Initialize the weights.
4. Find a suitable learning rate and regularization strength.
5. Minimize loss and monitor progress.
6. Adjust hyperparameters.

### 6.2. Mini-batch Gradient Descent (slide 86)

A **mini-batch** is a small subset of the training data (about 100 images in the lecture example).

For a batch of size $B$, the average loss and update are:

$$
L_{batch}=\frac{1}{B}\sum_{i=1}^{B}L_i
$$

$$
\theta\leftarrow\theta-\eta\frac{1}{B}\sum_{i=1}^{B}\nabla_\theta L_i
$$

Training loop: sample a batch → forward pass and average loss → backward pass to compute gradients → update all parameters → repeat.

| Method | Number of Samples per Update |
|---|---|
| Batch Gradient Descent | Entire training set |
| Stochastic Gradient Descent (SGD, strict definition) | 1 |
| Mini-batch Gradient Descent | A small batch |

Mini-batch gradient descent is often called SGD in practice, although strict SGD uses a batch size of 1.

**Epoch:** One pass through the training dataset. **Iteration:** One parameter update. These definitions are supplementary study aids.

---

## 7. Data Preprocessing, Architecture and Hyperparameters

### 7.1. Data Preprocessing (slides 87–90)

Preprocessing makes learning better conditioned.

| Method | Formula / Meaning |
|---|---|
| Zero-centering | $x'=x-\mu$ |
| Normalization (standardization in slide 87) | $x'=(x-\mu)/\sigma$ |
| Mean image subtraction | Subtract the average image |
| Per-channel mean subtraction | Subtract one average value for each R, G, B channel |

Slide 87 NumPy example:

~~~python
X -= np.mean(X, axis=0)
X /= np.std(X, axis=0)
~~~

The lecture notes that ConvNets often subtract only the mean. In practice, use training-set statistics on other splits and avoid division by zero for constant features.

**Data augmentation:** Create varied training examples from existing images to reduce overfitting.

Lecture examples:
- Random crops with slightly different offsets, e.g. 224 × 224 patches from 256 × 256 images.
- Random horizontal reflections (mirror images).
- Perform augmentation live during training.
- Slide 90 illustrates 227 × 227 random crops in the AlexNet example.

Without augmentation, large networks such as AlexNet can suffer from substantial overfitting.

### 7.2. Choose the Network Architecture (slide 91)

The architecture defines the number of layers, neurons and connections.

**Toy CIFAR-10 example:** 3072 input values (32 × 32 × 3), one hidden layer with 50 neurons, and 10 output neurons (one per class).

~~~text
3072 inputs → 50 hidden neurons → 10 output neurons
~~~

Supplementary parameter-count example:

$$
(3072+1)50+(50+1)10=154160
$$

### 7.3. Weight Initialization (slide 92)

Initialize weights to small random numbers and biases to zero (or small nonzero values).

~~~python
W = np.random.randn(D, H) * 0.001
b = np.zeros(H)
~~~

D = input dimension; H = number of hidden neurons. The weights are sampled from a Gaussian distribution and scaled down. The magnitude of initialization matters; the lecture notes that this simple method is not always optimal.

### 7.4. Learning Rate (slides 93–94)

The **learning rate** controls the size of each gradient update.

$$
w_{new}=w_{old}-\eta\nabla_w L
$$

Start with small regularization and find a learning rate that makes loss decrease. Slide 93 shows an example starting with a learning rate of $10^{-6}$ and regularization of $10^{-6}$, not a universal recommended value.

| Learning Rate | Typical Loss Behavior |
|---|---|
| Very Low | Loss decreases slowly, almost linearly |
| Good | Loss falls quickly and continues improving |
| High | Loss may decrease rapidly then stop improving |
| Very High | Loss increases or diverges |

When extensive cross-validation is too expensive, visualize the loss as training proceeds. Slide 94 contrasts these four training curves.

### 7.5. Training vs. Validation Accuracy (slide 95)

| Concept | Meaning | Typical Signs |
|---|---|---|
| Overfitting | Learns training data too specifically; weak generalization | High training accuracy, much lower validation accuracy |
| Underfitting | Model fails to learn enough | Both training and validation accuracy are low |
| Good fit | Learns useful patterns that generalize | Both accuracies are high and reasonably close |

**Overfitting:** Increase regularization, augment data, or use dropout.

**Underfitting:** Increase model capacity (larger layers) or decrease excessive regularization.

Slide 95 labels a big gap as overfitting and no gap as underfitting. Clarification: a small gap alone does not prove underfitting; both accuracy levels also matter.

### 7.6. Visualize the Weights (slide 96)

Visualizing learned convolution filters can help monitor training. The lecture contrasts clean, structured filters with noisy-looking filters. Clean filters may indicate good training, but visualization alone is not a guarantee.

### 7.7. Hyperparameters and Regularization (slide 97)

**Parameters:** Values learned during training, such as weights and biases.

**Hyperparameters:** Settings chosen to control the architecture or training.

| Setting | Meaning |
|---|---|
| Network architecture | Number and size of layers |
| Learning rate | Size of parameter updates |
| Decay schedule | How learning rate changes during training |
| Update type | Optimization/update method |
| Regularization | L2, L1, maxnorm, dropout, etc. |
| Loss function | Softmax-based classification loss, SVM/hinge loss, etc. |
| Weight initialization | Initial distribution and scale of weights |

**Regularization** reduces overfitting by limiting excessive model complexity or dependence on specific parameters.

Brief supplementary meanings of the techniques named in the lecture:

| Technique | Idea |
|---|---|
| L1 | Penalize absolute weight magnitudes; can encourage sparsity |
| L2 | Penalize squared weight magnitudes |
| Maxnorm | Limit the norm of a weight vector |
| Dropout | Randomly disable neurons during training |

---

## 8. Dropout (slides 98–99)

**Dropout** is a simple regularization technique that randomly drops selected neurons during training to reduce overfitting.

- Dropped neurons do not contribute to forward or backward propagation for that training pass.
- Different random subsets create different effective network architectures.
- Learned weights become more robust and less dependent on specific neurons.

~~~text
Normal network:    o   o   o   o
After dropout:     o   x   o   x
                   o = active, x = dropped
~~~

**Example:** With dropout probability 0.5, each eligible neuron has a 50% chance of being dropped during a training pass. This probability is an illustrative example, not a required value.

Dropout is interpreted in slide 99 as approximating the geometric mean of an ensemble of exponentially many models. In standard usage, dropout is applied during training and disabled at inference, with suitable scaling.

Reference in slide 99: Srivastava et al., *Dropout: A Simple Way to Prevent Neural Networks from Overfitting*, JMLR 2014.

---

## Final Review

### MLP vs. CNN

| Feature | MLP | CNN |
|---|---|---|
| Typical activation shape | 1D vectors | 3D feature maps |
| Connections | Fully connected layers | Local connections |
| Weight sharing | Not typical | Shared across spatial locations |
| Image spatial structure | Not explicit after flattening | Preserved in feature maps |
| Feature extraction | Dense transformations | Learned convolution filters |
| Final classification | Output layer | Often linear classifier after feature extraction |

### Essential Formulas

| Concept | Formula |
|---|---|
| Perceptron | $\hat y=f(\sum_iw_ix_i+b)$ |
| Dense layer parameters | $(n_{in}+1)n_{out}$ |
| L1 loss | $|\hat y-y|$ |
| L2 loss | $(\hat y-y)^2$ |
| Half-squared error | $\frac12(y-\hat y)^2$ |
| Zero-one loss | $\mathbf{1}[\hat y\ne y]$ |
| Hinge loss | $\max(0,1-y\hat y)$ |
| Gradient descent | $\theta\leftarrow\theta-\eta\nabla_\theta L$ |
| Linear perceptron gradient | $(\hat y-y)x$ |
| Linear perceptron update | $w\leftarrow w+\eta(y-\hat y)x$ |
| Chain rule | $(f\circ g)'=f'(g(x))g'(x)$ |
| Convolution | $h^r=\sum_{ijk}x^r_{ijk}W_{ijk}+b$ |
| Convolution output size | $\lfloor(W+2P-K)/S\rfloor+1$ |
| Convolution parameters | $C_{out}(C_{in}K_hK_w+1)$ |
| Max pooling | $\max(x_{ij})$ over a local region |
| Mini-batch loss | $\frac1B\sum_iL_i$ |
| Standardization | $(x-\mu)/\sigma$ |

### Key facts to remember

| Question | Answer |
|---|---|
| What does training learn? | Weights and biases |
| What does the loss measure? | Prediction error |
| What direction does gradient descent move? | Opposite to the loss gradient |
| What does backpropagation compute? | Gradients using the chain rule |
| What determines CNN output depth? | Number of filters |
| What does stride control? | Filter movement |
| What does padding control? | Border extension and output size |
| What does pooling do? | Reduces spatial dimensions |
| What does max pooling save for backpropagation? | Index of the maximum |
| What helps reduce overfitting? | Augmentation, regularization, dropout |
| What is an example of a CNN? | AlexNet |

---

**Source and scope:** These notes summarize the 99-slide VGU lecture in its original topic order. Repeated transition slides and decorative illustrations are condensed. Standard activation formulas, parameter-count formulas, numerical examples and short explanatory notes are supplementary study aids. Two inconsistent formulas in the source (slides 17 and 43) and the accuracy-gap heuristic (slide 95) are explicitly flagged rather than silently corrected.
