# Snowflake AI Observability with TruLens: evaluate a Cortex Search RAG app before production

**Build a RAG app on clinical-trial PDFs with Snowflake Cortex (`PARSE_DOCUMENT`, Cortex Search, `COMPLETE`), then trace and score two versions of it with TruLens and the RAG Triad (context relevance, groundedness, answer relevance) in Snowflake AI Observability.**

![Architecture](arch_diag1.png)

▶️ **Video walkthroughs:**
[Part 1: Production-Ready AI Agent](https://youtu.be/jNx0AeCX_8U) · [Part 2: AI Observability with TruLens](https://youtu.be/Ikz3SwmvPkM)

---

## What this project does

A working AI app isn't automatically production ready. This project follows **Build → Observe → Evaluate → Compare → Improve → Deploy** on a real use case: questions about the RECOVERY clinical trial documents.

1. **Build:** 5 RECOVERY trial PDFs are parsed with `PARSE_DOCUMENT` (layout mode), split into 1,400-character chunks with 200 overlap, tagged by document type and indexed by a Cortex Search service (`snowflake-arctic-embed-l-v2.0`). `mistral-large2` answers from the retrieved chunks.
2. **Evaluate:** a notebook wraps the app with TruLens as two versions of `clinical_study_information_rag`:
   - `baseline_v1`: basic prompt, `top_k = 3`
   - `grounded_v2`: strict grounding and "I don't know" when the documents don't say, `top_k = 4`
3. Both run over a curated question set with ground-truth answers, and the RAG Triad metrics are computed and compared in Snowsight.
4. **Deploy:** a Streamlit in Snowflake app ("Clinical Study Information Assistant") uses the grounded settings.

## Architecture

```mermaid
flowchart TB
    PDF["5 RECOVERY trial PDFs"] --> ST[("DOCUMENT_STAGE")]
    ST -->|PARSE_DOCUMENT layout| PD[("PARSED_DOCUMENTS")]
    PD -->|SPLIT_TEXT_RECURSIVE_CHARACTER<br/>1400 / 200| CH[("DOCUMENT_CHUNKS")]
    CH --> CS{{"Cortex Search<br/>CLINICAL_STUDY_SEARCH_SERVICE"}}
    CSV["Eval_dataset…csv<br/>QUERY + GROUND_TRUTH"] --> EV[("CLINICAL_STUDY_EVAL_DATA")]
    CS --> APP["RAG app<br/>retrieve → mistral-large2"]
    APP --> NB["Notebook + TruLens<br/>baseline_v1 vs grounded_v2"]
    EV --> NB
    NB --> OBS["Snowsight<br/>AI & ML → Evaluations<br/>traces + RAG Triad"]
    APP --> UI["Streamlit app"]
```

## Prerequisites

- A Snowflake account with `ACCOUNTADMIN` in a region where Cortex Search, `PARSE_DOCUMENT`, `mistral-large2` and AI Observability are available (or cross-region inference turned on).
- Snowflake Notebooks on Container Runtime (`.snowflake/settings.json` uses `SYSTEM_COMPUTE_POOL_CPU`, Python 3.12, PyPI access).
- Python packages (installed in the notebook from [`requirements.txt`](01_AI_Observability/requirements.txt)): `snowflake-ml-python`, `snowflake`, `trulens-core`, `trulens-providers-cortex`, `trulens-connectors-snowflake`.

## Setup and run order

```bash
git clone https://github.com/deept-agl/RAG_App_AI_observability.git
```

| # | Step | What happens |
|---|---|---|
| 1 | `00_setup/setup.sql`, **down to the file format** | Creates `CLINICAL_STUDY_AI_DB` (`RAG`, `OBSERVABILITY`), warehouse `CLINICAL_STUDY_AI_WH`, grants `CORTEX_USER` and `CREATE EXTERNAL AGENT`, and creates `DOCUMENT_STAGE`, `EVALUATION_STAGE` and a CSV format. |
| 2 | Snowsight upload | Upload the 5 PDFs from `source files/Clinical_study pdf files/` to `RAG.DOCUMENT_STAGE`, and `source files/Eval_dataset_recovery_clinical_study.csv` to `RAG.EVALUATION_STAGE`. |
| 3 | Rest of `setup.sql` | Parses the PDFs, chunks them, creates the Cortex Search service, and loads the evaluation set. The last two queries show chunks per document type and the number of evaluation questions. |
| 4 | `01_AI_Observability/CLINICAL_STUDY_OBSERVABILITY.ipynb` | Import into Snowflake Notebooks (container runtime) next to `requirements.txt` and run all cells. It builds both app versions, registers them with TruLens, runs the evaluation set as two runs and computes `answer_relevance`, `context_relevance` and `groundedness`. |
| 5 | Snowsight > AI & ML > Evaluations | Open `clinical_study_information_rag`, compare the two runs, and drill into traces (retrieved chunks, prompt, answer, scores). |
| 6 | `STREAMLIT_APP/` | Create a Streamlit app in Snowflake from these files (or `snow streamlit deploy` from that folder using `snowflake.yml`). |

No secrets: everything runs inside your Snowflake session.

## Expected output

- `DOCUMENT_CHUNKS` has chunks for 5 document types: `TRIAL_PROTOCOL`, `DMC_CHARTER`, `PARTICIPANT_INFORMATION`, `FOLLOW_UP_CRF`, `SAE_FORM`.
- A test question like "What four general eligibility conditions must a patient meet?" returns an answer with sources.
- In Evaluations, two runs with RAG Triad scores per question. `grounded_v2` should score higher on groundedness, because it refuses to answer beyond the retrieved text.

## Troubleshooting

| Problem | Fix |
|---|---|
| `PARSED_DOCUMENTS` is empty | The PDFs weren't in the stage when you ran step 3, or the directory table wasn't refreshed. Run `ALTER STAGE CLINICAL_STUDY_AI_DB.RAG.DOCUMENT_STAGE REFRESH;` and re-run. |
| Model or function not available | Enable cross-region inference: `ALTER ACCOUNT SET CORTEX_ENABLED_CROSS_REGION = 'ANY_REGION';` |
| Cortex Complete 403 in the notebook | The notebook already calls `SNOWFLAKE.CORTEX.COMPLETE` through SQL instead of the REST API. Use the notebook as it is. |
| `pip install` fails in the notebook | The notebook needs PyPI access (`PYPI_SHARED_REPOSITORY` in `.snowflake/settings.json`) on Container Runtime. |
| Evaluation runs never finish computing | Metrics are computed by Cortex in the background. Wait a few minutes and refresh the Evaluations page. |

## Cleanup

Run `cleanup_rag_app.sql`. **First replace** `USER$DEEPTIA.PUBLIC.DEEPTIA_SERVICE_1` with your own notebook service name (`SHOW SERVICES;`). It stops the notebook service, suspends the compute pools, and drops the search service, stages, schemas, database and warehouse.

## What you'll learn

- An end-to-end RAG pipeline on Snowflake: `PARSE_DOCUMENT`, chunking, Cortex Search, `COMPLETE`
- Instrumenting an app with TruLens and Snowflake AI Observability
- The RAG Triad and how to read traces
- Comparing app versions with data before you ship

> For learning only. Nothing here is medical advice.
## More from DeeptiBuilds

I build real Snowflake, data engineering and Gen AI projects every week and share the code here.

[![YouTube](https://img.shields.io/badge/YouTube-@DeeptiBuilds-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@DeeptiBuilds)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Deepti%20Agrawal-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/deeptiagrawal29)
[![Medium](https://img.shields.io/badge/Medium-Articles-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@deepti.agl2912)

If this helped, a ⭐ on the repo helps other people find it.
