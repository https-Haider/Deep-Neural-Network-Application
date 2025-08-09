**Description**
Lightweight NumPy implementation of the Coursera Neural Networks and Deep Learning final programming assignment. Build, train and evaluate a feedforward neural network from scratch for a small image-classification task (e.g., MNIST / binary cat detector). Focus: clarity, modularity, and reproducibility.

**Highlights**

Pure NumPy forward/backward propagation and parameter updates

Training loop with loss & accuracy logging and model checkpointing

Minimal dependencies and a runnable demo notebook

**Repository layout**

graphql
Copy
Edit
model.py        # network classes / forward & backward functions
train.py        # training pipeline (load data, train, save checkpoints)
utils.py        # data loading, preprocessing, helper functions
notebook.ipynb  # demo / visualization and quickstart
data/           # (example) dataset / README for preparing data
weights/        # saved model checkpoints (gitignored)
**Requirements**

Python 3.8+

numpy, matplotlib (optional for plots), tqdm (optional)

**Quick start**

**Install deps:**

bash
Copy
Edit
pip install numpy matplotlib tqdm
Prepare dataset under data/ (see data/README or notebook for format).

**Train:**

bash
Copy
Edit
python train.py --data data/ --epochs 50 --lr 0.01 --batch 64
Inspect results in notebook.ipynb or load saved weights from weights/.

**Expected output**

weights/ contains .npy model checkpoints

Console logs of training loss/accuracy and optional plot images from the notebook

**Notes**

Designed for teaching — not optimized for production.

Extendable: add predict.py / evaluate.py or swap datasets.
