ShowerThought Project Brief

Overview:
ShowerThought is a proxy/thought engine that manipulates language model behavior through vector arithmetic on embeddings. It provides two operational modes:

1. Thought Engine Mode – Exposes reasoning endpoints that compute and return context-aware thought vectors. Clients can query these endpoints to obtain intermediate reasoning representations before a final model call.
2. Model Alignment Mode – Uses pre‑computed vector offsets to nudge the model’s responses toward desired attributes (e.g., friendliness, formality, domain‑specific tone). Offsets are derived by taking the difference between a neutral baseline embedding and an attribute‑specific embedding, then scaling the offset by a configurable magnitude or percentage before adding it to the prompt embedding.

Technical Approach:
- Compute a neutral baseline embedding (e.g., generic "none" prompt).
- For each target attribute, compute attribute embedding (e.g., "friendly", "technical").
- Offset = AttributeEmbedding – BaselineEmbedding.
- Apply: AdjustedEmbedding = PromptEmbedding + scale * Offset where scale ∈ [0,1] or an absolute magnitude.
- Provide an API to request offsets and to inject them into downstream model calls.

Implementation Steps:
1. Set up a FastAPI service exposing `/thought` and `/align` endpoints.
2. Integrate an embedding provider (OpenAI, HuggingFace, etc.) for real‑time vector extraction.
3. Store baseline and attribute vectors in a simple SQLite store.
4. Implement scaling logic and expose configuration via query parameters.
5. Add unit tests for vector arithmetic correctness and end‑to‑end API flow.
6. Containerize with Docker for easy deployment.

Deliverables:
- API specification (OpenAPI).
- Source code repository with README, tests, Dockerfile.
- Documentation on how to add new attributes and calibrate scaling factors.

Potential Extensions:
- Dynamic learning of offsets from user feedback.
- Integration with RLHF pipelines for continual alignment.
- UI dashboard for visualizing vector spaces.

The project resides at ~/potential_projects/showerthought/.