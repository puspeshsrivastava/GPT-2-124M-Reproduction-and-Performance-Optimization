◦ Developed a GPT-style Transformer language model from scratch, implementing core components such as multi-headed
self-attention, positional encoding, character-level tokenization, and autoregressive next-token prediction using PyTorch,
achieving progressive training loss reduction on the Tiny Shakespeare dataset.

◦ Built and pre-trained a 270M parameter Transformer (Gemma 3) end-to-end, including dataset processing with byte pair
encoding (BPE) tokenization, input-output pair creation for next-token prediction, model architecture assembly, and efficient
training on a single A6000 GPU, demonstrating coherent text generation capabilities.

◦ Implemented and compared three Parameter-Efficient Fine-Tuning (PEFT) methods—Soft-Prompt Tuning, Adapter-Based
Fine-Tuning, and LoRA—on the T5-small model using the IMDB dataset, achieving test accuracies of approximately 77%,
88.4%, and 90.2% respectively; with trainable parameters as low as 0.017%, 1.3%, and 0.5% of the full model, demonstrating
trade-offs between parameter efficiency and accuracy.
