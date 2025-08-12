# Transformer Model Implementation

This repository contains a PyTorch implementation of the Transformer model, as described in the paper "Attention Is All You Need".

The code provides modules for:

- **Self-Attention:** Implements the core self-attention mechanism.
- **Transformer Block:** Combines self-attention, layer normalization, and a feed-forward network.
- **Encoder:** Stacks multiple Transformer Blocks to process the input sequence.
- **Decoder Block:** Implements the masked self-attention, cross-attention, layer normalization, and feed-forward network for the decoder.
- **Decoder:** Stacks multiple Decoder Blocks to generate the output sequence.
- **Transformer:** Combines the Encoder and Decoder to form the complete Transformer model.

## Getting Started

### Prerequisites

- Python 3.6 or higher
- PyTorch
