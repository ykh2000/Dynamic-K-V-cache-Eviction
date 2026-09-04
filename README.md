# Dynamic-K-V-cache-Eviction
Dynamic K-V cache Eviction for Long Context LLMs

| Topic | Depth needed | What you should understand |
|---|---|---|
| Python basics | Moderate | Variables, functions, lists, files, virtual environments |
| PyTorch basics | Light | Tensors, GPU vs CPU, loading a model; no need to train a network |
| What an LLM is | Moderate | It predicts the next token repeatedly |
| Tokens and tokenization | Moderate | Text becomes token IDs; context length is measured in tokens |
| Transformer architecture | Light | A stack of attention and feed-forward layers |
| Self-attention | Moderate | A token can use relevant earlier tokens |
| Q, K, V | Moderate | Query asks; Key matches; Value carries information |
| Causal masking | Light | During generation, tokens only see the past |
| Multi-head attention | Light | Multiple attention patterns operate in parallel |
| Embeddings and logits | Light | Text → vectors → probabilities for the next token |
| Autoregressive generation | Moderate | Generate one token, append it, repeat |
| Inference vs training | Light | Your project is inference-only; you are not training the model |
| KV cache | **Deep dive** | What K/V are stored, why reuse speeds generation, why memory grows |
| Cache tensor shape | Moderate | Cache is organized by layers, heads, sequence length, and head dimension |
| Hugging Face Transformers | Moderate | Load model/tokenizer, call `generate`, use `use_cache=True` |
| `past_key_values` / Cache API | **Deep dive later** | Needed when you start implementation in Weeks 3–4 |
| Sliding-window/FIFO eviction | Moderate | Baselines you will implement and compare |
| Attention-based token importance | Moderate | Basis for your dynamic eviction policy |
| Long-context evaluation | Moderate | Needle-in-a-haystack retrieval, accuracy, latency, memory |


Your study order should be:
1. LLM, tokens, generation
2. Transformer and self-attention
3. Q, K, V and causal masking
4. KV cache
5. Hugging Face inference
6. Eviction policies and evaluation
