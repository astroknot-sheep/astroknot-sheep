**Dhriman Deka** &nbsp; / &nbsp; [pull requests](https://github.com/pulls?q=is%3Apr+author%3Aastroknot-sheep) · [repositories](https://github.com/astroknot-sheep?tab=repositories) · [say hello](https://github.com/astroknot-sheep/astroknot-sheep/discussions)

I studied economics at IISER Bhopal. Now I work on ML infrastructure. Here’s a bug I worked on in Haystack.

[![The eleventh neighbour. A FAISS query asks for one result. The ten nearest documents fail the filter, and the eleventh is the only match.](./neighbour.svg)](https://github.com/deepset-ai/haystack-core-integrations/pull/4323)

`filter_documents()` found the document. Add a vector search with the same filter and you could get `[]`.

Ask for one result and the FAISS store would fetch ten neighbours, apply the filter and stop. My regression test put the only match **last**. I tried doubling the search window on each retry. During review, we settled on one retry over the full index if the first pass came up short. [Read the patch and review →](https://github.com/deepset-ai/haystack-core-integrations/pull/4323)

### Other bugs I’ve worked on

- [Can you close a Python generator without logging an error?](https://github.com/pydantic/logfire/pull/2785) · Pydantic Logfire
- [How should a gateway report a response blocked by Gemini?](https://github.com/mlflow/mlflow/pull/27018) · MLflow
- [Which lines did this chunk of Python come from?](https://github.com/deepset-ai/haystack/pull/13437) · Haystack

I also play guitar and [teach a Double DQN agent to play Ludo](https://github.com/astroknot-sheep/Reinforcement_Learning_DQN_for_Ludo). My economics degree still turns up in [experiments with financial time series](https://github.com/astroknot-sheep/finance_transformer).

<details>
<summary>Open source activity and merge history</summary>

Public pull requests to repositories I don’t own. Updated by [GitHub Actions](https://github.com/astroknot-sheep/astroknot-sheep/actions).

![Monthly pull requests opened and merged](./assets/field-pulse.svg)

### Merged pull requests

<!-- MERGED_HISTORY_START -->
| Merged at (UTC) | PR | Repository | Time to merge |
|:--|:--|:--|--:|
| 30 Dec 2026, 18:13 UTC | [fix(faiss): read metadata fields named like Document attributes from meta](https://github.com/deepset-ai/haystack-core-integrations/pull/4582) | deepset-ai/haystack-core-integrations | 2.5 days |
| 23 Dec 2026, 21:06 UTC | [fix(html): keep colspan and rowspan of merged cells in text_as_html](https://github.com/Unstructured-IO/unstructured/pull/4658) | Unstructured-IO/unstructured | 50.6 days |
| 18 Dec 2026, 16:13 UTC | [fix(weaviate): return all unique values in metadata methods](https://github.com/deepset-ai/haystack-core-integrations/pull/4498) | deepset-ai/haystack-core-integrations | 1.0 days |
| 18 Dec 2026, 03:13 UTC | [Add partitioned parameter to del_cookie()](https://github.com/aio-libs/aiohttp/pull/14097) | aio-libs/aiohttp | 57.1 days |
| 17 Dec 2026, 14:11 UTC | [fix(weaviate): ask for a vector index when creating a collection without vector settings](https://github.com/deepset-ai/haystack-core-integrations/pull/4471) | deepset-ai/haystack-core-integrations | 1.9 days |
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
| 2026-12-30 | [fix(aws-pricing-mcp-server): include AWS Pricing API prices in cost reports](https://github.com/awslabs/mcp/pull/5456) | awslabs/mcp | open |
| 2026-12-28 | [fix(faiss): read metadata fields named like Document attributes from meta](https://github.com/deepset-ai/haystack-core-integrations/pull/4582) | deepset-ai/haystack-core-integrations | merged |
| 2026-12-17 | [fix(weaviate): return all unique values in metadata methods](https://github.com/deepset-ai/haystack-core-integrations/pull/4498) | deepset-ai/haystack-core-integrations | merged |
| 2026-12-15 | [fix(weaviate): ask for a vector index when creating a collection without vector settings](https://github.com/deepset-ai/haystack-core-integrations/pull/4471) | deepset-ai/haystack-core-integrations | merged |
| 2026-12-11 | [fix(chroma): support list metadata in unique value methods](https://github.com/deepset-ai/haystack-core-integrations/pull/4442) | deepset-ai/haystack-core-integrations | merged |
| 2026-12-09 | [fix(faiss): support list and dict metadata in unique value methods](https://github.com/deepset-ai/haystack-core-integrations/pull/4424) | deepset-ai/haystack-core-integrations | merged |
| 2026-11-27 | [fix: Qdrant - match no documents for an empty `in` filter](https://github.com/deepset-ai/haystack-core-integrations/pull/4346) | deepset-ai/haystack-core-integrations | merged |
<!-- LIVE_PRS_END -->

</details>
