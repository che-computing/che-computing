# LLMs for Engineers

**CHEG 667-013 — Chemical Engineering with Computers**  
Department of Chemical and Biomolecular Engineering, University of Delaware

A hands-on workshop on Large Language Models and machine learning for engineers. Learn how to train a GPT from scratch, run local models, build retrieval-augmented generation systems, connect LLMs to tools to build agentic systems, and explore the underlying machine learning methods by implementing a simple neural network.

## Sections

| # | Topic | Description |
|---|-------|-------------|
| [01](01-nanogpt/) | **nanoGPT** | Train a small transformer on Shakespeare. Explore model parameters, temperature, and text generation. |
| [02](02-ollama/) | **Local models with Ollama** | Run pre-trained LLMs locally. Summarize documents, query arXiv, generate code, build custom models. |
| [03](03-rag/) | **Retrieval-Augmented Generation** | Build a RAG system: chunk documents, embed them, and query with an LLM grounded in your own data. |
| [04](04-semantic-search/) | **Advanced retrieval** | Hybrid BM25 + vector search with cross-encoder re-ranking. Compares summarization versus raw retrieval. |
| [05](05-tool-use/) | **Tool use and agentic systems** | Connect an LLM to Python functions via tool calling. Build a thermo assistant. Understand how ChatGPT, Claude, and Copilot actually work. |
| [06](06-neural-networks/) | **Building a neural network** | Implement a one-hidden-layer network from scratch in numpy, then in PyTorch. Fits $C_p(T)$ data for N₂. |



## Prerequisites

- A terminal (macOS/Linux, or WSL on Windows)
- Python 3.10+
- Basic comfort with the command line
- [Ollama](https://ollama.com) (sections 02–05)

## Getting started



Each section has its own `README.md` with a full walkthrough, exercises, and any code or data needed. See [vocab.md](vocab.md) for a glossary of key terms organized by section.

### Additional dependencies

These sections require libraries beyond the base course environment. From the top-level project directory, add them with `uv`:

**Section 01 (nanoGPT) and 06 (neural networks):**

```bash
uv add torch tiktoken numpy matplotlib
```

**Note:** On Apple Silicon Macs, PyTorch GPU acceleration (MPS) works out of the box. On NVIDIA GPU machines, the default install is CPU-only and you need to reinstall with CUDA support. See [pytorch.md](01-nanogpt/pytorch.md) for troubleshooting and device-specific instructions.

**Sections 03–04 (RAG and semantic search):**

```bash
uv add llama-index-core llama-index-readers-file llama-index-llms-ollama llama-index-embeddings-huggingface llama-index-retrievers-bm25 sentence-transformers nltk
```

Then `cd` into the section directory before running scripts or notebooks, since they reference local data files:

```bash
cd llms/06-neural-networks
uv run python nn_torch.py
```

Or activate the environment:

```bash
source .venv/bin/activate
cd llms/06-neural-networks
python nn_torch.py
```

## License

MIT

## Author

Eric M. Furst, University of Delaware
