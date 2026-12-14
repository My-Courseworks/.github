# My Courseworks

Self-study courses for working engineers on data engineering, data science, neural networks, AI agent systems, retrieval-augmented generation and computer vision. Most are written with technical interviews in mind. Each course is organised into chapters or modules, and each says plainly what has been run, what has been checked against sources, and what has not.

## Courses

| Course | What it covers | Stack |
|---|---|---|
| [**bigquery-revision**](https://github.com/My-Courseworks/bigquery-revision) | 18 chapters of BigQuery SQL, from essentials through joins, window functions, arrays and structs, JSON, scripting, performance and cost, ending with a cheatsheet of gotchas. Includes scripts that seed a scratch dataset and a runner that checks every example against BigQuery. | BigQuery · GoogleSQL · GCP |
| [**pyspark-coursework**](https://github.com/My-Courseworks/pyspark-coursework) | 5 modules of PySpark for data scientists, built around one running example (a churn model over a clickstream), plus a lab that runs the pipeline on up to 500 million events on a laptop and 2 billion on Dataproc Serverless, with per-step metrics for shuffle and skew. | PySpark · Dataproc Serverless · BigQuery · GCP |
| [**Harness-Engineering**](https://github.com/My-Courseworks/Harness-Engineering) | 17 modules on designing the systems around AI agents: model failure modes, context engineering, the instruction layer, memory, tool interfaces and MCP, orchestration, evaluation, reliability, security, guardrails and observability. Every module ends with a design exercise, and the material is grounded in published research and the official ADK docs. | Google ADK · LiteLLM · MCP |
| [**RAG**](https://github.com/My-Courseworks/RAG) | 22 modules on designing, measuring and operating a production retrieval-augmented generation system: parsing and chunking, embeddings, vector databases and ANN indexes, hybrid retrieval, reranking, query transformation, grounding and citations, evaluation, ingestion at scale, fine-tuning retrieval models, GraphRAG and agentic retrieval, multi-tenancy, cost and latency, observability, drift and prompt injection. Built around one fictional company's corpus, with a lab for every module, a capstone, a midterm and a final. | LlamaIndex · LiteLLM · Python |
| [**Neural-Networks**](https://github.com/My-Courseworks/Neural-Networks) | 14 modules from the single-layer perceptron to sequence-to-sequence models with attention, stopping right before Transformers: backpropagation, activations and the vanishing gradient, initialisation and normalisation, optimisers, regularisation, embeddings, RNNs, BPTT, LSTM and GRU. One running example (a courier's sorting hub), every worked number recomputed by a script, and each module laid out for a video playlist. | Python · no framework |

**Coming next: CNN-Computer-Vision.** 21 modules on convolutional networks and intro-to-mid computer vision, from classical vision and backpropagation through residual and efficient networks, transfer learning, detection, segmentation, geometry and motion, metric learning, style transfer and GANs. Its training labs are script projects run on Apple-silicon GPUs, and proof-of-work labs apply them to real-world datasets, most of them Kaggle competitions. It will be published once its verification is complete.

## How the courses are built

- **Organised around questions and decisions.** Every chapter or module answers one question an engineer is asked, such as what happens to unmatched rows or why a job is slow, or ends in one decision an engineer has to make and defend, such as a chunking strategy or an evaluation gate.
- **Failure modes stated plainly.** NULL handling, fan-out from duplicate keys, data skew, agent failure modes and retrieval failures are named where they come up, together with what prevents them.
- **Honest about what was run and checked.** Each repo says what has been executed and what has been verified against documentation or papers:
  - bigquery-revision: every query was run against BigQuery, every result shown is its real output, and each chapter links the GoogleSQL reference pages it was checked against.
  - pyspark-coursework: the lab has been run end to end at every scale it lists. The course text was not re-checked against the Spark docs, and says so.
  - Harness-Engineering: exercises are design exercises on paper, with runnable code examples in two modules. ADK claims were checked against the official ADK docs, and concepts cite published research. The modules are a first draft that has not had a full review pass.
  - RAG: the labs are written to be runnable but were not executed during authoring, so their numbers are marked as illustrative. Claims cite the LlamaIndex docs or the primary literature, and the syllabus records which modules have passed the course's own verification review.
  - Neural-Networks: every worked number is recomputed by a script that passes. Sources were fetched while the modules were written, and some could only be read as abstracts. Three of the 14 modules have passed the course's full verification (a literature survey, a memory-less review and a simplification pass, all on the final text); the other eleven are complete drafts that have not yet had a clean final review round, and the repo's `OPEN-ITEMS.md` lists what is left. The repo is private until that is done.

## Start here

- Preparing for a SQL or analytics interview: start with the [BigQuery cheatsheet and gotchas](https://github.com/My-Courseworks/bigquery-revision/blob/main/chapters/18-cheatsheet-gotchas.md).
- Preparing for a Spark or data-science interview: start with the [PySpark interview talk-track](https://github.com/My-Courseworks/pyspark-coursework/blob/main/modules/05-interview-talk-track/README.md).
- Designing or reviewing an AI agent system: start with the [Harness Engineering syllabus](https://github.com/My-Courseworks/Harness-Engineering/blob/main/syllabus.md), then [M1 · What Is a Harness](https://github.com/My-Courseworks/Harness-Engineering/blob/main/modules/01-what-is-a-harness/README.md).
- Building or reviewing a RAG system: start with the [RAG syllabus](https://github.com/My-Courseworks/RAG/blob/main/syllabus.md), then [M1 · Why RAG Exists](https://github.com/My-Courseworks/RAG/blob/main/modules/01-why-rag-exists/README.md).
- Learning how neural networks work from first principles: start with the [Neural Networks syllabus](https://github.com/My-Courseworks/Neural-Networks/blob/main/syllabus.md), then [M1 · The Perceptron](https://github.com/My-Courseworks/Neural-Networks/blob/main/modules/01-perceptron/README.md).
