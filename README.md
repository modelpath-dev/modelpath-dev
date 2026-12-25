## Chandan Kumar

I'm a founding AI engineer at [OSVI](https://www.osvi.ai/), working on speculative speech synthesis and [agent simulations](https://www.osvi.ai/evals). I built [OSVI's MCP server](https://docs.osvi.ai/mcp/overview).

I'm building **self-improving RAG for voice and chat agents**. My pipeline extracts answers from human operators' replies, checks for conflicts with existing knowledge, and indexes only what reviewers approve.

I built a hybrid retriever with pgvector, PostgreSQL full-text search, and reciprocal rank fusion. On [our benchmark](https://www.osvi.ai/blogs/rag-for-hotel-and-hostel-chains), the retrieval hit rate rose from **80.4% to 89.2%** and median search time with a warm cache fell from **545 ms to 2.2 ms**.

### Open source

- [**Distill**](https://github.com/modelpath-dev/Distill) trains a small local model on coding tasks you repeat, like writing commit messages.
- [**ShieldPrompt**](https://github.com/modelpath-dev/ShieldPrompt) masks personal data in prompts and restores it in the model's reply.

I added [interruption controls](https://github.com/huggingface/speech-to-speech/pull/722) to Hugging Face's speech client and fixed a [batching bug in ESPnet](https://github.com/espnet/espnet/pull/6670).

[cml.codes](https://cml.codes/) · [Writing](https://cml.codes/blog) · [Email](mailto:cml.codes@gmail.com)
