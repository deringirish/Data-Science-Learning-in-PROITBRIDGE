# 

### Agenda at a glance
1. Deep Math behind Optimizers
1. How to choose betwen different Loss Functions?



---

Taking the word iteration into account clarifies the exact math: an iteration is one single forward-and-backward pass that updates the model's weights, while an epoch is the total number of iterations needed to see every sample in the dataset once.
The core formula connecting all of them is:
\(\text{Iterations\ per\ Epoch}=\left\lceil \frac{\text{Total\ Training\ Samples\ }(N)}{\text{Batch\ Size\ }(B)}\right\rceil \)

How "Iteration" Changes Across the Three Methods

Suppose you have N = 1,000 samples and train for 5 epochs:

Method	Batch Size (B)	1 Iteration Equals...	Iterations per Epoch	Total Iterations (for 5 Epochs)
Batch Gradient Descent	1,000 (N)	Processing all 1,000 samples	1 iteration	5 iterations
Mini-Batch Gradient Descent	100 (B)	Processing 1 mini-batch of 100 samples	10 iterations	50 iterations
Stochastic Gradient Descent (SGD)	1	Processing 1 single sample	1,000 iterations	5,000 iterations


Why This Distinction Matters in Practice

• Training logs and progress bars: Frameworks like PyTorch and TensorFlow often track progress using steps (another word for iterations) rather than epochs, especially when datasets are massive.
• Learning rate schedulers: Some schedulers adjust the learning rate after every epoch, while others (like warmup or cosine decay schedules in transformers) adjust after every iteration.
• Compute time: One iteration of Batch GD takes much longer than one iteration of SGD, because Batch GD computes gradients for all N samples before making a single update.
If you are working with a specific framework (like PyTorch or TensorFlow/Keras), let me know and I can show you where iterations and epochs appear in its training logs and schedulers.
