# Ask Your Docs — a live, in-browser RAG demo

A self-contained **Retrieval-Augmented Generation (RAG)** demo that runs entirely in the browser — **no backend, no API key, no build step.** It computes real semantic embeddings client-side, retrieves the most relevant passages by cosine similarity, and composes a grounded answer with inline citations.

**▶ Live demo:** https://mmuneebrehman.github.io/ask-your-docs/

> Preloaded with a knowledge base about me, so it doubles as an interactive résumé —
> try *“What is Muneeb’s experience with Kubernetes?”* — or paste your own documents.

---

## How it works

```
Document → Chunk → Embed ──┐
                           ▼
                    Vector index (in-memory)
                           ▲
Question  → Embed ─────────┘→ Cosine top-k → Grounded answer + citations
```

1. **Index** — each document is split into overlapping chunks; every chunk is embedded into a 384-dim vector with `all-MiniLM-L6-v2` (via [transformers.js](https://github.com/xenova/transformers.js), running on WebAssembly).
2. **Retrieve** — the question is embedded with the same model; cosine similarity ranks the chunks and returns the top-k.
3. **Generate** — by default an **extractive** answer is composed from the best-matching sentences with `[n]` citations. Optionally, plug in an OpenAI key to have an LLM write the answer grounded strictly in the retrieved context.

## Features

- 🔒 **Private by design** — everything runs in your tab; nothing is sent to any server (an optional LLM call goes directly to OpenAI if *you* add a key).
- 🧠 **Real embeddings** — semantic search, not keyword matching.
- 🪄 **Graceful fallback** — if the model can’t download, it falls back to a TF-IDF cosine retriever so the demo still works.
- 📄 **Bring your own docs** — paste any text and re-index instantly.
- 🎛️ **Tunable** — adjust top-k and switch between extractive and LLM answer modes.
- 🔗 **Cited** — every answer links back to the passages it came from, with similarity scores.

## Tech

| Concern | Choice |
|---|---|
| Embeddings | `Xenova/all-MiniLM-L6-v2` (384-dim, mean-pooled, normalized) |
| Runtime | transformers.js (ONNX Runtime Web / WASM) |
| Retrieval | in-memory cosine similarity, top-k |
| Fallback | TF-IDF vectorizer + cosine |
| Generation | extractive (default) or OpenAI Chat Completions (optional) |
| Hosting | static file on GitHub Pages — zero backend |

## Run locally

It’s a single static file — no install required:

```bash
# from this folder
python3 -m http.server 8000
# open http://localhost:8000
```

## Notes

- First load downloads the embedding model (~23 MB, cached afterward by the browser).
- The optional OpenAI mode keeps your key in the browser tab only and calls the API directly from the client.

---

Built by **[Muneeb Ur Rehman](https://mmuneebrehman.github.io/mmuneebrehman/)** · [GitHub](https://github.com/mmuneebrehman)
