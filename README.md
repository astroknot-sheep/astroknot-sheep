<!-- hi, thanks for looking around. -->

<p align="center">
  <img src="./assets/field-hero.svg" alt="Astroknot sheep, a hand-drawn orbital illustration and live upstream pull request numbers" width="100%">
</p>

hi, i'm dhriman.

i studied economics at IISER Bhopal and ended up working on machine learning systems. lately i've spent a lot of time in other people's repositories. i like finding out why something broke, fixing it, and seeing whether the fix survives review.

and yes, the sheep in [@astroknot-sheep](https://github.com/astroknot-sheep) was deliberate. 🐑

**[pull requests](https://github.com/pulls?q=is%3Apr+author%3Aastroknot-sheep)** · **[my repositories](https://github.com/astroknot-sheep?tab=repositories)** · **[discussions](https://github.com/astroknot-sheep/astroknot-sheep/discussions)**

---

## some fixes that made it upstream

these are the kind of contributions i enjoy: specific bugs, readable changes, and a review thread where someone makes the code better.

- **[MLflow](https://github.com/mlflow/mlflow/pull/27018)** — Gemini safety blocks weren't being reported as content-filter events. fixed how the gateway handles them.
- **[Qdrant Client](https://github.com/qdrant/qdrant-client/pull/1617)** — the default tokenizer for a gRPC text index wasn't matching the expected `word` default.
- **[Haystack](https://github.com/deepset-ai/haystack/pull/13437)** — corrected line ranges when `PythonCodeSplitter` makes secondary splits.
- **[Logfire](https://github.com/pydantic/logfire/pull/2785)** — closing a generator early shouldn't look like an application error.
- **[Sentence Transformers](https://github.com/huggingface/sentence-transformers/pull/4246)** — fixed a broken training-arguments import in the examples.

there are more. the actual code and discussions are linked, so you don't have to take my word for any of it.

## pull requests, over time

<img src="./assets/field-pulse.svg" alt="A chart showing public upstream PRs opened and merged each month" width="100%">

<details open>
<summary><strong>where i've contributed — by repository</strong></summary>

<img src="./assets/field-atlas.svg" alt="Repositories sorted by the number of PRs I've opened" width="100%">

</details>

<img src="./assets/field-trail.svg" alt="Days I opened PRs during the past year" width="100%">

<sub>the numbers above count public PRs to repositories i don't own. PRs to my own repos aren't mixed in. data comes from GitHub and refreshes daily; this heatmap is about PRs, not commits.</sub>

### merged PRs — with dates and times

this is the complete upstream merge history, newest first. the timestamps come from GitHub's actual merge events, not the date the PR was closed.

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

### recent PRs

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

[all pull requests](https://github.com/pulls?q=is%3Apr+author%3Aastroknot-sheep) · [merged upstream](https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Aastroknot-sheep) · [still open](https://github.com/pulls?q=is%3Apr+is%3Aopen+author%3Aastroknot-sheep)

---

## things i'm making

**[KONARQ_MATRI](https://github.com/astroknot-sheep/KONARQ_MATRI)**  
a mental-health support project. i'm thinking about privacy, referrals, and where software should step aside for a human.

**[finance_transformer](https://github.com/astroknot-sheep/finance_transformer)**  
trying transformer models on financial time series. mostly a lesson in how convincing noise can look.

**[DQN for Ludo](https://github.com/astroknot-sheep/Reinforcement_Learning_DQN_for_Ludo)**  
double DQN, prioritized experience replay, and a game that makes the experiments less abstract.

<details>
<summary>older experiments and side projects</summary>

- [TWS_WriterAgent](https://github.com/astroknot-sheep/TWS_WriterAgent) — experimenting with agents.
- [ML_project_final](https://github.com/astroknot-sheep/ML_project_final) — an earlier machine learning project.
- [mlproject](https://github.com/astroknot-sheep/mlproject) — an old sandbox.
- [data-gravity-portfolio](https://github.com/astroknot-sheep/data-gravity-portfolio) — another work in progress.

</details>

## the usual tools

Python, PyTorch, TypeScript, Git, Docker, Jupyter. depends what i'm breaking that week.

## say hello

have a question about a PR? spotted a mistake? working on something similar?

you can [open a discussion](https://github.com/astroknot-sheep/astroknot-sheep/discussions). i don't mind questions, including beginner ones.

<sub>this profile's graphs are generated in-repo with Python and GitHub Actions. [source code](./scripts/generate_pr_dashboard.py).</sub>
