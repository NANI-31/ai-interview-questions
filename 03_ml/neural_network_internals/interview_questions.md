1. What is an artificial neuron, and how do inputs, weights, and bias combine to produce an output?
2. What is the role of weights and bias in a neural network, explained with a simple everyday example?
3. What do the input layer, hidden layers, and output layer each do in a neural network?
4. What is a parameter in a neural network, and how do you count the parameters in one dense layer?
5. What happens in a single forward pass from input values to a prediction?
6. What is a loss function, and what does it mean when the loss goes down during training?
7. What is a gradient in simple words, and why do we move weights in the opposite direction of the gradient?
8. What is the difference between a weight (learned parameter) and a hyperparameter (like learning rate)?
9. Why does a neural network need multiple epochs over the training data instead of seeing each example once?
10. What is the difference between training mode and inference (prediction) mode in a neural network?
11. What are the exact matrix shapes through a 2-layer MLP forward pass, including broadcasting and output logits?
12. How do you derive backpropagation step-by-step via the chain rule for a single scalar neuron with squared error?
13. How do computational graphs work, and why does deep learning use reverse-mode autograd instead of forward-mode?
14. How does central finite-difference gradient checking verify a custom backpropagation implementation?
15. Why does Softmax plus Cross-Entropy simplify to `ŷ − y`, and how does the log-sum-exp trick prevent overflow?
16. How does the dying ReLU problem differ mechanically from saturating sigmoid and tanh gradients?
17. How do residual skip connections prevent the degradation problem mathematically during backpropagation?
18. How does gradient clipping by global norm differ from clipping by value, and which do RNNs and transformers prefer?
19. Why is standard self-attention `O(n² · d)` in compute and `O(n²)` in memory, and how does FlashAttention optimize it?
20. How does RMSNorm differ from LayerNorm, and why do modern LLMs like Llama, Gemma, and Mistral prefer it?
21. How do you compute a CNN layer's output size and track receptive field growth across stacked convolutions?
22. What are teacher forcing and exposure bias in sequence-to-sequence training, and how do you mitigate exposure bias?
23. How does label smoothing regularize classification training, and what tradeoffs or pitfalls does it introduce?
24. How does gradient accumulation simulate larger batch sizes under tight VRAM, and what breaks with BatchNorm?
25. What is your systematic 5-step checklist for debugging `NaN` or exploding loss during neural network training?
26. How do you register a PyTorch backward hook, clip gradients by norm, and verify autograd numerically in code?
