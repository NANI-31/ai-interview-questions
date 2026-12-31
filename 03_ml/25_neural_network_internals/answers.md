# Neural Network Internals — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What is an artificial neuron, and how do inputs, weights, and bias combine to produce an output?

**Answer**  
An artificial neuron is a tiny math unit that takes numeric inputs, multiplies each by a weight, adds them together with a bias, and passes the result through an activation function: `a = f(w₁·x₁ + w₂·x₂ + … + b)`. The weighted sum measures evidence, and the activation shapes the final output signal.

## 2. What is the role of weights and bias in a neural network, explained with a simple everyday example?

**Answer**  
Imagine deciding whether to carry an umbrella using rain chance and wind speed. Weights control how much each clue matters—giving rain chance a larger weight than wind. The bias sets your starting habit, like always carrying an umbrella in monsoon season. Training adjusts both numbers so predictions match real outcomes.

## 3. What do the input layer, hidden layers, and output layer each do in a neural network?

**Answer**  
The input layer passes raw numeric features into the network without changing them, such as pixels or age. Hidden layers transform those features step-by-step into useful patterns, like edges combining into shapes. The output layer produces the final prediction—for example, a single number for house price or class probabilities for spam detection.

## 4. What is a parameter in a neural network, and how do you count the parameters in one dense layer?

**Answer**  
A parameter is a learnable number stored inside the network—specifically, every weight and bias updated during training. In a dense layer with `n_in` inputs and `n_out` neurons, each neuron needs `n_in` weights plus `1` bias, giving `(n_in × n_out) + n_out` parameters. For `10` inputs and `5` neurons, that is `(10 × 5) + 5 = 55`.

## 5. What happens in a single forward pass from input values to a prediction?

**Answer**  
During a forward pass, input numbers flow layer-by-layer from left to right. Each neuron computes a weighted sum `z = w·x + b` and applies an activation function like ReLU to pass a new signal forward. The output layer turns the final signals into a prediction—such as a score or class probability.

## 6. What is a loss function, and what does it mean when the loss goes down during training?

**Answer**  
A loss function measures how wrong the network’s prediction is compared to the true answer, returning a single number—like squared error `(ŷ − y)²` for regression. Lower loss means smaller mistakes. When the loss steadily goes down during training, the network’s weights are improving and predictions are getting closer to the true labels.

## 7. What is a gradient in simple words, and why do we move weights in the opposite direction of the gradient?

**Answer**  
A gradient tells you which direction—and how steeply—the loss increases when you nudge a weight slightly upward. If the gradient is positive, increasing the weight raises the loss. Moving in the opposite direction, `w_new = w − η·g`, steps downhill toward lower loss, like walking down a valley to find the lowest point.

## 8. What is the difference between a weight (learned parameter) and a hyperparameter (like learning rate)?

**Answer**  
Weights and biases are learned parameters that the model automatically adjusts from training data to reduce loss. Hyperparameters are settings chosen by the human before training starts—such as learning rate, batch size, layer count, or epochs. They control how the model is built and trained, and are tuned using validation performance.

## 9. Why does a neural network need multiple epochs over the training data instead of seeing each example once?

**Answer**  
One epoch means the network sees every training example once. Because weights start random and each update uses a small learning rate `η` to avoid overshooting, a single pass is rarely enough to find good values. Repeating for multiple epochs lets the model gradually refine patterns, though too many epochs can cause overfitting.

## 10. What is the difference between training mode and inference (prediction) mode in a neural network?

**Answer**  
In training mode, the network computes gradients, updates weights, and activates training-only behaviors like Dropout (randomly zeroing neurons) and BatchNorm batch statistics. In inference mode (`model.eval()` with `no_grad`), weights stay frozen, gradients are skipped to save memory and time, Dropout turns off, and BatchNorm uses saved running averages for stable predictions.

## 11. What are the exact matrix shapes through a 2-layer MLP forward pass, including broadcasting and output logits?

**Answer**  
For batch size `B`, input width `d`, hidden width `h`, and `C` classes: `X` is `(B, d)`, `W₁` is `(d, h)`, and `b₁` is `(h,)` (broadcast across `B`). Computing `Z₁ = X @ W₁ + b₁` and `A₁ = ReLU(Z₁)` gives `(B, h)`. Then `W₂` is `(h, C)`, `b₂` is `(C,)`, and logits `Z₂ = A₁ @ W₂ + b₂` have shape `(B, C)`.

## 12. How do you derive backpropagation step-by-step via the chain rule for a single scalar neuron with squared error?

**Answer**  
Given `z = wx + b`, `a = σ(z)`, and loss `L = ½(a − y)²`, start at the loss: `∂L/∂a = a − y`. Multiply by the activation slope `∂a/∂z = σ'(z)` to obtain the error signal `δ = (a − y)·σ'(z)`. Finally, project backward to parameters and input: `∂L/∂w = δ·x`, `∂L/∂b = δ`, and `∂L/∂x = δ·w`.

## 13. How do computational graphs work, and why does deep learning use reverse-mode autograd instead of forward-mode?

**Answer**  
A computational graph records operations as nodes and tensor dependencies as directed edges. Forward-mode AD propagates tangents (JVP) once per input dimension, costing `O(P)` passes for `P` parameters. Reverse-mode AD (VJP, `autograd`) caches forward intermediates and propagates one scalar loss backward, computing all parameter gradients in a single sweep regardless of `P`.

## 14. How does central finite-difference gradient checking verify a custom backpropagation implementation?

**Answer**  
Perturb each parameter `θᵢ` by `±ε` (typically `10⁻⁵` to `10⁻⁷` in `float64`) and compute `g_num = (f(θ + εeᵢ) − f(θ − εeᵢ)) ÷ (2ε)`. Central differences cancel first-order truncation error, yielding `O(ε²)` accuracy versus `O(ε)` for one-sided checks. Compare against analytic `g` via relative error `‖g − g_num‖ ÷ (‖g‖ + ‖g_num‖) < 10⁻⁷`.

```python
import numpy as np

def grad_check(f, theta, grad, eps=1e-5):
    num_grad = np.zeros_like(theta, dtype=np.float64)
    for i in range(theta.size):
        step = np.zeros_like(theta, dtype=np.float64)
        step.flat[i] = eps
        num_grad.flat[i] = (f(theta + step) - f(theta - step)) / (2 * eps)
    return np.linalg.norm(grad - num_grad) / (
        np.linalg.norm(grad) + np.linalg.norm(num_grad) + 1e-12
    )
```

## 15. Why does Softmax plus Cross-Entropy simplify to `ŷ − y`, and how does the log-sum-exp trick prevent overflow?

**Answer**  
Differentiating `L = −Σ yₖ·log(ŷₖ)` with `ŷₖ = eᶻᵏ ÷ Σⱼ eᶻʲ` cancels Jacobian cross-terms into `∂L/∂z = ŷ − y`, giving clean linear gradients. Directly evaluating `eᶻ` overflows `float32` past `z ≈ 88.7`. Subtracting `m = max(z)` first—`log(Σ eᶻʲ⁻ᵐ) + m`—produces mathematically identical values while keeping every exponent `≤ 0`.

```python
import numpy as np

def cross_entropy_logits(logits, target_idx):
    shifted = logits - np.max(logits, axis=-1, keepdims=True)
    log_sum_exp = np.log(np.sum(np.exp(shifted), axis=-1, keepdims=True))
    log_probs = shifted - log_sum_exp
    return -log_probs[np.arange(len(logits)), target_idx].mean()
```

## 16. How does the dying ReLU problem differ mechanically from saturating sigmoid and tanh gradients?

**Answer**  
Sigmoid obeys `σ'(z) = σ(z)(1 − σ(z)) ≤ 0.25`, and tanh obeys `1 − tanh²(z) ≤ 1`; both decay exponentially across layers whenever `|z|` grows large, slowing updates smoothly. Dying ReLU occurs when negative updates push `z < 0` for every training example, yielding exact derivative `0` so the neuron stalls permanently without Leaky ReLU, GELU, or lower learning rates.

## 17. How do residual skip connections prevent the degradation problem mathematically during backpropagation?

**Answer**  
A residual block computes `y = x + F(x)`, yielding Jacobian `∂y/∂x = I + ∂F/∂x`. By the chain rule, `∂L/∂x = (∂L/∂y)·(1 + ∂F/∂x)`. That additive identity term (`1`) creates an unimpeded gradient highway to early layers even when `∂F/∂x` nears zero, letting deeper models learn near-identity mappings without suffering training accuracy degradation.

## 18. How does gradient clipping by global norm differ from clipping by value, and which do RNNs and transformers prefer?

**Answer**  
Clipping by value clamps each scalar gradient independently to `[−c, c]`, which distorts the update direction whenever one coordinate spikes. Clipping by global norm computes `‖g‖₂` across all parameters and rescales `g ← g · min(1, c ÷ ‖g‖₂)`. It bounds exploding step magnitude while preserving the exact gradient direction, making it standard for RNNs and transformers.

## 19. Why is standard self-attention `O(n² · d)` in compute and `O(n²)` in memory, and how does FlashAttention optimize it?

**Answer**  
Multiplying `Q @ Kᵀ` for sequence length `n` and head dimension `d` takes `O(n² · d)` FLOPs and writes an `n × n` matrix to slow GPU HBM, making softmax bandwidth-bound. FlashAttention tiles `Q`, `K`, and `V` into fast on-chip SRAM blocks with online softmax rescaling, returning exact attention using `O(n)` HBM memory without materializing the full matrix.

## 20. How does RMSNorm differ from LayerNorm, and why do modern LLMs like Llama, Gemma, and Mistral prefer it?

**Answer**  
LayerNorm computes both mean `μ` and variance `σ²` across features to normalize `((x − μ) ÷ √(σ² + ε))·γ + β`. RMSNorm drops mean-centering and bias `β`, dividing only by `RMS(x) = √((1/d)·Σ xᵢ² + ε)` and scaling by `γ`. It preserves rescaling invariance with fewer memory passes and lower kernel overhead while matching LLM quality.

## 21. How do you compute a CNN layer's output size and track receptive field growth across stacked convolutions?

**Answer**  
For input size `H`, kernel `K`, padding `P`, and stride `S`, output height is `H_out = ⌊(H + 2P − K) ÷ S⌋ + 1`. Padding preserves resolution (`P = (K − 1) ÷ 2` when `S = 1`), while stride downsamples. Receptive field grows recursively as `RFₗ = RFₗ₋₁ + (Kₗ − 1)·jₗ₋₁`, where cumulative jump updates via `jₗ = jₗ₋₁·Sₗ`.

## 22. What are teacher forcing and exposure bias in sequence-to-sequence training, and how do you mitigate exposure bias?

**Answer**  
Teacher forcing feeds the ground-truth previous token `yₜ₋₁` into the decoder during training instead of its own prediction `ŷₜ₋₁`, stabilizing gradients and speeding convergence. At inference, only model predictions are available—creating exposure bias where early errors compound. Mitigations include scheduled sampling, beam search, minimum Bayes risk decoding, or sequence-level RL fine-tuning.

## 23. How does label smoothing regularize classification training, and what tradeoffs or pitfalls does it introduce?

**Answer**  
Label smoothing replaces one-hot targets with `y_smooth = (1 − ε)y + ε ÷ K` over `K` classes (commonly `ε = 0.1`). Hard targets drive logits toward infinity because softmax never reaches exact `0` or `1`, causing overconfidence. Smoothing caps logit margins and improves calibration, though excessive `ε` blurs class separation and can degrade knowledge distillation teachers.

## 24. How does gradient accumulation simulate larger batch sizes under tight VRAM, and what breaks with BatchNorm?

**Answer**  
Run `k` micro-batches of size `b`, dividing each loss by `k` before `.backward()` so gradients sum to the average over effective batch `B = k·b`, then step and zero once. Activation VRAM stays proportional to `b`. Caveat: BatchNorm still computes batch statistics per micro-batch `b`, so prefer LayerNorm, GroupNorm, or SyncBN when `b` is small.

```python
accum_steps = 4
optimizer.zero_grad(set_to_none=True)
for step, (x, y) in enumerate(loader, 1):
    loss = criterion(model(x), y) / accum_steps
    loss.backward()
    if step % accum_steps == 0:
        torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
        optimizer.step()
        optimizer.zero_grad(set_to_none=True)
```

## 25. What is your systematic 5-step checklist for debugging `NaN` or exploding loss during neural network training?

**Answer**  
First, check inputs and targets for `NaN`/`inf`, outliers, or invalid class indices. Second, verify numerical stability in loss and softmax (use logits APIs, add `ε` inside `log`/`sqrt`, avoid unsafe `fp16` casts). Third, cut the learning rate `10×` and add warmup. Fourth, inspect layer gradient norms and apply `clip_grad_norm_`. Fifth, overfit one tiny batch under `detect_anomaly(True)`.

## 26. How do you register a PyTorch backward hook, clip gradients by norm, and verify autograd numerically in code?

**Answer**  
Attach `register_full_backward_hook` to a module (or `register_hook` to a tensor) to inspect gradient norms without altering forward math. Call `clip_grad_norm_` strictly after `.backward()` and before `optimizer.step()`. For custom ops or suspicious layers, `torch.autograd.gradcheck` automates central finite-difference checks in `float64` across every differentiable input.

```python
import torch
import torch.nn as nn

layer = nn.Linear(4, 2, dtype=torch.float64)
grad_norms = []
hook = layer.register_full_backward_hook(
    lambda mod, gi, go: grad_norms.append(go[0].norm().item())
)

x = torch.randn(3, 4, dtype=torch.float64, requires_grad=True)
layer(x).pow(2).sum().backward()
torch.nn.utils.clip_grad_norm_(layer.parameters(), max_norm=1.0)
hook.remove()

assert torch.autograd.gradcheck(lambda t: layer(t).pow(2).sum(), (x,), eps=1e-6)
```
