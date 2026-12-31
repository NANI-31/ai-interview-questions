# Deep Learning Basics — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What is the difference between Artificial Intelligence (AI), Machine Learning (ML), and Deep Learning (DL)?

**Answer**  
AI is the broad goal of making computers act intelligently, including rule-based systems like chess engines. ML is a subset where systems learn patterns from data instead of hard-coded rules, like spam filters. DL is a subset of ML using multi-layer neural networks to learn raw features automatically, like voice assistants recognizing speech.

## 2. What makes a neural network "deep" compared to a shallow model?

**Answer**  
A shallow model has zero or one hidden layer, such as linear regression or a simple perceptron, and relies heavily on manually engineered features. A deep network stacks many hidden layers sequentially so each layer learns increasingly abstract concepts—for example, raw pixels become edges, edges become shapes, and shapes become faces.

## 3. When should you start with classical ML instead of jumping straight to deep learning?

**Answer**  
Start with classical ML—like logistic regression or gradient-boosted trees—when you have small-to-medium tabular data, limited compute, or need fast baselines and clear interpretability, such as predicting customer churn from a spreadsheet. Reserve deep learning for large unstructured data like images, audio, or text where hand-crafting features is impractical.

## 4. Why do deep learning models need GPUs (and TPUs) more than traditional ML algorithms?

**Answer**  
Deep learning training performs millions of small, independent matrix multiplications and additions across huge batches and layers. CPUs have few powerful cores optimized for sequential logic, while GPUs pack thousands of simpler cores built for massive parallel math. TPUs specialize even further for tensor operations, turning days of training into minutes.

## 5. What is a tensor in deep learning, with simple examples of 0D, 1D, 2D, and 3D tensors?

**Answer**  
A tensor is a multi-dimensional array of numbers storing model data and weights. A 0D tensor (scalar) is one number, like a house price. A 1D tensor (vector) is a list, like daily temperatures. A 2D tensor (matrix) is a table or grayscale image. A 3D tensor adds a channel, like an RGB color photo.

## 6. What are common deep learning tasks across images, text, and audio?

**Answer**  
In images, common tasks include classification (cat vs. dog), object detection (drawing boxes around cars), and segmentation (labeling every pixel). In text, tasks include sentiment analysis, translation, summarization, and chat generation. In audio, typical tasks are speech-to-text transcription, speaker identification, noise cancellation, and music or audio event classification.

## 7. What is the difference between supervised, unsupervised, and self-supervised deep learning?

**Answer**  
Supervised learning trains on human-labeled pairs, like photos tagged "cat" or "dog." Unsupervised learning finds hidden structure without labels, like clustering similar shoppers or reducing dimensions. Self-supervised learning creates its own labels directly from raw data—for example, masking a word in a sentence and training the model to predict it.

## 8. What is the difference between PyTorch and TensorFlow/Keras for a beginner?

**Answer**  
PyTorch uses clean, Pythonic eager execution that feels like NumPy, making debugging straightforward, so it dominates research and most modern tutorials. Keras (TensorFlow's high-level API) offers concise `model.fit()` calls for quick prototyping, while TensorFlow provides mature deployment tools. Beginners can start with either—PyTorch is widely favored today for flexibility.

## 9. Why does deep learning usually require more labeled data and careful preprocessing than tree-based models?

**Answer**  
Deep networks have millions of parameters and minimal built-in assumptions, so small datasets let them memorize noise instead of generalizing. Gradient descent is also sensitive to scale, so unscaled inputs (like age `25` vs. salary `80,000`) skew updates. Trees split one feature threshold at a time, making them naturally scale-invariant and data-efficient.

## 10. What are the basic steps to train and evaluate a deep learning model from scratch?

**Answer**  
First, collect, clean, normalize, and split data into train, validation, and test sets. Second, pick an architecture, loss function, and optimizer. Third, loop over batches: run the forward pass, compute loss, backpropagate gradients, and update weights. Fourth, tune hyperparameters using validation metrics, then evaluate once on the held-out test set.

## 11. What is the difference between a perceptron and an MLP, and why are non-linear activations required?

**Answer**  
A perceptron computes one linear score `z = wᵀx + b` followed by a step threshold, so it can only separate linearly separable classes. A multi-layer perceptron (MLP) stacks hidden layers with smooth non-linear activations like ReLU. Without non-linearities, stacked linear layers collapse into a single matrix multiply (`W₂(W₁x) = Wx`), preventing the network from learning curved boundaries.

## 12. How do ReLU, Leaky ReLU, GELU, Sigmoid, and Softmax differ, and when do you use each?

**Answer**  
ReLU (`max(0, z)`) is fast and avoids positive saturation, though neurons can die at zero. Leaky ReLU (`max(αz, z)`) keeps a small negative slope to prevent dead units. GELU smoothly weights inputs by Gaussian probability, excelling in transformers. Sigmoid (`σ(z) = 1 ÷ (1 + e⁻ᶻ)`) maps binary probabilities; Softmax normalizes multi-class logits (`eᶻⁱ ÷ Σⱼ eᶻʲ`) to sum to `1`.

## 13. What causes vanishing and exploding gradients, and how do you fix them?

**Answer**  
During backpropagation, gradients multiply layer Jacobians across depth: repeated values `< 1` shrink exponentially to zero (vanishing, stalling early layers), while values `> 1` blow up to `NaN` (exploding). Fixes include ReLU/GELU activations, Xavier or Kaiming initialization, residual skip connections, BatchNorm or LayerNorm, LSTM gating, lower learning rates, and gradient clipping (`clip_grad_norm_`).

## 14. What is the intuition behind the forward pass and backpropagation?

**Answer**  
In the forward pass, inputs flow layer by layer through weights and activations to produce predictions `ŷ` and a scalar loss `L`, caching intermediate tensors. Backpropagation runs the chain rule in reverse from `L` to every weight (`∂L ÷ ∂wᵢ`), reusing upstream gradients to compute all parameter sensitivities efficiently in a single backward sweep.

## 15. When should you choose MSE, Binary Cross-Entropy, or Cross-Entropy loss?

**Answer**  
Use Mean Squared Error (`(1 ÷ n) × Σ(yᵢ − ŷᵢ)²`) for continuous regression, as it penalizes large errors quadratically. Use Binary Cross-Entropy (`−[y·log(p) + (1 − y)·log(1 − p)]`) for binary or independent multi-label targets. Use categorical Cross-Entropy (`−Σ yᵢ·log(pᵢ)`) for mutually exclusive multi-class classification, pairing raw logits with numerically stable Softmax.

## 16. How do SGD, Momentum, RMSProp, Adam, and AdamW differ?

**Answer**  
Vanilla SGD steps opposite the current mini-batch gradient (`θ ← θ − ηg`), oscillating in steep ravines. Momentum adds an exponential moving average of gradients to smooth direction. RMSProp scales steps by inverse root-mean-square gradient magnitude per parameter. Adam combines both first and second moments with bias correction. AdamW decouples L₂ weight decay from adaptive gradient scaling, improving generalization.

## 17. Why do modern deep learning runs use learning rate warmup and cosine decay?

**Answer**  
Too high a learning rate diverges or skips minima; too low crawls and stalls. Linear warmup ramps `η` gently from zero so early noisy gradients and Adam's variance estimates stabilize before taking large steps. Cosine decay then smoothly anneals `η` toward zero, letting the model settle cleanly into flatter, better-generalizing minima.

## 18. How do batch size, epoch, and iteration relate, and what are the batch size tradeoffs?

**Answer**  
One **epoch** passes through all `N` training examples once; one **iteration** updates weights on a single mini-batch of size `B`, taking roughly `N ÷ B` iterations per epoch. Larger batches maximize GPU throughput and give lower-variance gradients, but consume more memory and can sharpen minima. Smaller batches add helpful gradient noise and generalize well.

## 19. How does Batch Normalization differ from Layer Normalization, and why do transformers use LayerNorm?

**Answer**  
BatchNorm normalizes each feature channel across the **mini-batch** (plus spatial positions), requiring running mean/variance statistics at inference and stable large batches. LayerNorm normalizes across the **feature dimension** of each individual example independently. Transformers prefer LayerNorm because sequence lengths vary, batches can be small, train and inference behavior match identically, and token statistics stay independent across sequences.

## 20. How do dropout, weight decay, and early stopping regularize a neural network?

**Answer**  
Dropout randomly zeroes activations with probability `p` during training, preventing neuron co-adaptation and approximating an implicit ensemble (disabled at inference). Weight decay (`λ‖w‖₂²`) shrinks parameter magnitudes toward zero, smoothing overly complex functions. Early stopping monitors validation loss and halts training—restoring the best checkpoint—once generalization stops improving before memorizing training noise.

## 21. Why is proper weight initialization important, and when do you pick Xavier versus Kaiming?

**Answer**  
Initializing all weights to zero makes every neuron compute identical gradients, never breaking symmetry. Random weights that are too large or small cause activations and gradients to explode or vanish. Xavier (Glorot) initialization scales variance by `2 ÷ (nᵢₙ + nₒᵤₜ)` for Sigmoid/Tanh. Kaiming (He) uses `2 ÷ nᵢₙ` to compensate for ReLU halving activations.

## 22. What is the intuition behind CNNs, including convolutions, pooling, and inductive bias?

**Answer**  
Convolutional layers slide small learned kernels across inputs, reusing identical weights at every position to detect local motifs like edges or textures while keeping parameter counts small. Pooling downsamples feature maps for wider receptive fields and slight shift invariance. Their inductive biases—**locality** and **translation equivariance**—make CNNs highly sample-efficient on images and signals.

## 23. What are the main limitations of RNNs and LSTMs compared to transformers?

**Answer**  
RNNs process tokens strictly sequentially, blocking parallelization across sequence length and compressing history into a fixed-size hidden state that forgets long-range context via vanishing gradients. LSTMs add gated memory cells to mitigate forgetting, yet remain slow to train sequentially. Transformers use self-attention to connect every token pair in parallel with `O(1)` path length.

## 24. How do you diagnose overfitting versus underfitting from training and validation loss curves?

**Answer**  
**Underfitting** shows both training and validation losses plateauing high with a narrow gap—fix with greater capacity, better features, longer training, or lower regularization. **Overfitting** shows training loss falling steadily while validation loss flattens or rises, widening the generalization gap—fix with more data, augmentation, dropout, weight decay, simpler architecture, or early stopping.

## 25. How does transfer learning work, and when should you freeze layers versus fine-tune?

**Answer**  
Transfer learning starts from a backbone pretrained on a massive dataset so early layers already capture reusable features like edges or grammar. Replace the task head and adapt it to your target dataset. With small or similar datasets, **freeze** the backbone and train only the head; with larger or shifted domains, unfreeze top layers with a smaller learning rate.

## 26. What does a standard PyTorch training and evaluation loop look like?

**Answer**  
Switch to `model.train()`, clear stale gradients with `optimizer.zero_grad()`, run the forward pass, compute loss, call `loss.backward()`, and update weights with `optimizer.step()`. For validation, wrap inference in `model.eval()` and `torch.no_grad()` to disable dropout, use BatchNorm running statistics, skip autograd graph storage, and reduce memory overhead cleanly.

```python
import torch

model.train()
for x, y in train_loader:
    optimizer.zero_grad()
    loss = criterion(model(x), y)
    loss.backward()
    optimizer.step()

model.eval()
with torch.no_grad():
    val_loss = sum(criterion(model(x), y).item() for x, y in val_loader)
```

## 27. What is mixed precision training with fp16 or bf16, and when do you need loss scaling?

**Answer**  
Mixed precision runs heavy matrix multiplies in 16-bit (`fp16` or `bf16`) while keeping master weights and sensitive reductions in `fp32`, roughly doubling throughput and cutting activation memory nearly in half. Because `fp16` has a narrow dynamic range, small gradients underflow to zero without `GradScaler` loss scaling. `bf16` matches `fp32`'s exponent range, avoiding loss scaling entirely.

```python
import torch

scaler = torch.amp.GradScaler("cuda")
for x, y in train_loader:
    optimizer.zero_grad()
    with torch.amp.autocast("cuda", dtype=torch.float16):
        loss = criterion(model(x), y)
    scaler.scale(loss).backward()
    scaler.step(optimizer)
    scaler.update()
```

## 28. When does classical ML beat deep learning on tabular data?

**Answer**  
Gradient-boosted trees and regularized linear models usually outperform neural networks on small-to-medium tabular datasets (`< 100k` rows) with heterogeneous columns, skewed distributions, missing values, and irregular sharp thresholds. Neural nets shine when data is massive, unstructured (images, text, audio), or requires end-to-end multimodal embeddings. Classical models also train faster, need less tuning, and offer easier interpretability.
