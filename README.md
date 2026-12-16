# Dhriman Deka

I’m a software engineer working on machine learning systems. I contribute to Python libraries for retrieval, model serving, and observability. I studied economics at IISER Bhopal.

## Selected open source contributions

| Project | Merged change |
| :--- | :--- |
| **Haystack** | [Fixed a FAISS retrieval bug](https://github.com/deepset-ai/haystack-core-integrations/pull/4323) that could hide valid matches when metadata filters removed the first results. |
| **MLflow** | [Mapped Gemini safety blocks](https://github.com/mlflow/mlflow/pull/27018) to the gateway’s `content_filter` finish reason so clients can identify filtered responses. |
| **Pydantic Logfire** | [Corrected tracing for Python generators](https://github.com/pydantic/logfire/pull/2785) so closing a generator early no longer records an application error. |
| **Qdrant** | [Aligned the gRPC client’s default tokenizer](https://github.com/qdrant/qdrant-client/pull/1617) with the expected `word` default for text indexes. |

[All merged pull requests ↗](https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Aastroknot-sheep)

## Experiments

- **[Learning to play Ludo](https://github.com/astroknot-sheep/Reinforcement_Learning_DQN_for_Ludo)** — Training a Double DQN agent with prioritized experience replay.
- **[Transformers for financial time series](https://github.com/astroknot-sheep/finance_transformer)** — Adapting the Transformer architecture to continuous financial data.

<details>
<summary>Open source activity and merge history</summary>

Public pull requests to repositories I don’t own. Updated by [GitHub Actions](https://github.com/astroknot-sheep/astroknot-sheep/actions).

![Monthly pull requests opened and merged](./assets/field-pulse.svg)

### Merged pull requests

<!-- MERGED_HISTORY_START -->
| Merged at (UTC) | PR | Repository | Time to merge |
|:--|:--|:--|--:|
| 15 Dec 2026, 14:59 UTC | [fix(chroma): support list metadata in unique value methods](https://github.com/deepset-ai/haystack-core-integrations/pull/4442) | deepset-ai/haystack-core-integrations | 4.0 days |
| 10 Dec 2026, 16:57 UTC | [fix(faiss): support list and dict metadata in unique value methods](https://github.com/deepset-ai/haystack-core-integrations/pull/4424) | deepset-ai/haystack-core-integrations | 1.1 days |
| 08 Dec 2026, 17:33 UTC | [fix: Qdrant - match no documents for an empty `in` filter](https://github.com/deepset-ai/haystack-core-integrations/pull/4346) | deepset-ai/haystack-core-integrations | 11.1 days |
| 27 Nov 2026, 13:41 UTC | [fix(faiss): keep searching when filters drop the first candidates](https://github.com/deepset-ai/haystack-core-integrations/pull/4323) | deepset-ai/haystack-core-integrations | 3.2 days |
| 24 Nov 2026, 08:30 UTC | [fix(sqlalchemy): keep colons in SQL string literals literal](https://github.com/deepset-ai/haystack-core-integrations/pull/4279) | deepset-ai/haystack-core-integrations | 7.7 days |
| 16 Nov 2026, 12:35 UTC | [fix: convert common Python types in Agent tool results to JSON](https://github.com/deepset-ai/haystack/pull/13728) | deepset-ai/haystack | 3.5 days |
| 16 Nov 2026, 10:03 UTC | [Report the reducer in unified TS.MRANGE/MREVRANGE metadata on RESP2 with GROUPBY](https://github.com/redis/redis-py/pull/4634) | redis/redis-py | 3.6 days |
| 13 Nov 2026, 07:44 UTC | [fix(pgvector): cast numeric meta filters to numeric instead of integer/real](https://github.com/deepset-ai/haystack-core-integrations/pull/4149) | deepset-ai/haystack-core-integrations | 22.4 days |
| 13 Nov 2026, 05:37 UTC | [fix(docx): close an open list before a table that follows it](https://github.com/docling-project/docling/pull/5309) | docling-project/docling | 1.2 days |
| 12 Nov 2026, 10:19 UTC | [Don't record GeneratorExit as an error when a generator is closed early](https://github.com/pydantic/logfire/pull/2785) | pydantic/logfire | 18.8 hours |
| 12 Nov 2026, 07:55 UTC | [fix: report per-piece line ranges for PythonCodeSplitter secondary splits](https://github.com/deepset-ai/haystack/pull/13437) | deepset-ai/haystack | 17.2 days |
| 26 Oct 2026, 09:33 UTC | [\[examples\] Fix SentenceTransformerTrainingArguments import in paraphrase and multi-task examples](https://github.com/huggingface/sentence-transformers/pull/4246) | huggingface/sentence-transformers | 4.6 days |
| 24 Oct 2026, 04:15 UTC | [Map Gemini safety blocks to `content_filter` in the gateway](https://github.com/mlflow/mlflow/pull/27018) | mlflow/mlflow | 1.6 days |
| 22 Oct 2026, 06:44 UTC | [fix: default the text index tokenizer to word in grpc create_payload_index](https://github.com/qdrant/qdrant-client/pull/1617) | qdrant/qdrant-client | 8.4 hours |
<!-- MERGED_HISTORY_END -->

### Recent pull requests

<!-- LIVE_PRS_START -->
| Opened | Pull request | Repo | Status |
|:--|:--|:--|:--|
| 2026-12-15 | [fix(weaviate): ask for a vector index when creating a collection without vector settings](https://github.com/deepset-ai/haystack-core-integrations/pull/4471) | deepset-ai/haystack-core-integrations | open |
| 2026-12-11 | [fix(chroma): support list metadata in unique value methods](https://github.com/deepset-ai/haystack-core-integrations/pull/4442) | deepset-ai/haystack-core-integrations | merged |
| 2026-12-09 | [fix(faiss): support list and dict metadata in unique value methods](https://github.com/deepset-ai/haystack-core-integrations/pull/4424) | deepset-ai/haystack-core-integrations | merged |
| 2026-11-27 | [fix: Qdrant - match no documents for an empty `in` filter](https://github.com/deepset-ai/haystack-core-integrations/pull/4346) | deepset-ai/haystack-core-integrations | merged |
| 2026-11-25 | [fix: keep the text of tables nested in DOCX table cells](https://github.com/deepset-ai/haystack/pull/13906) | deepset-ai/haystack | closed |
| 2026-11-24 | [fix(faiss): keep searching when filters drop the first candidates](https://github.com/deepset-ai/haystack-core-integrations/pull/4323) | deepset-ai/haystack-core-integrations | merged |
| 2026-11-16 | [fix(sqlalchemy): keep colons in SQL string literals literal](https://github.com/deepset-ai/haystack-core-integrations/pull/4279) | deepset-ai/haystack-core-integrations | merged |
<!-- LIVE_PRS_END -->

</details>
