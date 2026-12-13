## Month 8 Review — November/December 2026

### FeatureForge 1.0.0 · Spec Platform · Serving · Operations · ML Workflow · Release

---

**Month 8 is complete, and with it the roadmap.**

The roadmap for Month 8 looked like this:

```text
Project 3: an end-to-end ML workflow (Metaflow, MLflow, AWS, real data)
→ experiment tracking, model registry, reproducibility, artifacts
→ pipeline stages with clear handovers, a deployment demo (staging is enough)
→ applications to Netflix and three to five more companies
→ portfolio ready, all repos clean and documented, interview story polished
```

The work ran past the end of November. The release came on December 13, so this review covers November and the first half of December. Project 3 did not become a repository of its own: the ML workflow is the last work package of FeatureForge. The platform is released as **v1.0.0**, with its limits written next to the results. The AWS exam is still open, and the applications are the next step, not a result of this month.

---

**Roadmap Goals vs. Reality**

| Goal | Status | Note |
|---|---|---|
| Project 3: end-to-end ML workflow | ✅ Done, in a different shape | Built as the last work package of FeatureForge (ADR-018): a training dataset goes through a Metaflow flow (`TrainFromDatasetFlow`) with tracking in MLflow and a registered model on a local staging stack |
| Experiment tracking and model registry | ✅ Done | Tests check that a run is tracked with the lineage of its dataset and that the model is registered behind the server with a `candidate` alias |
| Reproducibility and artifacts | ✅ Done | A training dataset pins an Iceberg snapshot and records it in its manifest. A dataset is rebuilt at the recorded snapshot, even after the table grew |
| Deployment demo on AWS (staging is enough) | ⚠️ Local staging only | The staging stack runs with Docker Compose and an S3-compatible bucket. No AWS deployment is claimed |
| Real data (Kaggle or HuggingFace) | ⚠️ Replaced | FeatureForge runs on deterministic synthetic data. No real dataset is used, and the release notes say so |
| Portfolio ready, repos clean and documented | ✅ for FeatureForge | README, STATUS, CHANGELOG, ADRs up to ADR-023, release notes, tag `v1.0.0`, and the quickstart checked from a fresh clone of the tag |
| AWS MLA certification | ❌ Not achieved | The retake waits for the official MLA-C02 release, see below |
| Interview story polished and rehearsed | Upcoming |
| Applications to companies | Upcoming | 

---

**The Work Packages of the Readiness Plan**

Month 7 set one rule: no claim without proof. Here is every package of the plan with its proof.

| Package | Status | Proof |
|---|---|---|
| Declarative spec platform | ✅ Done | One generic Flink job for all streaming features, a spec-driven store and materializer, and the operators count, sum, avg, min, max, ratio, `last_k` and `approx_distinct`. Composite entity keys on the streaming path (ADR-022) |
| Iceberg datasets | ✅ Done | Event fact store with an idempotent writer, label specs, training datasets in two modes (`event_time` and `published_as_of`), compaction, expiry and tags (ADR-010 to ADR-015, ADR-020) |
| Cassandra as a second online store | ✅ Done, with limits | Redis and Cassandra behind one store contract (ADR-013). Cassandra runs as one local node and supports one entity key |
| Serving service with a load test | ✅ Done | A feature service that answers `ok`, `missing`, `stale` or `backend_error` for every entry (ADR-016). Measured on one laptop, see below |
| Operations | ✅ Done | Alert rules with 17 runbooks, an Alertmanager with a webhook sink, `promtool` checks in CI, and recovery drills with a report each |
| Catalog | ✅ Done | A read-only catalog over the feature specs and the label specs (ADR-023) |
| Notebook | ✅ Done | A tour notebook with its own test |
| Performance work | ✅ Done | Benchmarks for the event append, the Flink CPU profile, window overlap, window update cost, publish latency, the serving CPU profile, the training loaders and the Spark history join |
| End-to-end ML workflow | ✅ Done | See the first table |

---

**Plan Changes in Month 8**

| What was planned | What happened |
|---|---|
| Project 3 as a repository of its own, with real data from Kaggle or HuggingFace | Project 3 is the last package of FeatureForge. The workflow runs on the platform's own training datasets |
| A deployment demo on AWS | A local staging stack with an S3-compatible bucket. The AWS production profile stays a design |
| Applications in November | The release is public only since December 13. The applications start with the release as the evidence |

The trade-off is the same as in Month 7. One platform is more to run and to explain than three small repositories, and it proves more: the same specs, the same contracts and the same tests carry the offline, online and ML path.

---

**Project That Proves Month 8**

**[FeatureForge 1.0.0](https://github.com/oster-dev/featureforge/releases/tag/v1.0.0)**  
*A complete local reference implementation of a feature platform for offline training data and online serving. Tag `v1.0.0` on `76b27cf`, 11/11 checks green.*

The flow:

```text
Kafka events
→ one generic Flink job from a YAML spec
→ Redis or Cassandra behind one store contract
→ feature service (ok, missing, stale, backend_error)

events → Iceberg event fact store → training dataset (event_time or published_as_of)
→ Metaflow flow → MLflow tracking and registry → registered model
```

What the release brings, measured on one laptop (Apple M4 Pro, 14 CPUs, 24 GiB, synthetic data):

| Measurement | Result |
|---|---|
| Serving on Redis | 4,000 requests per second with p99 of 5.1 to 7.3 ms, saturates at 4,600 to 4,900 |
| Serving on Cassandra, one node | 1,500 requests per second with p99 of 14.2 to 14.8 ms, saturates at about 2,100 |
| Flink job parallelism | 1.60 times the throughput at parallelism 2, 2.56 times at parallelism 4 |
| Event append | 0.14 s at 30 files, 0.40 s at 100, 1.18 s at 300. Compaction brings 300 files from 1.19 s to 0.20 s |
| Spark history join | 11.0 s at 50 million versions (single run) |
| Spark backfill | 23.8 s at 50 million events (single run) |

The checks behind it: 1793 unit tests, Ruff clean on 388 files, 11 CI jobs, a quickstart that a fresh clone of the tag runs with `make quickstart`, and a pull request history that reached #266.

The limits are part of the release. The CLI path of `backfill-spec` is not measured at scale, Cassandra and `published_as_of` support one entity key, and the query plan of the history join was not examined. Every other limit is in `STATUS.md`.

---

**The Last Days Before the Release**

- **December 11:** a catalog over the specs (ADR-023), an Alertmanager with a webhook sink, the serving CPU profile, and the Spark history join measured up to 50 million rows.
- **December 12:** eleven Dependabot PRs triaged, eight merged and three closed with a reason. A gap found: Dependabot changes `docker-compose.yml`, but the same Toxiproxy and Grafana versions also stood in the CI file and in three documents. One PR (#265) fixed all places together.
- **December 13:** v1.0.0. All places with `0.1.0` were found with `grep` and decided one by one. `STATUS.md` still said "one entity key" in two rows after ADR-022 and was corrected. The release notes were compared with the README and the CI file before the release.

---

**What I Understood About Shipping**

```text
Write the decision before the code.
Put every count in the docs under a test.
Measure the ladder, never extrapolate from a smoke test.
Say what a number contains and what it does not.
Check every claim of a release against its source.
Name the limits in the release, not after it.
```

A green check tests only what changed. A Dependabot PR for the Compose file never tested the CI file. A status document ages on its own, and a release is a list of places that all have to agree. A tag is cheap to delete and public once pushed.

---

**AWS MLA-C02: Still Open**

The Month 7 review ended with the exam lost and the retake planned for the official MLA-C02 release. That has not changed in this review: there is no MLA certificate. [CONFIRM: any update since November 25]

I keep the three certificates I have: CLF-C02, DEA-C01 and SAA-C03. The ML platform proof does not sit in a certificate. It sits in FeatureForge and in the release notes with their numbers.

---

**Personal Context**

Month 8 asked for the opposite of Month 7. In Month 7 I had to change a plan that was wrong. In Month 8 I had to finish, and to write the limits down instead of hiding them behind a version number.

The roadmap ended today, on December 13. I drove back from Geesbrug to Cologne and use the evening to think about the coming days. The first real contact with programming was in mid-March 2026, and the Python bootcamp started on March 21. Eight months later there is a released platform with tests, measurements and a status page that lists what is not proven.

The goal behind the roadmap is not reached: a job as a Data and Feature Infrastructure / ML Platform Engineer. I am close, and I will get there.

---

**What Starts Next**

- Fine work on FeatureForge: the 21 old remote branches, the open gaps in `STATUS.md`, and nothing new that would change the meaning of 1.0.0.
- Applications, with the repository, its status page and the v1.0.0 release as the evidence. 
- The daily log continues.

---

Month 8 is closed. The roadmap is closed.

The strongest outcome is not a version number. It is that the whole path exists, from an event to a registered model, that it runs from a fresh clone, and that I know where it is proven and where it is not.
