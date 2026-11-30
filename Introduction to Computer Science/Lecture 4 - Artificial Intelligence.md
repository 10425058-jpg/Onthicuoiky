# Lecture 4: Artificial Intelligence

> Introduction to Computer Science · VGU · Final Exam Study Notes  
> Source: **Week05.pdf — Artificial Intelligence: Realization and Examples**, Dr. Pham Trung Kien, October 2024 (71 PDF pages).  
> Basic English · Concise definitions · Comparisons · Diagrams · Practical examples.

## Contents

| Section | Topic | PDF Pages |
|---|---|---:|
| 1 | AI: Why Now? | 3–26 |
| 2 | Understanding AI | 27–40 |
| 3 | Introduction to Machine Learning | 41–47 |
| 4 | Types of Machine Learning | 48–59 |
| 5 | Google Teachable Machine and Python Inference | 60–71 |

**Scope note:** The agenda on page 2 also lists introductions to Deep Learning, Transfer Learning, GAN and Data Science. Deep Learning is briefly illustrated on pages 18–19, but the uploaded PDF does not contain separate lessons on Transfer Learning, GAN or Data Science. These notes do not invent missing lessons. Page references use the PDF page number, which differs from the printed slide number near the end.

---

## 1. AI: Why Now?

### 1.1. Definition and History

**Artificial Intelligence (AI)** is the science and engineering of creating intelligent machines. It simulates human intelligence processes using machines, especially computer systems.

John McCarthy, one of the founders of AI, coined the term **Artificial Intelligence** in 1955.

| Event | Significance |
|---|---|
| 1955 — John McCarthy | Introduced the term Artificial Intelligence |
| 1996 — "Can Machines Think?" | Public discussion of machine intelligence, illustrated by the magazine cover on page 5 |
| 1997 — Deep Blue vs. Garry Kasparov | A major achievement in computer chess |
| AlphaGo vs. Lee Sedol | AlphaGo won 4–1 in Go |
| AlphaGo Zero | Learned by self-play rather than historical human games; the lecture shows a 100–0 result against AlphaGo Lee |

The graph on page 10 shows AlphaGo Zero surpassing other AlphaGo versions after 40 days of self-play, without historical game data or human intervention in its play.

The historical chart on page 7 shows growing business interest in AI, particularly around 2014–2016.

### 1.2. AI, Machine Learning and Deep Learning

The lecture presents AI as the broad field, Machine Learning as part of AI, and Deep Learning as part of Machine Learning.

~~~mermaid
flowchart TD
    AI["Artificial Intelligence (AI)"] --> ML["Machine Learning (ML)"]
    ML --> DL["Deep Learning (DL)"]
~~~

| Concept | Meaning |
|---|---|
| AI | Creating machines that perform intelligent tasks |
| ML | Learning models from data and experience |
| DL | Learning through neural networks with multiple layers |

### 1.3. Why Has AI Developed So Quickly?

| Factor | Role |
|---|---|
| Data | More examples for learning |
| Hardware | More computing power to train and run models |
| Algorithms | Better methods for learning from data |
| Community | Researchers and developers share knowledge and software |
| Tools | Frameworks such as TensorFlow simplify AI development |
| Investment | Funds support AI research, infrastructure and products |

The three core technical factors shown on page 14 are **ML algorithms, computing power and data**.

~~~mermaid
flowchart LR
    D[Data] --> A[ML Algorithm]
    C[Computing Power] --> A
    A --> M[Trained Model]
~~~

### 1.4. Traditional Programming vs. Machine Learning

| Traditional Programming | Machine Learning (supervised training) |
|---|---|
| Input: data + program | Input: data + desired output |
| Machine follows programmed rules | Machine learns a model from examples |
| Output: result | Output: learned model or program |

~~~text
Traditional programming: Data + Program → Machine → Output
Supervised ML training:  Data + Output  → Machine → Model
ML prediction:           New Data + Model → Predicted Output
~~~

In machine learning, developers still write software and choose a training algorithm, but they do not need to manually specify every prediction rule.

### 1.5. Neural Networks and Deep Learning

A **neural network** is a collection of connected computational units organized into layers.

| Layer | Purpose |
|---|---|
| Input layer | Receives input features |
| Hidden layer | Processes and learns representations of the input |
| Output layer | Produces the prediction |

The example on page 17 contains 2 input nodes, 5 hidden neurons and 2 output nodes.

**Deep Learning** uses multiple hidden layers to learn more complex representations.

~~~mermaid
flowchart LR
    I["Input images"] --> H1["Hidden layer 1"]
    H1 --> H2["Hidden layer 2"]
    H2 --> H3["Hidden layer 3"]
    H3 --> O["Output: Lion or Elephant"]
~~~

The example on page 18 shows a deep neural network classifying images as lions or elephants.

The graph on page 19 illustrates how performance may increase with the amount of data. Traditional learning algorithms may reach a performance plateau, while larger neural networks may continue to improve with enough data. This is an illustrative trend, not a guarantee that larger networks always perform better.

### 1.6. Big Data, Computing Power and Cloud Storage

**Big Data** refers here to very large collections of data used to train models.

| Lecture Example | Main Idea |
|---|---|
| Facial recognition | Large face-image collections can support recognition models |
| Microsoft Celeb (MS-Celeb-1M) | Historical dataset described as about 10 million face images of nearly 100,000 individuals |
| Global datasphere | The lecture presents a 2018 forecast of 175 zettabytes by 2025 |
| Data by region | Historical forecast shows rapid data growth in China and other regions |
| GPU performance | The graph on page 25 shows a major rise in GPU computing performance between 2008 and 2017 |
| Data storage | Page 26 projects increasing public-cloud storage share and decreasing consumer storage share |

A **GPU (Graphics Processing Unit)** provides computing power useful for processing large datasets and training neural networks.

The data-storage chart divides storage among consumer, enterprise and public cloud environments.

The facial recognition example on page 24 illustrates applications in marketing, surveillance and social control.

**Historical economic forecast (page 13):** The slide compares worldwide GDP of $80 trillion in 2018 with a projected $112 trillion in 2030 and shows an estimated AI contribution of $15.7 trillion (approximately 14%). These are figures presented by the lecture, not verified current statistics.

---

## 2. Understanding AI

### 2.1. What Is Modern AI?

The lecture describes the shift from a mobile-first world to an AI-first world. AI does not need to take the form of a human-like robot.

| Application | Example |
|---|---|
| Voice recognition | Recognize spoken commands |
| Recommendation | Amazon product and Netflix movie recommendations |
| Self-driving cars | Automated driving decisions |
| Machine translation | Google Translate |
| Chatbots | Automatic conversations and responses |
| Facial recognition | Recognize faces in images |

### 2.2. Three Types of Artificial Intelligence

| Type | Full Name | Meaning | Lecture Examples |
|---|---|---|---|
| ANI | Artificial Narrow Intelligence | Intelligence for a specific task or limited domain; weak AI | Smart speakers, translators, self-driving cars |
| AGI | Artificial General Intelligence | General intelligence able to perform intellectual tasks across human-like domains | Concept of human-level general intelligence |
| ASI | Artificial Superhuman Intelligence | Intelligence far beyond even the most capable human minds | Concept of superhuman intelligence |

The lecture uses the term **Artificial Superhuman Intelligence** for ASI. It describes AGI and ASI as capability concepts, rather than presenting actual implemented examples.

### 2.3. Three Main Capabilities of Narrow AI

| Capability | Definition |
|---|---|
| Learning | Improve through experience without manually programming every rule |
| Perception | Understand information from images, audio, speech and text |
| Cognition | Acquire, process and use knowledge obtained from data |

### 2.4. Main Branches of AI (page 35)

| Branch | Main Tasks |
|---|---|
| Machine Learning (ML) | Supervised learning, unsupervised learning, deep learning |
| Natural Language Processing (NLP) | Content extraction, text classification, machine translation, question answering, text generation |
| Expert Systems | Use specialized knowledge for decisions |
| Vision | Image recognition and machine vision |
| Speech | Speech-to-text and text-to-speech |
| Planning | Find actions or steps to reach a goal |
| Robotics | Apply intelligent behavior to physical machines |

These areas may overlap.

### 2.5. Learning (pages 36–37)

| Learning Type | Description | Example |
|---|---|---|
| Supervised | Learn from labeled input-output pairs | Predict customer churn from previous interactions |
| Unsupervised | Find hidden structures, relationships or categories in unlabeled data | Identify website usage patterns and user segments |
| Reinforcement | Learn by interacting with an environment to maximize rewards | Autonomous vehicles and optimizing data-center energy use |

**Customer churn:** Customers stop using a service.

### 2.6. Perception (page 38)

| Capability | Description | Examples |
|---|---|---|
| Vision | Understand images and videos | Image classification, scene identification, face recognition |
| Audio | Recognize sounds and audio patterns | Detect machinery failures from sound |
| Speech | Interact with humans using spoken language | Speech-to-text, text-to-speech |
| Natural Language | Understand and generate text | Intent identification, concept extraction, sentiment analysis, question answering |

### 2.7. Cognition (pages 39–40)

| Capability | Description | Example |
|---|---|---|
| Regression | Estimate a numerical value based on variables or past values | Predict house prices or future sales |
| Classification | Identify the category of an item | Fraud detection, medical diagnosis |
| Recommendation | Predict user preferences using similarities and past preferences | Movie recommendations and personalization |
| Planning | Find a sequence of actions to reach a goal | Route planning for an autonomous vehicle |
| Optimization | Find parameters that improve a desired outcome | Resource allocation, dynamic pricing |
| Pattern Recognition | Discover useful patterns and insights for decisions | Clustering, identifying important factors |

---

## 3. Introduction to Machine Learning

### 3.1. What Is Machine Learning?

**Machine Learning (ML)** studies algorithms that improve through experience. An ML algorithm learns a model from sample data, called **training data**, to make predictions or decisions without explicitly programming every decision rule.

### 3.2. Machine Learning Components

~~~mermaid
flowchart LR
    D["Training Data"] --> A["Training Algorithm"]
    A --> M["Model"]
    N["New Data"] --> M
    M --> P["Prediction"]
~~~

| Component | Function |
|---|---|
| Data | Examples used for training |
| Training algorithm | Method used to learn from data |
| Model | Learned representation used for predictions |

### 3.3. Seven Steps of Machine Learning (page 44)

| Step | Function |
|---:|---|
| 1. Gathering Data | Collect relevant examples |
| 2. Preparing the Data | Clean and organize the data |
| 3. Choosing a Model | Select an appropriate model |
| 4. Training | Learn model parameters from the data |
| 5. Evaluation | Check the quality of predictions |
| 6. Hyperparameter Tuning | Adjust settings that control training or the model |
| 7. Prediction | Use the trained model on new data |

Page 45 illustrates the iterative development process: select raw data, preprocess it into structured data, train and improve candidate models, choose the best model, deploy it and use it in applications.

~~~mermaid
flowchart LR
    R[Raw Data] --> P[Preprocessing]
    P --> S[Structured Data]
    S --> L[Learning Algorithm]
    L --> C[Candidate Model]
    C -. Improve .-> L
    C --> B[Selected Model]
    B --> D[Deployment]
    D --> A[Applications]
~~~

### 3.4. Training, Validation and Prediction (page 46)

The lecture illustrates randomly splitting historical data into **70% training data and 30% test data**.

| Dataset / Stage | Purpose |
|---|---|
| Training dataset | Learn the statistical model |
| Test dataset | Measure model prediction performance in the illustrated process |
| Model validation outcome | Report an evaluation result, e.g. accuracy |
| Prediction | Apply the trained model to new data |

~~~mermaid
flowchart TD
    D["Historical Data"] --> S["Random Sampling"]
    S --> T["Training Data (70%)"]
    S --> E["Test Data (30%)"]
    T --> M["Train Statistical Model"]
    M --> V["Prediction and Evaluation"]
    E --> V
    V --> A["Accuracy"]
    N["New Data"] --> P["Prediction using trained model"]
    M --> P
    P --> O["Predicted Outcome"]
~~~

**Important:** The 70/30 split is an example from the slides, not a fixed rule. The diagram calls its evaluation stage validation and labels the held-out data as a test dataset. In stricter ML terminology, validation data is used for tuning and a separate test set is reserved for final evaluation.

### 3.5. Big Data for Training Models (page 47)

Training large models requires both **storage** and **computing power**.

The lecture recommends using cloud services for large-scale data:

- Separate computing resources from storage resources.
- Load large datasets into cloud storage.
- Use a distributed computing engine for training.

**Distributed computing:** Multiple computing resources work together on a large task.

---

## 4. Types of Machine Learning

### 4.1. Overview

| Type | Training Information | Goal | Typical Tasks |
|---|---|---|---|
| Supervised Learning | Labeled data and desired outputs | Predict the correct output | Classification, regression, estimation |
| Unsupervised Learning | Unlabeled data | Find hidden patterns and relationships | Clustering, association, dimensionality reduction |
| Reinforcement Learning | Rewards and penalties from an environment | Learn better actions | Decision-making, game AI, control |

### 4.2. Supervised Learning (pages 48–52)

**Supervised learning** learns from data with known correct outputs.

A **feature** is an input variable used for learning. A **label** is the known target output.

The lecture shows a model learning a relationship between features $X_1,X_2$ and a label $Y$:

$$
f(X_1,X_2)=Y
$$

For new data, the model predicts an unknown label.

~~~mermaid
flowchart LR
    A["Training features and labels"] --> B["Train model"]
    B --> C["Learned model"]
    D["New features"] --> C
    C --> E["Predicted label"]
~~~

#### Classification vs. Regression

| Feature | Classification | Regression |
|---|---|---|
| Goal | Predict a category | Predict a continuous numerical value |
| Output | Class label or class score | Numerical target |
| Example | Spam or not spam; image category | House price; sales forecast |

**Classification:** Predict which category a new item belongs to using labeled examples. The plot on page 52 shows two classes separated by a decision boundary.

**Regression:** Predict a continuous target based on input features. The regression plot on page 52 shows a fitted line through numerical samples.

**Linear Regression:** Predicts a numerical value.

**Logistic Regression:** Predicts a probability. Although the slide groups it under regression, it is commonly used for classification by converting the probability into a class decision.

| Classification Applications (page 49) | Regression Applications (page 49) |
|---|---|
| Image classification | Advertising popularity prediction |
| Fraud detection | Weather forecasting |
| Customer retention | Market forecasting |
| Diagnostics | Population growth prediction |
| — | Estimating life expectancy |

The comparison diagram on page 59 lists **neural networks**, **support vector machines (SVMs)** and **Bayesian networks** as examples associated with supervised learning.

### 4.3. Unsupervised Learning (pages 48–49, 53–54)

**Unsupervised learning** finds patterns or hidden structures in data without known labels.

Example from page 53: A model finds groups in customer purchase data and assigns new customers to similar groups.

~~~mermaid
flowchart LR
    D["Unlabeled purchase data"] --> A["Find patterns"]
    A --> M["Learned model"]
    M --> G["Customer groups"]
    N["New customer data"] --> M
~~~

#### Clustering vs. Association

| Concept | Definition | Example |
|---|---|---|
| Clustering | Group similar data into clusters | Customer segmentation |
| Association | Discover relationships between different entities | Find products commonly purchased together |

Two clustering types mentioned in the lecture:

- **Partitional clustering:** Divide data into separate groups.
- **Hierarchical clustering:** Organize clusters in a hierarchy.

**Dimensionality Reduction:** Reduce the number of features while retaining useful information.

| Task | Applications from page 49 |
|---|---|
| Clustering | Recommender systems, targeted marketing, customer segmentation |
| Dimensionality reduction | Meaningful compression, big data visualization, structure discovery, feature extraction |

Algorithms listed in the comparison diagram on page 59: **K-means**, **Gaussian mixture model** and **Dirichlet process mixture model**.

### 4.4. Reinforcement Learning (pages 48–49, 55–58)

**Reinforcement Learning (RL)** learns through interaction with a dynamic environment. The environment provides feedback as rewards or penalties, and the agent learns to improve its decisions.

| Term | Meaning |
|---|---|
| Agent | Learner or decision-maker |
| Environment | World in which the agent acts |
| State | Current situation of the agent |
| Action | Decision or behavior performed by the agent |
| Reward | Feedback after an action |
| Penalty | Negative feedback |
| Policy | Method for choosing an action given a state |

~~~mermaid
flowchart LR
    A["Agent"] -->|"Action A_t"| E["Environment"]
    E -->|"New state and reward"| A
~~~

**Learning cycle:** Observe a state → select an action using a policy → interact with the environment → receive the next state and reward → improve decisions.

The chess example on page 58 shows a state $S_t$, an action $A_t$, a next state $S_{t+1}$ and reward $R_{t+1}$.

**Lecture example — Cat:**

| RL Element | Cat Example |
|---|---|
| Agent | Cat |
| Environment | House |
| Initial state | Sitting |
| Action | Walk |
| Next state | Walking |
| Reward | Fish |
| Policy | Choose actions that lead to better outcomes |

Applications shown in the lecture: game bots, real-time decisions, robot navigation, skill acquisition, learning tasks and optimizing household energy use.

Algorithms listed on page 59: **Q-learning**, **R-learning** and **TD (Temporal Difference) learning**.

### 4.5. Final Comparison

| Question | Supervised | Unsupervised | Reinforcement |
|---|---|---|---|
| Are desired labels provided? | Yes | No | No direct labels; reward feedback |
| What is learned? | Input-output relationship | Hidden structure | Policy or decision behavior |
| Main feedback | Known target | Patterns in data | Reward or penalty |
| Example | Predict house prices | Group customers | Learn to play chess |

---

## 5. Practical Application: Google Teachable Machine

### 5.1. What Is Teachable Machine? (pages 60–61)

**Google Teachable Machine** is the web-based tool used in the lecture to build and train simple AI models.

Website: [Teachable Machine](https://teachablemachine.withgoogle.com/)

The lecture recommends Google Chrome and shows three project types:

| Project | Input |
|---|---|
| Image Project | Images from files or webcam |
| Audio Project | Sound from files or microphone |
| Pose Project | Body pose from files or webcam |

The practical lesson uses an **Image Project** for supervised classification.

### 5.2. Example Applications (pages 62–65)

The lecture demonstrates classes for different devices such as SensorTile, Cradle Exp and IoT node.

Other suggested projects:

| Project | Example Classes |
|---|---|
| Face mask recognition | Mask / No mask |
| Tomato classification | Ripe (usually red) / Unripe (usually green) |
| Leaf recognition | Wilted or diseased leaves |
| Device recognition | SensorTile / Cradle Exp / IoT node |

### 5.3. Build, Train and Export a Model (pages 66–70)

| Step | Task |
|---:|---|
| 1 | Open the [training page](https://teachablemachine.withgoogle.com/train) and choose Image Project |
| 2 | Name each class and provide image samples using a webcam or upload |
| 3 | Save the project to Google Drive |
| 4 | Click Train Model and test the model using Preview |
| 5 | If performance is poor, collect more images and train again |
| 6 | Click Export Model → TensorFlow → Keras → Download my model |
| 7 | Unzip the downloaded files and copy the Python example code |

**Important lecture requirements:**

- Use at least **30 image samples per class**.
- Give every class a name.
- Add a class named **background** for images with no target object.
- Additional training settings are available under Advanced.
- Test the trained model before exporting.

The export options shown include TensorFlow.js, TensorFlow and TensorFlow Lite. For the Python demonstration, select TensorFlow and Keras.

### 5.4. Model Files and Python Libraries (page 71)

| File / Library | Purpose |
|---|---|
| keras_model.h5 | Saved trained Keras model |
| labels.txt | Class names (the slide caption has a spelling typo) |
| keras.models.load_model | Load the saved model |
| PIL / Pillow | Open and resize images |
| NumPy | Convert images into numerical arrays |

### 5.5. Python Inference

**Inference** means using a trained model to predict the output for new input data.

The lecture's inference pipeline:

~~~mermaid
flowchart LR
    I["Input image"] --> R["Resize and center crop to 224 x 224"]
    R --> A["Convert to NumPy array"]
    A --> N["Normalize pixel values"]
    N --> B["Input batch: 1 x 224 x 224 x 3"]
    B --> M["Keras model"]
    M --> P["Prediction"]
~~~

**Python code from page 71 (comments shortened):**

~~~python
from keras.models import load_model
from PIL import Image, ImageOps
import numpy as np

# Load the trained model
model = load_model('keras_model.h5')

# Prepare one RGB image
data = np.ndarray(shape=(1, 224, 224, 3), dtype=np.float32)
image = Image.open('<IMAGE_PATH>')

# Resize and center crop
size = (224, 224)
image = ImageOps.fit(image, size, Image.ANTIALIAS)

# Convert the image to an array and normalize
image_array = np.asarray(image)
normalized_image_array = (image_array.astype(np.float32) / 127.0) - 1

# Run inference
data[0] = normalized_image_array
prediction = model.predict(data)
print(prediction)
~~~

| Expression | Meaning |
|---|---|
| 1 | Number of images in the batch |
| 224 × 224 | Image height and width |
| 3 | RGB channels |
| float32 | 32-bit floating-point numerical type |
| ImageOps.fit | Resize and crop image to the required dimensions |
| np.asarray | Convert image pixels into an array |
| model.predict(data) | Run the trained model and return prediction scores |

The normalization formula **as written in the lecture** is:

$$
x_{normalized}=\frac{x}{127.0}-1
$$

It maps ordinary pixel values to approximately the range -1 to 1.

**Compatibility note (supplementary, not a change to the lecture code):** The snippet assumes a three-channel RGB image and an older version of Pillow supporting Image.ANTIALIAS. On newer versions, use Image.Resampling.LANCZOS and ensure the input image is converted to RGB. Follow the preprocessing specified by the exported model. The example has not been executed because the actual exported model and image files are not included in the PDF.

---

## Final Review

### Essential Concepts

| Term | Meaning |
|---|---|
| AI | Machines simulate intelligent processes |
| ANI | Narrow, task-specific intelligence |
| AGI | General human-like intellectual capability |
| ASI | Intelligence beyond human capabilities |
| ML | Learn models from data and experience |
| DL | Neural networks with multiple layers |
| Learning | Improve through experience |
| Perception | Interpret images, sounds, speech and text |
| Cognition | Process knowledge and make decisions |
| Feature | Input variable |
| Label | Known target output |
| Model | Learned representation |
| Classification | Predict a category |
| Regression | Predict a numerical value |
| Clustering | Group similar data |
| Association | Find relationships among entities |
| Policy | Method for choosing an action |
| Inference | Make predictions using a trained model |

### Numbers to Remember

| Item | Value from the Lecture |
|---|---|
| Term AI coined | 1955 |
| Deep Blue vs. Kasparov | 1997 |
| AlphaGo vs. Lee Sedol | 4–1 |
| AlphaGo Zero vs. AlphaGo Lee | 100–0 |
| AlphaGo Zero progress chart | 40 days |
| ML workflow | 7 steps |
| Dataset split example | 70% training / 30% test |
| Teachable Machine training | At least 30 samples per class |
| Model input image | 224 × 224 × 3 |
| Python input batch | 1 × 224 × 224 × 3 |

### Key Distinctions

| Do not confuse | Difference |
|---|---|
| AI / ML / DL | Broad field / data-driven learning / multilayer neural networks |
| Traditional programming / supervised learning | Explicit rules produce outputs / labeled examples produce a learned model |
| Classification / regression | Category / continuous numerical target |
| Clustering / association | Group similar items / identify relationships |
| Supervised / unsupervised learning | Labeled data / unlabeled data |
| Training / inference | Learn model / use model for predictions |
| Agent / environment | Decision-maker / world in which it acts |
| State / action / reward | Current situation / selected behavior / feedback |

---

**Source and scope:** All substantive sections of the 71-page PDF are covered in their lecture order. Repeated screenshots, transition pages and decorative illustrations are condensed. The diagrams are redrawn for GitHub Markdown. Clarifications of terminology and Python compatibility are marked separately. The agenda-only subjects Transfer Learning, GAN and Data Science have no dedicated content in this uploaded file.
