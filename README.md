<p align="center">
  <img src="./assets/header.svg" alt="Nico Ostermann, Data and Feature Infrastructure Engineer" width="100%" />
</p>

<p align="center">
  <b>I write down what I learn, every day. I built FeatureForge, a feature platform on Flink, Kafka, Redis, Cassandra and Iceberg. v1.1.0 is released.</b><br>
  Open to work in feature infrastructure and ML platforms.
</p>

<p align="center">
  <a href="./til/README.md"><img src="https://img.shields.io/badge/📓_Today_I_Learned-Daily_log-E50914?style=for-the-badge" /></a>
  <a href="https://github.com/oster-dev/featureforge"><img src="https://img.shields.io/badge/🚀_FeatureForge-Main_project-1a1a1a?style=for-the-badge" /></a>
  <a href="https://github.com/oster-dev/featureforge/releases/tag/v1.1.0"><img src="https://img.shields.io/badge/📦_Release-v1.1.0-1a1a1a?style=for-the-badge" /></a>
  <a href="#the-roadmap"><img src="https://img.shields.io/badge/🗺️_Roadmap-8_months-222?style=for-the-badge" /></a>
  <a href="mailto:ostermann.dev@gmail.com"><img src="https://img.shields.io/badge/✉️_Contact-D14836?style=for-the-badge" /></a>
</p>

---

## My daily log

Since April 13, 2026 I write a Today I Learned entry. It's my notebook: what I learned, what I built, what broke. 

**[→ Read the full log](./til/README.md)**

---

## Activity

<p align="center">
  <img src="https://streak-stats.demolab.com?user=oster-dev&theme=dark&hide_border=true&background=0d1117&sideLabels=ffffff&sideNums=ffffff&dates=8b949e&hide_current_streak=true&hide_longest_streak=true&card_width=260&card_height=170" alt="Total contributions" />
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/oster-dev/oster-dev/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/oster-dev/oster-dev/output/github-snake.svg" />
    <img alt="Contribution snake" src="https://raw.githubusercontent.com/oster-dev/oster-dev/output/github-snake.svg" />
  </picture>
</p>

---

## The roadmap

Eight months, April to December 13, 2026. I planned it at the start and track it here. Every month ends with a milestone and a short review. The plan changed a little along the way, and the reviews say where.

| Month | Focus | Milestone | Status |
| :-- | :-- | :-- | :-- |
| 1 · Apr | Python, SQL, Git, Linux | Foundation, two pipeline projects | ✅ [Review](./monthly-updates/month-01.md) |
| 2 · May | AWS CLF-C02, Docker | First AWS certification | ✅ [Review](./monthly-updates/month-02.md) |
| 3 · Jun | AWS DEA-C01, Spark, Scala literacy | Data engineering foundation | ✅ [Review](./monthly-updates/month-03.md) |
| 4 · Jul | Kafka, Airflow, system design | Streaming fundamentals | ✅ [Review](./monthly-updates/month-04.md) |
| 5 · Aug | AWS SAA-C03, FeatureForge launch | FeatureForge v0.1.0 | ✅ [Review](./monthly-updates/month-05.md) |
| 6 · Sep | MLflow, Metaflow, open source | Lifecycle lab, merged MLflow PR | ✅ [Review](./monthly-updates/month-06.md) |
| 7 · Oct | FeatureForge streaming | Generic spec-driven Flink job, recovery tests | ✅ [Review](./monthly-updates/month-07.md) |
| 8 · Nov/Dec | FeatureForge spec platform, ML workflow, release | FeatureForge v1.0.0 released on December 13 | ✅ [Review](./monthly-updates/month-08.md) |

**Next:** fine work on FeatureForge and the applications. The release notes and [`STATUS.md`](https://github.com/oster-dev/featureforge/blob/main/STATUS.md) list what FeatureForge proves and what it does not.

---

## FeatureForge

**[FeatureForge](https://github.com/oster-dev/featureforge)** is my main project. You describe a feature in a YAML file. The platform computes it from a Kafka stream with Flink, writes it to Redis or Cassandra, serves it through a service that returns a status for every value, and builds point-in-time training data from an Iceberg history. It runs on my laptop with Docker Compose and synthetic data, so it's a local build and not a production system.

Version 1.0.0 was released on December 13, 2026. Version [1.1.0](https://github.com/oster-dev/featureforge/releases/tag/v1.1.0) followed on December 29 and added embeddings.

<p align="center">
  <img src="./assets/pipeline.svg" alt="FeatureForge data flow: a YAML spec drives a generic Flink job. Kafka events pass a validation job, the Flink job and a materializer into Redis or Cassandra, and a feature service reads them. Iceberg tables hold the event facts and the publication history, and a Spark dataset builder writes training datasets." width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Redis-4,000_req%2Fs_at_p99_5.1_to_7.3_ms-1a1a1a?style=flat-square" />
  <img src="https://img.shields.io/badge/Cassandra-1,500_req%2Fs_at_p99_14.2_to_14.8_ms-1a1a1a?style=flat-square" />
  <img src="https://img.shields.io/badge/CI-GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" />
  <img src="https://img.shields.io/badge/runs_on-Docker_Compose-2496ED?style=flat-square&logo=docker&logoColor=white" />
</p>

The latency numbers are local measurements: one laptop, one service process, Redis and Cassandra in Docker. They are not production numbers.

Here is what works today, and which test or document proves it:

| What works | Proof |
| :-- | :-- |
| One generic Flink job runs features from YAML specs, no code per feature | [`STATUS.md`](https://github.com/oster-dev/featureforge/blob/main/STATUS.md) |
| A feature keyed by content instead of user, from a spec alone, matching hand-calculated windows | `test_generic_job_content_play_count.py` |
| Event time, late events, dedupe, replays, conflicting events | `tests/integration/` |
| Savepoint resume and recovery after a TaskManager crash | `test_generic_job_recovery.py`, `test_generic_job_checkpoint_recovery.py` |
| Redis writes that stay correct under concurrency | `test_streaming_redis_online_store*.py` |
| Redis and Cassandra behind one store contract, and the same spec runs on both by changing one setting | `test_online_store_contract.py`, `test_cassandra_end_to_end.py` |
| A serving service with a status per value (`ok`, `missing`, `stale`, `backend_error`), never a silent zero, that survives a stopped or slow Redis | `test_feature_service_redis.py`, `test_feature_service_faults.py` |
| Training datasets in two explicit modes (event time and published as of) from an Iceberg history, with a pinned snapshot | `test_training_dataset_published.py`, `test_event_writer_kafka.py` |
| Measured latency and the saturation point on one laptop | [`docs/benchmarks.md`](https://github.com/oster-dev/featureforge/blob/main/docs/benchmarks.md) |
| `validate-spec` and `test-spec` with clear exit codes, no Docker needed | `test_cli_validate_spec.py`, `test_cli_test_spec.py` |
| Every aggregation of the spec language (count, sum, avg, min, max, ratio, `last_k`, `approx_distinct`) in Flink and Spark, and composite entity keys on the streaming path | [`STATUS.md`](https://github.com/oster-dev/featureforge/blob/main/STATUS.md), ADR-017, ADR-022 |
| 25 alert rules with runbooks, and recovery and overload drills with a report each (JobManager loss, TaskManager loss, Kafka outage, Redis and Cassandra stopped, overload) | [`docs/drills/`](https://github.com/oster-dev/featureforge/tree/main/docs/drills) |
| An ML workflow from a training dataset to a registered model, with MLflow tracking and the lineage of the dataset | ADR-018, `tests/integration/test_ml_staging.py` |
| The Spark history join and backfill measured up to 50 million rows. A reformulated join takes 9.6 s instead of 36.5 s at 1,000 versions per entity (it is slower at 20) | [`docs/benchmarks-history-join.md`](https://github.com/oster-dev/featureforge/blob/main/docs/benchmarks-history-join.md) |
| Embeddings from spec to serving, on Redis or Cassandra, with a status per vector | [`docs/benchmarks-embeddings.md`](https://github.com/oster-dev/featureforge/blob/main/docs/benchmarks-embeddings.md) |
| Exact similarity search on Redis, with an alert, a runbook and an overload drill | [`docs/drills/`](https://github.com/oster-dev/featureforge/tree/main/docs/drills) |

**What it does not claim:** it runs locally on synthetic data, so I have no production numbers. The CLI path of `backfill-spec` is not measured at scale, Cassandra and `published_as_of` support one entity key, similarity search and the embedding materializer work with Redis only, and the Kafka sinks are at-least-once, so I don't claim exactly-once. One known gap: an empty window publishes no record, so serving keeps the last value until `online.ttl` expires, while event-time training computes 0, or null for a ratio.

<details>
<summary><b>Full architecture diagram</b></summary>

<br>

```mermaid
flowchart LR
  S[YAML feature spec] --> V[validate-spec · test-spec]
  S --> J[Generic Flink job]
  S --> BF[Spark backfill]
  E[Kafka events] --> J
  E --> W[Event writer]
  J --> F[Kafka feature topic]
  F --> M[Materializer]
  M --> R[(Redis)]
  M --> C[(Cassandra)]
  M --> H[(Iceberg history)]
  W --> EF[(Iceberg event facts)]
  R --> SV[Feature service]
  C --> SV
  H --> D[Spark dataset builder]
  EF --> D
  D --> T[Training dataset · Parquet + manifest]
  T --> ML[Metaflow flow · train · gate]
  ML --> RG[(MLflow registry)]
```

</details>

### What is covered today

The state of each area follows [`STATUS.md`](https://github.com/oster-dev/featureforge/blob/main/STATUS.md).

| What | State | Note |
| :-- | :-- | :-- |
| Streaming core (Kafka, Flink, Redis) | ✅ Delivered | One generic job, event time, late corrections, replay, dedupe |
| Recovery | ✅ Delivered | Eleven recovery drills with a report each, including the loss of the JobManager; after that loss the job is submitted again by hand |
| Online stores and feature serving | ✅ Delivered | Redis and Cassandra behind one contract, measured on one laptop, one process |
| Spec catalog | ✅ Delivered | Read-only catalog over feature and label specs (ADR-023) |
| Declarative specs and generic job | 🔶 Delivered, open items | Every aggregation of the spec language; composite keys on Flink and Redis, not on Cassandra |
| History, labels and training datasets | 🔶 Delivered, open items | Two modes, pinned snapshots, table maintenance; composite keys in `published_as_of` are open |
| Embeddings | 🔶 Delivered, open items | Spec, Redis and Cassandra serving, history, materializer; similarity search on Redis only |
| Operations | 🔶 Delivered, open items | 25 alert rules with runbooks, Alertmanager to a webhook sink and an optional Slack channel, a 48 h soak of the whole stack; evidence from one laptop only |
| ML workflow | 🔶 Delivered, open items | Metaflow and MLflow on a local staging stack, simulated events; promotion, rollback and AWS are open |

---

## Tools I use

<p align="center">
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white" />
<img src="https://img.shields.io/badge/Flink-E6526F?style=for-the-badge&logo=apacheflink&logoColor=white" />
<img src="https://img.shields.io/badge/Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white" />
<img src="https://img.shields.io/badge/Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white" />
<img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" />
<img src="https://img.shields.io/badge/Cassandra-1287B1?style=for-the-badge&logo=apachecassandra&logoColor=white" />
<img src="https://img.shields.io/badge/Iceberg-4A90D9?style=for-the-badge" />
<img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
<img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white" />
<img src="https://img.shields.io/badge/Feast-FF6B35?style=for-the-badge" />
<img src="https://img.shields.io/badge/Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white" />
<img src="https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge" />
<img src="https://img.shields.io/badge/Metaflow-FF8C00?style=for-the-badge" />
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
<img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white" />
<img src="https://img.shields.io/badge/Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" />
</p>

---

## Other projects

| Project | What it is |
| :-- | :-- |
| **[MLflow Model Lifecycle Lab](https://github.com/oster-dev/mlflow-model-lifecycle-lab)** | MLflow tracking and registry, Metaflow, a tested quality gate, CI |
| **[Kafka + Airflow + PostgreSQL](https://github.com/oster-dev/projects/tree/main/event-stream-pipeline)** | An event-stream pipeline with orchestration |
| **[PySpark Retail ETL](https://github.com/oster-dev/projects/tree/main/Retaildata%20PYSparkETL)** | A retail data ETL with PySpark |
| **[Jikan Feature Pipeline](https://github.com/oster-dev/projects/tree/main/jikan-feature-pipeline-dockerized)** | My first public project: API data in, validated features out |

---

## Certifications and open source

| | Status |
| :-- | :-- |
| AWS Cloud Practitioner · CLF-C02 | ✅ [Passed](https://www.credly.com/badges/2c2b32e6-4bc9-4e60-ad56-3cf7bc2775bd/public_url) |
| AWS Data Engineer Associate · DEA-C01 | ✅ [Passed](https://www.credly.com/badges/76633228-8b19-4fb6-81bd-ebea0e96f087/public_url) |
| AWS Solutions Architect Associate · SAA-C03 | ✅ [Passed](https://www.credly.com/badges/323635b9-4840-4a90-8900-a2a86b8082c1/public_url) |
| AWS ML Engineer Associate · MLA-C02 | ⏸️ I didn't pass the beta exam. I'll retake it when the official exam is out |
| MLflow documentation fix | ✅ Merged: [#26287](https://github.com/mlflow/mlflow/pull/26287) |

---

## About me

I'm Nico, from Cologne. I started programming in March 2026 with a Python bootcamp and decided to aim at ML platform and feature infrastructure work. Since then I work on it every day: learn, build, write it down.

I like systems where the hard part is getting things right, like late events, duplicates and what happens after a crash. I like proving that with a test. I'm looking for a role where I can do this for real.

📍 Cologne, Germany · 🌍 Open to remote work
📬 [ostermann.dev@gmail.com](mailto:ostermann.dev@gmail.com) · 💼 [LinkedIn](https://www.linkedin.com/in/nico-ostermann-606a6b402)

<p align="center">
  <img src="./assets/footer.svg" alt="Built in public since April 2026" width="100%" />
</p>
