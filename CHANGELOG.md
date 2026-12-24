# Changelog

[1.1.3]

- Base image cloudron/base 6.0.3: Ubuntu security and maintenance updates (among them glibc, curl, GnuPG and jq). The application itself is unchanged.

[1.1.2]

- Upstream text-embeddings-inference 1.10.0 to 1.10.1.
- Base image cloudron/base 6.0.2 (Ubuntu security updates).
- Upstream fixes in 1.10.1: `config.json` compatibility with Transformers v5 (PR 1018), ORT `config.json` parsing for nomic and DistilBERT configs (PR 1014), mean pooling in mixed pooled and raw Candle batches (PR 1007), finite embeddings for zero and subnormal vectors during normalisation (PR 1010). If you serve a model whose config or pooling these touch, compare new vectors with stored ones and re-embed if they differ.
- Upstream now allows the `Authorization` header in cross-origin (CORS) preflight requests (PR 1009), so a browser page that calls the API with the Bearer key can pass the preflight.

[1.1.1]

- Upstream text-embeddings-inference 1.9.4 to 1.10.0. The base image is unchanged.
- Security: the startup log no longer prints the API key (upstream PR 966, "Redact --api-key in the startup log"). Earlier releases of this package, which pass the key to the server through its API_KEY environment variable, wrote it in plain text into the app log at every start.
- **If your app logs from an earlier version could have been seen or copied by somebody who should not hold the key**
  (shared logs, support bundles, log collectors), make a new one: delete `/app/data/.secrets/keys.env` and restart the app, then give
  the new key to your clients.
- Changed upstream: models that declare problem_type multi_label_classification now return independent sigmoid scores when raw_scores is false, so the scores no longer sum to one; use raw_scores true for the raw logits (PR 983). This matters only if you set TEI_MODEL_ID to such a classifier.
- Changed upstream: if PROMETHEUS_PORT is set in the app environment to a port other than the API port, /metrics is now served only on that port and no longer on the app's own address (PR 678). The package does not set it.
- Upstream also fixes padding and attention masking for several model families (batched DeBERTa-v2, Gemma3 unpadded batches, Qwen3 equal-length batches and raw token embeddings, SPLADE pooling on BERT and DistilBERT; PRs 954, 943, 883, 975, 981). If you use one of these with a stored vector index, compare new vectors with stored ones and re-embed if they differ.

[1.1.0]

- Base image cloudron/base 5.1.0 to 6.0.1 (Ubuntu 26.04): the operating system moves to Ubuntu 26.04, with current security updates including the removal of the compromised eMudhra emSign ECC Root CA - G3 from the trusted certificates. glibc moves from 2.39 to 2.43; the upstream binary and its MKL runtime are unchanged.

[1.0.2]

- Upstream text-embeddings-inference 1.9.3 to 1.9.4: harrier-oss-v1 model support, and bug fixes for position embeddings, DebertaV2 large-batch handling, and buffer allocation. Upstream also added ARM64, CUDA and ROCm build targets; this package remains the amd64 CPU build, unchanged in that respect.
- Base image cloudron/base 5.0.0 to 5.1.0: the Ubuntu 24.04.4 point release, with its OS security
  updates. Same Ubuntu 24.04 release and glibc 2.39.

[1.0.1]

- Use the official Hugging Face mark as the app icon (was a custom graphic).
- Add `configurePath` `/docs` so the app's "Open" button goes to the interactive API docs (TEI has
  no dashboard of its own; this is the only browsable page).
- Post-install notes now state plainly that there is no web GUI and show how to verify it works
  (a successful embedding is a list of ~384 decimal numbers, which is the expected output).
- No image change: the dockerImage digest is unchanged from 1.0.0 (icon and notes are metadata).

[1.0.0]

- Initial release. Packages Hugging Face Text Embeddings Inference v1.9.3 (CPU build) on
  cloudron/base:5.0.0.
- Multi-stage Dockerfile copies the upstream binary plus its Intel MKL and OpenMP runtime onto the
  Cloudron base; a build-time linkage gate fails the build if a library or glibc symbol is missing.
- Generates a strong API key on first start and injects it through the environment (it never appears
  in the process table). The /embed, /v1/embeddings, /rerank, and /info endpoints require the key;
  /health is open for health checks and /docs is behind Cloudron login.
- OpenAI-compatible /v1/embeddings endpoint, so the app is a drop-in embeddings provider.
- Default model BAAI/bge-small-en-v1.5 (384-dim), overridable with TEI_MODEL_ID; the model cache
  and the key live under /app/data and are covered by Cloudron backup.
- amd64 only (the upstream CPU/MKL image has no arm64 variant).
