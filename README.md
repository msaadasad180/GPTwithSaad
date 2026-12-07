GPT from Scratch

A small, educational GPT language model built from the ground up. The project starts with a simple bigram model and gradually develops the ideas that make a decoder-only Transformer work.

The goal is to make each step understandable: begin with a model that predicts the next token from the current one, then add the mechanisms needed to use context and learn richer patterns.

Model progression
Bigram baseline — predicts the next token using only the current token.
Training data and batches — turns text into token IDs and prepares input/target sequences for next-token prediction.
Embeddings and positional information — represents tokens as vectors and gives the model information about their positions.
Self-attention — lets each token gather information from earlier tokens in the sequence.
Multi-head attention — learns several attention patterns in parallel.
Transformer blocks — combines attention, feed-forward layers, residual connections, and normalization.
Training and text generation — optimizes the model on a text corpus and samples continuations one token at a time.
How it works
Given a sequence of tokens, the model estimates a probability distribution for the next token at every position. During training, it compares those predictions with the next tokens in the text and adjusts its parameters to reduce the prediction error.

The attention mechanism is causal: a position can use information from itself and earlier positions, but not from future tokens. This keeps training aligned with the next-token generation task.

At generation time, the model takes a prompt, predicts a distribution for the next token, samples a token, and appends it to the sequence. It repeats this process to produce a continuation.

What this project demonstrates
How next-token prediction works
Why a bigram model has limited context
How token and position embeddings represent sequence inputs
How masked self-attention uses context
How Transformer blocks are assembled
How a language model is trained and used to generate text
This is an educational implementation intended to make the model’s components easier to inspect and understand. It is not intended to match the scale or performance of production language models.

Getting started
Explore the implementation in the repository and follow the model from the bigram baseline through the Transformer. Training data, dependencies, and run commands depend on the files included with this project.

Background
This project was built by following a video walkthrough of implementing a small GPT language model from scratch.