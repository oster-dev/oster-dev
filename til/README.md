# Today I Learned! Daily Log

A running log of things learned on the journey to becoming an
ML Platform | Data and Feature Infrastructure Engineer.

TIL Started: April 13, 2026

---

## November 30, 2026

**FeatureForge | ADR-018: From a Dataset to a Registered Model, Then to a Staging Stack**

Yesterday ended with ADR-017. Today started the last item of the roadmap that STATUS had listed under "Later": the end-to-end ML workflow with Metaflow, MLflow, a registry and a rollback path. I wrote it in three layers: the time split, training and evaluation first (#159), then a Metaflow flow that trains from a dataset and registers the model in MLflow (#160), and last a staging stack that runs the same flow against S3 storage, PostgreSQL and an MLflow server (#161). Three PRs merged, each one green on its own.

**Commits Merged**

| PR | Commit | Message |
|---|---|---|
| #159 | `12ad4c8` | feat(ml): add the time split, training and evaluation of an ML workflow (ADR-018) |
| #160 | `a0d1675` | feat(ml): train from a dataset in a Metaflow flow and register the model in MLflow (ADR-018) |
| #161 | `3893a6a` | feat(ml): add a staging stack with S3 storage, PostgreSQL and an MLflow server (ADR-018) |

**Feature | The ML Workflow Core (#159, #160)**

- #159 holds the core of the workflow: a time split of the training dataset, the training of a classifier and its evaluation. The split is by time, not random, so no row from after the cut can reach the training side.
- #160 puts the core into a Metaflow flow (`flows/train_from_dataset.py`) with the steps start, split, fit, score, register and end. The flow reads a training dataset that `build-training-dataset` wrote, trains, scores, tracks the run in MLflow and registers the model `completed_within_7d_classifier` with the alias `candidate`.
- A run prints `registered=True, version=1` at the end. `track_run` writes to a local store, and the registry is part of the same store.

**Feature | The Staging Stack (#161)**

- A Compose profile `ml` (`docker compose --profile ml up -d --build`): S3-compatible storage (RustFS, as in the Compose example of MLflow), PostgreSQL 15, a job that creates the buckets `mlflow` and `metaflow`, and an MLflow server of the client's version (3.18.0), built from `docker/mlflow/Dockerfile`. The ports bind to `127.0.0.1`, and the credentials are local development values.
- The server runs with `--serve-artifacts`. A client logs artifacts over HTTP and needs no S3 credentials for MLflow, and the server decides where they go.
- `track_run` takes either a directory (a local store, as before) or `tracking_uri` (the address of a server). Giving neither or both is an error. The flow got `--tracking-uri`.
- Metaflow uses S3 as its datastore through `METAFLOW_S3_ENDPOINT_URL`. A smoke test of the datastore alone wrote 90 objects under `s3://metaflow/featureforge` before the server existed.
- Four integration tests run the flow against the stack: the run is tracked on the server with the lineage of its dataset, the model is registered in PostgreSQL with the alias `candidate`, the artifacts are in the bucket `mlflow` and proxied by the server, and the artifacts of Metaflow are in the bucket `metaflow`. The tests clean up the registered model, the experiment and the Metaflow objects.
- Docs: ADR-018 got an addendum (decisions 12 to 15), the AWS production profile got section 12 (the staging stack against AWS, design only), and STATUS has the new evidence.

**Testing | What Moved Today**

- Unit suite: 1,483 tests yesterday and 1,572 after #161 (+89). Integration tests deselected: 174 to 178 (the four staging tests).
- Integration, staging: 4 passed in 32 s against the running stack.
- Two mutations make the tests fail: the check of the locations removed (unit test), and a flow that ignores the server address and always writes locally (integration test). The files were restored each time, and `git diff --stat` showed only the intended changes.
- `ruff`, `mypy` (75 source files) and `make check` are clean, and all PR checks are green.

**Debugging | What Went Wrong on the Way**

- The first start of the MLflow server failed, and the integration tests did not fail with it: they printed `4 skipped` with the hint "start the staging stack". The cause was in the log of the container: `ModuleNotFoundError: No module named 'psycopg'`. MLflow 3.18 opens PostgreSQL through `psycopg` (version 3), and my image only had `psycopg2`. The Dockerfile installs both drivers now.
- `docker compose ps` only lists running containers. The server had exited, so its line was missing, and I only saw it with `ps -a` and `logs mlflow --tail 40`.
- `mypy` caught a real gap that the runtime check hides: `set_tracking_uri` wants a `str | Path`, and the value could be `None` for the type checker. The check at the top of `track_run` guarantees one of the two arguments, but `mypy` does not follow that. I fixed it with a branch that gives the variable one type (`uri`) in both cases.
- My first mutation script wrote the file back in a `finally`, so a failed assertion or a crash could not leave a mutated file behind.

**What I Deliberately Skipped**

- AWS itself. No AWS CLI or account was used, and section 12 of the AWS profile is a design: the endpoints and the credentials change, and the flow stays as it is.
- A CI job for the staging stack. The four integration tests run locally, because the CI does not start the `ml` profile.
- Promotion to a serving alias and a rollback, and real data instead of simulated events.
- The storage image is an alpha release, which is acceptable for a staging stack only.

**What I Understood**

- A skipped test is not a passed test. Four tests that skip because a service is down look green in a summary, so read the skip reason, then the log of the container.
- The log answers "why", the status answers "whether". `ps -a` and `logs` showed the missing driver in two commands.
- A client and a server do not always share the same driver. The image of the server needs the driver that the server uses, not the one that my tests use.
- Let the server own the artifact location (`--serve-artifacts`), so the client needs no storage credentials for MLflow.
- A check at the top of a function does not narrow a type for `mypy`. Give the variable one type in each branch instead of adding an assertion.
- A mutation that runs against the real stack is slower (about 30 s), and it is the only one that shows that the flow really talks to the server.
- A design section (AWS) is not a deployment. Say which one it is.

**Takeaway**

The ML workflow now runs from a training dataset through a Metaflow flow, with the run tracked and the model registered with an alias, both on a local store and on a staging stack of S3 storage, PostgreSQL and an MLflow server. The four integration tests prove the stack parts (tracking with lineage, registration, artifacts in both buckets) and two mutations make them fail. Open limits: AWS, a CI job for the stack, promotion and rollback, and real data.

---

## November 29, 2026

**FeatureForge | ADR-017 Step 5: approx_distinct from the Sketch to the Serving**

Yesterday ended with `last_k` in Spark, Flink, the stores and the history. Today was the last operator of ADR-017, `approx_distinct`, and it differs from the rest in one way: two engines have to agree on an estimate. An exact count is the same everywhere, but a sketch is only the same if both engines run the same function on the same hashes. I wrote the decision first (#153), then delivered the operator layer by layer: the function, the Spark backfill, the Flink job, the online parser, and last the tests for the history and the serving. Seven PRs merged, each one green on its own.

**Commits Merged**

| PR | Commit | Message |
|---|---|---|
| #152 | `eaa7cf7` | feat(serving): serve last_k as a list and refuse a list default (ADR-017) |
| #153 | `00ecaf8` | docs(adr): decide the sketch of approx_distinct (ADR-017) |
| #154 | `da9db2c` | feat(spec): add the k-minimum-values sketch for approx_distinct (ADR-017) |
| #155 | `b78956c` | feat(spec): compute approx_distinct in the Spark backfill (ADR-017) |
| #156 | `50963d0` | feat(spec): compute approx_distinct in the Flink job (ADR-017) |
| #157 | `8fb9506` | feat(streaming): accept approx_distinct in the record parser (ADR-017) |
| #158 | `45e27a9` | test: prove approx_distinct through the history and the serving (ADR-017) |

**Feature | last_k in the Serving (#152)**

- Closed the open item of yesterday: the serving entry serves a `last_k` as a list, and a `default_value` fallback cannot name a `last_k`, because a default is a number.
- The tests read a record through the Redis reader: the list is served, a stale entry keeps its list, and a corrupt list fails only its own entry with a `backend_error`.
- This also resolved the guard from #150 that turned a record with a list into a backend error.

**Design | The Sketch of approx_distinct (#153)**

- ADR-017 had left `approx_distinct` open with one question: which sketch, and which error. I decided it in an addendum before writing code.
- A HyperLogLog estimate depends on the order of the updates and on the partitioning in Spark. A k-minimum-values sketch does not: it keeps the K smallest hashes of the distinct values, so adding in any order and merging in any grouping give the same set.
- K is 1024. Below K hashes the estimate is exact, and from K on it is `(K - 1) * 2^64 // h`, where `h` is the largest hash kept. The standard error is `1 / sqrt(K - 2)`, about 3.1 %, and a test bound of three standard errors is 9.4 %.
- The hash is 64 bits, taken over a type tag and the value, so the string `"10"` and the integer 10 differ. A boolean is refused. The field must be a string or an integer.
- The value is the integer estimate, a plain number in the record, the history and the serving entry. The policy is `window_replace`. The estimate may exceed the events seen by the error of the sketch, so the parser does not compare them.
- The Spark backfill is a batch and may hold the exact set of values, then apply the same function. Training equals served exactly, instead of an exact count offline and an estimate online.
- State: a sketch holds up to K hashes per window and key, and an event falls into every window of its slide. The state gets measured before a 24 h window with a 1 min slide uses it. K is a constant, not a spec field, until a use case asks for another one.
- Order of the pull requests: the function, the Spark backfill, the Flink job, the online path.

**Feature | The Sketch Function (#154)**

- `featureforge.spec.kmv`: `value_hash`, `add`, `merge`, `sketch_of`, `estimate` and `distinct_estimate`. It uses integers only, so no float can differ between engines.
- 59 tests, among them properties: order does not matter, adding one value at a time gives the sketch of the set, and merge is commutative, associative and idempotent and gives the sketch of the union.
- Pinned the estimates so every engine can be compared with them later: 5,000 strings give 5114, 5,000 integers 5181 and 20,000 integers 20233. Below K the engines equal the reference, and above K a test checks the estimate against the exact count within 9.4 %.
- Five mutations made the tests fail: K instead of K - 1 in the estimate, a sketch of exactly K hashes counted as exact, a string and an integer with the same digits hashing alike, a merge that keeps duplicates, and an add that keeps one hash too many.
- One test was too weak. It added a value to a full sketch and assumed the value would be dropped or kept. I rewrote it to search for a value whose hash is larger than the largest and one whose hash is smaller than the smallest, so both branches are tested for a reason.
- The one change no test can see is the early return when a hash is larger than the largest. It returns the same sketch as the slow path, so it is only a shortcut.
- Unit suite: 1,416 tests (1,357 before).

**Feature | approx_distinct in the Spark Backfill (#155)**

- Spark collects the exact set of the matching values with `collect_set` (a null drops out) and a Python UDF applies `distinct_estimate`. A group without a match collects nothing and gives 0, like `count`.
- The UDF imports `featureforge` in its own worker process, and I expected to need `PYSPARK_PYTHON`. It was not needed: the local session uses the active venv.
- A new spec rule: the field of an `approx_distinct` must be a string or an integer in the event contract, under every policy. A `Literal` or a datetime is refused.
- Tests: 12 hand-calculated observations on the golden events, 8 on events with repeated values and a `skip` that the filter must not count (equal to the exact reference below K), and 5,000 distinct values that return the pinned 5114 and not the exact 5,000. The golden events all have `content000001`, so they only pin "the distinct count is not the event count" and the empty window. The repeated values carry the real test.
- Six mutations made the tests fail: an exact count in the UDF, values collected from every event, the filter ignored, both window bounds moved, and the field-type rule inverted. Replacing `collect_set` with `collect_list` changes nothing, because the function deduplicates by hash, so that is an equivalent mutant and not a gap.
- The Spark backfill supports every operator of the spec language now, so two tests that used `approx_distinct` as the unsupported example empty `_SUPPORTED_OPS` with `monkeypatch`.
- Unit suite: 1,449 tests (+33).

**Feature | approx_distinct in the Flink Job (#156)**

- The plan gives the sketch one slot (a sorted tuple of at most K hashes, `()` when empty), `merge` merges two sketches and the value is the integer estimate.
- `accumulate` read every value with `int(...)`, which would have crashed on `content_id`. The branch for `approx_distinct` comes before that line and hands the raw value to the sketch.
- `buffered` is true for `approx_distinct` as well, so the job keeps the accumulator as a pickled byte array, like `last_k`. `jobs/feature_from_spec.py` needed no change. I had worried that the Dockerfile copies files one by one and would miss `kmv.py`, but it copies `src/` as a whole, and the import check at the end of the build covers it.
- 12 unit tests: slot layout, repeated values count once, a skip is not counted, the empty window, the pinned estimate 5114 equal to the Spark backfill, merge of halves and of overlapping halves, order, the plain integer in the record, and an integer field hashed as an integer.
- Integration: a new case with 9 events (repeated values, a skip, three users), 247 emitted windows, each compared with the exact reference and with a hand-written one, and 15 windows calculated by hand. I checked the hand table against the reference before starting Docker, so a mistake in my table would not cost a three-minute run. The last event sits at 11:05:30, not on a minute, so the last window is unambiguous.
- All 7 integration cases passed on the rebuilt image (3 min 11 s), so the jobs without a sketch are unchanged. Five mutations failed the unit tests.
- Measured the state before it ships, as ADR-017 requires. A full sketch is K = 1024 hashes, 10.8 KB pickled per window and key:

| Window / slide | 10 distinct values | Full sketch |
|---|---|---|
| 1 h / 1 min | 7 KB per key | 0.6 MB per key |
| 24 h / 1 min | 0.2 MB per key | 14.8 MB per key |
| 24 h / 5 min | 0.04 MB per key | 3.0 MB per key |

- An `add` into a full sketch took 1.2 microseconds, but only for a value above the largest hash. That path returns early, and an `add` that changes the sketch was not measured. The ADR now says: prefer a slide of 5 min or more for a 24 h window.
- Unit suite: 1,461 tests (+12), integration tests deselected 173.

**Feature | approx_distinct in the Record Parser (#157)**

- The online path needed one change: `counter_names` allows `approx_distinct`. A `git grep` for `Op.` in `streaming` and `serving` found nothing else, so the stores, the history and the serving do not know an operator.
- The estimate goes through the path of every counter: a non-negative integer, no bool, float, string or null. The check against the events seen applies only to names of a `count`, so the estimate is not compared with them, as the ADR requires. A test pins both sides, so nobody "fixes" it: an estimate above the events seen is accepted, and a count above them is refused.
- Probed the spec model: it refuses `approx_distinct` under `componentwise_monotonic` and under `append_only`, so the parser only ever meets it under `window_replace`.
- The end-to-end test (events, the validation job, the generic Flink job, the materializer, the Redis store) is generated from the min/max test by exact replacements, and the final value of three users equals the spec reference. It passed in 10 s.
- Three mutations made the unit tests fail: the parser refuses the operator again, the estimate is compared with the events seen, and a negative estimate is accepted.
- Unit suite: 1,472 tests (+11), integration tests deselected 174. Documents updated: STATUS no longer says the error bound is undefined.

**Testing | The History and the Serving (#158)**

- A tests-only PR with no change to the source, because the history and the serving were not touched and had no test for the operator.
- History, 6 tests: the estimate is a required `long` next to `events_seen`, the update id follows it, an append stores it and is idempotent, an estimate above the events seen is stored as it is, and `published_as_of` returns the version with the most events seen in both append orders.
- Serving, 5 tests: the estimate is served as a plain `int`, also above the events seen, a stale entry keeps it, an estimate of 0 is a value, and an invalid estimate fails only its own entry.
- All 11 passed on the unchanged source, so the history and the serving carry the estimate without a change.
- Unit suite: 1,483 tests (+11).

**Testing | What Moved Today**

- Unit suite: 1,357 tests before the sketch and 1,483 after #158 (+126). Integration tests deselected: 172 to 174 (the Flink case and the Redis end-to-end test).
- Every layer got mutations that make its tests fail, and the files were restored each time (the full suite was green after each restore). Two changes could not fail a test, and I wrote them down instead of inventing a test: the early return of `add` and `collect_list`.
- All PR checks green, and the merge commit of #151 from yesterday finished green too (7/7).

**Debugging | What Went Wrong on the Way**

- My probe of the update policy used a wrong enum name (`componentwise_monotone`, the real one is `componentwise_monotonic`). The refusal came from the typo and said nothing about the rule. I ran it again with the right name.
- My generated end-to-end test stopped on an assertion: I had counted six occurrences of a name, and there were five. The check made the script write nothing.
- `make check` found a third test that asserted the old message of the parser ("only count, sum, min, max and last_k ... got avg"). The same lesson as yesterday: assert on the rejected name, not on the list of supported operators.
- Two tests used `approx_distinct` as the unsupported operator, and a test in the Flink plan did too. With every operator supported, they empty the set with `monkeypatch`.
- The shared golden events cannot tell the distinct count from the event count (all have `content000001`), so the repeated values needed their own fixture.
- The job is not under `src`. A `git grep` for `build_flink_plan` found nothing there, and `git grep -l flink_plan` found `jobs/feature_from_spec.py`.
- A `sed` range cut off before the class I needed, so I asked for the missing part before writing the case.

**What I Understood**

- Two engines agree on an estimate only if they run the same deterministic function. Pin the number (5114) in every engine, not a tolerance.
- A sketch whose merge is commutative, associative and idempotent makes the partitioning irrelevant. Test that as properties, not as examples.
- An estimate is exact below K, and the error only exists above it. Test both sides of K.
- Do not convert a value to the type you expect before you know its type (`int(...)` on a string field).
- Measure the state before the feature ships. 15 MB per saturated key at 24 h / 1 min is a design input, and a slide of 5 min cuts it to 3 MB.
- Check a hand-calculated table against the reference before you spend minutes on Docker.
- A test that proves "no change was needed" is still a PR, because it turns an assumption into a fact.
- Some mutants are equivalent. Say so, and do not write a test for something that cannot differ.

**Takeaway**

`approx_distinct` now runs as a k-minimum-values sketch from the function through the Spark backfill, the generic Flink job, the record parser and Redis to the history and the serving, and Spark and Flink return the same pinned estimate. ADR-017 is delivered, and its step 5 is closed with a measured state. Open limits: a list as the default of a fallback, a measurement of an `add` that changes the sketch, float components and composite keys.

---

## November 28, 2026

**FeatureForge | ADR-017 Step 4: last_k in Spark, Flink, the Online Stores and the History**

Yesterday ended with `sum`, `avg`, `min` and `max` in all three layers. Today was `last_k`, and it differs from all of them: its value is a list, and a list has no direction, so the store cannot order two values of one window componentwise. ADR-017 answers this with the `window_replace` policy and a version, the events seen. I wrote the decision first (#146) and then delivered `last_k` layer by layer: the Spark backfill, the Flink job, the contract, the two online stores and the history. Six PRs merged, each one green on its own.

**Commits Merged**

| PR | Commit | Message |
|---|---|---|
| #146 | `67285b7` | docs(adr): decide the shape of last_k and the window_replace store (ADR-017) |
| #147 | `8b641bd` | feat(spark): compute last_k in the spec backfill (ADR-017) |
| #148 | `eabdcd4` | feat(flink): compute last_k and the events seen in the generic job (ADR-017) |
| #149 | `a47cc1c` | feat(streaming): add the window_replace contract for last_k records (ADR-017) |
| #150 | `83dbff9` | feat(streaming): store window_replace records in Redis and Cassandra (ADR-017) |
| #151 | `f951c79` | feat(streaming): hold last_k in the history and rank it by events seen (ADR-017) |

**Design | The Shape of last_k and window_replace (#146)**

- Started the day on `main` at `80e435d`. The red check on the merge commit of #139 from Nov 26 was no longer red.
- ADR-017 had one open question on `last_k` (the order and the largest `k`) and a decision that it needs `window_replace` with an events-seen count. I fixed the details in an addendum before writing code.
- The value is an array of integers, oldest first, ordered by `(event_time, event_id)` like the reference, at most `k` long. A window without matching events gives an empty array, and an empty array is a value, not a missing value. Like `min` and `max`, it takes an integer field only.
- `k` is at most 100. An event enters every window it falls into (1,440 windows for a 24 h window with a 1 min slide), and each window holds up to `k` values per key, so `k` bounds the state.
- `events_seen` is the number of events in the window after deduplication, counted whatever the filters say. Events are only added to a window, so it only grows, and that is what makes it a version. The name is reserved.
- The store decision: a newer window replaces an older one. In the same window more events seen are written, the same events seen with the same values are unchanged, the same events seen with other values are a conflict, and fewer are stale.
- Fixed the order of the pull requests: Spark, then Flink, then the online path (contract, stores, history, serving).

**Feature | last_k in the Spark Backfill (#147)**

- Read the reference before writing a target. It already supports `last_k` (sort by `(event_time, str(event_id))`, the last `k`, an empty list for an empty window), so "reference first" was only a test that pins its behaviour.
- My first target used `k = 3`, and the golden events never cut anything: the largest window holds three plays. A test with a `k` that never truncates cannot tell the last `k` from the first `k`. I changed it to `k = 2` (`user_play_seconds_last2_1h`), and three windows cut now. The values also stay in time order (`[120, 60]`, not `[60, 120]`).
- Pinned 12 windows by hand: fewer than `k` values, exactly `k`, more than `k`, both window bounds, a duplicate delivery, a filtered `skip` and empty windows.
- Spark collects a struct of `(event time in microseconds, event id as text, value)` for the matching events, sorts it (the struct compares in that order, so the event id decides a tie), takes the value and slices the last `k`. I did not use a negative slice start, because I expected it to return an empty array for a list shorter than `k`. I did not test that. A group without a match collects nothing, which gives `[]` and needs no fill.
- A separate test with three events at the same time, arriving out of order, pins the tie-break by event id. By event id the values are 20, 10, 30, by arrival 30, 20, 10, and by value 10, 20, 30, so each wrong order gives a different answer.
- The spec model bounds `k` at 100, with tests for 100 and 101.
- Four mutations made the new tests fail: no event id tie-break, the first `k` instead of the last `k`, the lower window bound inclusive, and the upper bound exclusive.
- Three tests used `last_k` as the example of an unsupported operator and moved to `approx_distinct`. The Spark test asserts on the rejected operator, because the new message always contains the word `last_k`, and `match="last_k"` would have passed for the wrong reason.
- Unit suite: 1,267 tests (1,228 before).

**Feature | last_k and the Events Seen in the Flink Job (#148)**

- A Flink tuple of integers cannot hold a list with times and event ids. A plan with a `last_k` keeps a buffer of `(event time, event id, value)` entries, sorted and at most `k` long, and the job gives it a pickled accumulator. Every other plan keeps the tuple of longs, so the existing jobs did not change.
- `merge` keeps the last `k` entries of both sides. The integration test never reaches `merge` on sliding windows, so a unit test covers it.
- A spec with the policy `window_replace` gets one more slot at the end, the events seen, and the record carries it as `events_seen`. It counts every event, so the `skip` at 10:45 counts as seen. The name is reserved.
- The existing spec `user_play_seconds_1h` names `window_replace` as a placeholder (it needs an `avg`), so it emits `events_seen` too. Three unit tests and the golden case of that spec needed one more slot. That is a free test of `events_seen` on a plan without a buffer.
- Wrote the table of `events_seen` by hand next to the lists. On the new case, Flink emits 241 windows (121 for user 1, 60 each for users 2 and 3), and a window without an event is never emitted, so the empty window of the Spark table does not exist in the job.
- The part I was unsure of worked: `Types.PICKLED_BYTE_ARRAY()` as the accumulator type of a window. The new case passed on the real job, with every emitted window compared with the reference and with an independent function.
- Four mutations failed the unit tests. The first `k` instead of the last `k` also failed the case on the real job (29 s), and the checksum of the file was the same after the restore. All six cases of the module passed on a rebuilt image (162 s), so the jobs without a buffer are unchanged.
- Unit suite: 1,287 tests.

**Feature | The window_replace Contract (#149)**

- `decide_window_replace_update` orders two records of one entity by the rule of the ADR, and `WindowState` carries the values and the events seen. A check over all 144 pairs of 12 states compares it with the same rule written as a key comparison.
- My first version of that test failed on a number I had worked out in my head. The real count is 12, and the filter I had added (`len(recent) <= seen`) never filtered anything. I removed the filter and wrote `12`.
- The record gets `sequences` (the lists) and `events_seen`. `counts` stays `int | None`, so history and serving keep their types for the next steps. The parser requires `events_seen` of at least 1, a count that does not exceed it, and a list of integers that is at most `k` and not longer than `events_seen`. A sum may be negative under `window_replace`, because nothing requires a monotone sum there. A derived value over a `last_k` is rejected.
- The spec model reserves `events_seen`, and the loader requires an integer field for a `last_k` under `window_replace`.
- Three existing tests asserted the list of supported operators in a message. They name the rejected operator now ("got avg for avg_play_seconds").
- Eight mutations made the new tests fail, among them a count above the events seen, a list above `k` and a `last_k` over a text field.
- Unit suite: 1,332 tests (45 more).

**Feature | window_replace in Redis and Cassandra (#150)**

- Both stores call `decide_count_vector_update` in exactly one place. `decide_record_update` picks the rule from the record: with events seen it orders by them, otherwise it is a count vector as before. Both stores store the record as text, so no schema or format changed. `window_replace` joined `SUPPORTED_POLICIES`.
- One test pins why the version matters: a late `skip` can change the list and leave the count as it was. A count vector would call that record unchanged and the corrected list would be lost. With the events seen it is written.
- Seven new contract tests run on both backends: the round trip of a list, the corrected list, fewer events seen, a replay, a conflict, a newer window with fewer events seen, and eight concurrent writers. They passed on Redis and on Cassandra.
- Found a silent loss by following the readers of `record.counts`. `feature_service` builds a served value from `counts` and `derived`, so a list would disappear without an error. A record with a list is a `backend_error` with the type `SequenceValuesNotServed` until the entry can hold lists. The next pull request removes the guard.
- The constructor test that expected the store to refuse `window_replace` now checks that it accepts it. A second test narrows `SUPPORTED_POLICIES` with `monkeypatch`, so the refusal of an unlisted policy stays covered.
- One line in my first draft of a decision test checked nothing (`assert incoming.vector if False else True`). Replaced with the real assertion.
- Three mutations: every record decided as a count vector (unit and contract), the serving entry dropping the list again (unit only) and the stores refusing the policy again (unit and contract).
- Unit suite: 1,340 tests, and 159 integration tests deselected (152 before).

**Feature | last_k in the History and the Ranking (#151)**

- The history made a `long` column of every counter, and writing the first `last_k` record would have raised a `KeyError`. A `last_k` is a `list<long>` column now, and `events_seen` a required long before `published_at`. The elements of a list are optional in the schema, because PyIceberg does not write an optional Arrow element into a required one, and the parser guarantees integers.
- The update identity contains the list and the events seen, and it gets the events seen only for a record that has them. A test pins the hash of a count-vector record by hand, because a changed identity would make every old row look new to the idempotent append.
- The reopening check of a table counted the columns to find `published_at`. A list column's element takes a field id of its own, so it reads the id from the table now. A unit test opens the table twice.
- `published_as_of` and the Spark join rank by `published_at`, the window, the events seen, the numeric components and the update id, in this order in both engines. A list is never compared.
- 9 unit tests and 11 Spark/Iceberg tests against the Python oracle: an empty list stays a list, four ties in both append orders, a later publication over more events seen, and random histories. The new module is registered in `ci.yml` and in `required_suites`.
- The mutation check found a hole in my own test. With the events seen removed from the ranking, in Python or in Spark, the Spark test still passed: the numeric components pointed to the newer record anyway, or the hash of the update id fell the right way. I added a case where the older record has the larger count and only the events seen choose the newer one, and then both mutations failed.
- Unit suite: 1,349 tests, and 168 integration tests deselected at the last `make check`. The extra Spark case adds two more.

**Testing | What Moved Today**

- Unit suite: 1,228 tests after #145 and 1,349 after #151. Integration tests deselected: 151 to 168, and two more with the last Spark case.
- Every new layer got mutations that make its tests fail, and the files were restored each time. The most useful one was the one that did not fail.
- All PR checks green. The merge commit of #146 showed 6 of 7, a failure of the runner. I ran it again and all checks were green. The merge commit of #151 was still running its checks when I looked.

**Debugging | What Went Wrong on the Way**

- The first target of `last_k` never truncated. A test for the last `k` needs a window with more than `k` values.
- A number in a test that I had worked out in my head was wrong, and a filter that I added to make it look careful did nothing.
- `pytest -x` stopped at the first red test. A run of the whole suite showed the second one.
- Three tests failed because they asserted the list of supported operators in a message. A message that lists what is supported changes with every step. Assert on the rejected name.
- A search-and-replace over the documents also changed two lines about the Flink job alone. `git diff --word-diff` showed them, and I reverted them.
- Two survivors of the mutation check pointed to a tie test that a fallback (a hash) could win by luck.
- `uv` and `gh` are not installed here. The `.venv` tools and the commits page on GitHub do the same.

**What I Deliberately Skipped**

- The serving entry and the HTTP answer for a list, and the removal of the guard from #150.
- `approx_distinct` and its own ADR entry on the error bound.
- Float components and composite keys.
- A rule that a count cannot fall when the events seen rise. The stores accept it, because the ADR does not say it.
- A test from events through Kafka and the materializer to Redis for a `last_k`. The contract tests and the history tests cover the parts.
- Reading the checks of the merge commit of #151, which were still running.
- The video. It comes when FeatureForge is finished.

**What I Understood**

- Pick the data of a test so that the rule can fail. A `k` that never cuts, a tie that a hash decides and a count that points the right way all hide a wrong rule.
- A value without a direction needs a version. The events seen turn "the list changed, the count did not" into an ordered update.
- Follow the readers of the type you widen. A new field that the serving does not read disappears without an error, so close it with a guard before it goes live.
- Keep identities stable. Add a field to an identity only for the records that have it, and pin an old hash by hand.
- A state that a type cannot hold (a list in a tuple of longs) gets its own type for that plan, and the other plans stay as they were.
- Assert on the rejected name, not on the list of supported ones.
- A mutation that survives is a finding about the test.

**Takeaway**

`last_k` now runs in the Spark backfill, in the generic Flink job, in both online stores and in the history, with the events seen as its version and a ranking that agrees in Python and Spark. ADR-017 step 4 is delivered up to the serving. Open limits: the serving entry and the HTTP answer cannot hold a list (a `backend_error` guards them), `approx_distinct` (step 5), float components and composite keys.

---

## November 27, 2026

**FeatureForge | ADR-017 Delivered through min and max: sum, avg, min and max in Spark, Flink and the Online Path**

Yesterday ended with the Spark backfill computing `sum` and `avg`. Today I finished the next two steps of the delivery order in ADR-017. `sum` and `avg` now run in the Flink job and are served online from Redis and Cassandra. `min` and `max` went through the same three layers, one pull request each: the Spark backfill, the Flink job and the online path. Five PRs merged, each one green on its own.

**Commits Merged**

| PR | Commit | Message |
|---|---|---|
| #141 | `f98ceb0` | feat(flink): support sum and avg in the generic spec job |
| #142 | `f2a5171` | feat(streaming): serve sum and a derived avg online (ADR-017) |
| #143 | `b41332f` | feat(spark): compute min and max in the spec backfill (ADR-017) |
| #144 | `c7cabc8` | feat(flink): compute min and max in the generic job (ADR-017) |
| #145 | `80e435d` | feat(streaming): serve min and max online (ADR-017) |

**Feature | sum and avg in the Flink Job (#141)**

- Ran the three existing Flink integration modules first as a baseline: 11 tests passed in 4 min 49 s.
- The plan held one counter per aggregation. Now it holds a list of aggregations with a slot each. `count` and `sum` take one slot, `avg` takes two (the sum and the number of matching events). `accumulate`, `merge`, `aggregate_values` and `feature_record` work per operator, and a derived value with a missing input is missing. The job only changed its state type: a tuple of `LONG`, one per slot.
- The integration test got a third case on the generic job: the golden events of `user_play_seconds_1h` through Kafka and Flink, with a ninth event (a `skip` of a user without plays). Every emitted window is compared with the spec reference and with an independent calculation, and the last window and the empty average are pinned by hand.
- The spec lives in `fixtures/specs`, so the JobManager got a second mount in Compose and the test a host and a container directory per case.
- Made sure the case can fail: changing the empty average from missing to `0` made it fail after 26 s, and after restoring the code all 3 cases passed in 95 s. The rebuilt image had the manifest hash of the first build, so the restore was exact.

**Feature | sum and avg Online (#142)**

- Read ADR-017 first. It decides that `sum` and `max` may use `componentwise_monotonic` and that `avg` is a derived value over a `sum` and a `count`. So the online path needs no new store policy. What was missing: the model rule, the record parser and typed values.
- The model accepts `count` and `sum` under `componentwise_monotonic` (`append_only` stays count-only). The loader requires the summed field to be a non-negative integer in the event contract, because a sum is only monotone if it can only grow.
- The record parser takes a sum as a component. A derived value may be `null`, but only where the spec expression gives none for the components of the record. A `null` with events in the window, or a `0.0` for an empty window, is an error.
- Neither store needed code. Both call `decide_count_vector_update` with the vector of the record, and the Cassandra store keeps the record as a text payload. The history table already had optional columns for derived values. `FeatureEntry.values` became nullable, and the HTTP answer carries the `null`.
- The fixture spec `user_play_seconds_1h` has `avg` as an aggregation and a placeholder policy, so a second spec, `user_play_seconds_derived_1h`, carries the online shape: count and sum as components, the average as a derived value.
- Tested on every layer: unit tests for model, loader, parser, store with a mocked client, serving entry and HTTP answer; a real Redis (TTL, `null` round trip, a correction that lowers the average, replay, four concurrent writers); the store contract on both backends (12 cases); Kafka to Redis through the materializer; and events to Redis through the whole chain.
- Found a CI trap while registering the new test modules: a test with the `integration` marker that is in no list never runs. The Flink script and `ci.yml` (with `required_suites`) are those lists.

**Feature | min and max in the Spark Backfill (#143)**

- Wrote the target first: a table of 12 hand-calculated windows on the existing events. It has an event exactly on the lower bound, a duplicate delivery, a `skip` with a smaller value that the filter must exclude, a minimum that rises when an event leaves the window, and empty windows. The spec reference reproduced the table before any engine code existed.
- The change in Spark is small: `F.min` and `F.max` over the filtered values, and both are `null` over no events, like in the reference.
- Three tests used `min` as their example of an unsupported operator (Spark, CLI, Flink plan), and every delivery step breaks them. They use `last_k` now, the operator that is furthest away.
- The documents say that the Spark backfill supports `min` and `max` and the Flink job does not yet. Sentences that named both engines together were split.

**Feature | min and max in the Flink Job (#144)**

- I expected a sliding window to need a recompute when an event leaves it. The code settled it: every window has its own accumulator and only gets events added, so `min` and `max` need an add step and a merge step.
- `min` and `max` take two slots: the extreme so far and the number of matching events. The count separates a missing extreme (`null`) from a real `0`.
- `merge` was a sum of slots, which is wrong for an extreme. It takes the plan now: counts and sums add up, an extreme takes the smaller or larger value, and a side without matching events is ignored. The job passes its plan to it.
- The golden case on the real job has 12 windows on minute boundaries, on the same events as Spark.
- Two mutations. `min` to `max` in `merge` failed the unit test, because the integration test never reaches `merge`. `min` to `max` in `accumulate` failed the case on the real job after 23 s. After restoring, all 5 cases passed in 140 s and `git status` was clean.

**Feature | min and max Online (#145)**

- The biggest of the three, because three assumptions from `sum` stop holding: a component can fall (`min`), a component can be missing, and the ranking of versions used `desc()` on every component.
- The decision function maps each component to a progress value: the value for a growing component, the negated value for a minimum, and a missing extreme is behind every value. After that the old rule applies: all components at least as advanced is a correction, all at most as advanced is stale, anything else is a conflict. Counters behave as before, which the existing tests show.
- Checked against an independent oracle on all 729 pairs of vectors.
- The parser takes `min` and `max` as integer or `null` with any sign, and the record carries the directions of its spec (outside of equality). The loader requires an integer field for a monotone `min` or `max`. Float components stay an open question.
- History columns of `min` and `max` can be `null`. The ranking of published-as-of, in Python and in Spark, uses the directions: Python would have raised a `TypeError` on `None`, and Spark would have ordered a minimum the wrong way.
- Integration: a real Redis (5 tests, including four concurrent writers), the store contract on both backends (12 cases), the Spark join of the history (a missing extreme as `null` with status `present`, ties at equal publication time in both append orders, random histories against the Python oracle), Kafka to Redis, and events to Redis through the whole chain.
- Registered the new modules: three in the Flink script, and the Spark file in the Iceberg call and in `required_suites` of `ci.yml`. Updated ADR-017 (the delivery, the order of a missing extreme, the float question) and the documents.

**Testing | What Moved Today**

- Unit suite: 1,099 tests when #141 was verified and 1,228 at the last run of #145. The deselected integration tests went from 114 to 151.
- All PR checks green. The merge commits of #140 to #144 show 7 of 7 checks on `main`.
- The mutations were the most useful tests of the day. Each layer got one that the next layer would not have caught: `merge` can only be reached by a unit test.

**Debugging | What Went Wrong on the Way**

- The Compose file got the new mount twice, and the fixture got the ninth event twice. `wc -l` showed 10 lines instead of 9, and `git diff` showed the second mount. The unit tests stayed green because a repeated event with the same `event_id` is deduplicated. Duplicates like this are invisible to the tests, only the diff shows them.
- I planned a new ADR for the `window_replace` store policy. A `grep` for `window_replace` in the ADR directory showed that ADR-017 already decides it, so there is no new ADR. Read the existing ADRs before writing a decision.
- I forgot one `git commit` and noticed it only because the log did not show the commit. `git status` after every step would have shown it.
- The glob `--include=*.py` failed in zsh with "no matches found". It needs quotes.
- The documents have hard-wrapped lines, so a search for a sentence has to span the line break. A replacement that does not find its text exactly once should stop and not write anything.
- `docker compose up --build` is needed after every change in `src`: the Flink image copies the package, and the old model rejected the new spec before the job started.

**What I Deliberately Skipped**

- `last_k`, `approx_distinct` and the `window_replace` store policy (ADR-017, steps 4 and 5). These values are not monotone and need the events-seen count as a version.
- Float components, composite keys, and a serving test for `min` and `max` entries (the null entry is tested for the derived average).
- Running the whole Flink integration script locally. CI ran it.
- Reading the red check on the merge commit of #139 from yesterday. It still shows 6 of 7 in the commit list, while the next five commits show 7 of 7.
- The merge commit of #145 was still running its four checks when I looked.
- The "Online write policies" section of `ARCHITECTURE.md` describes the decision for counters only. The direction is in the ADR and the docstring.
- The video. It comes when FeatureForge is finished.

**What I Understood**

- Deliver an operator in layers, each as its own green PR: Spark, then Flink, then the online path.
- Read the existing ADRs before writing a decision.
- A test that names one operator as the unsupported example breaks with every delivery step. Name the operator that is furthest away.
- Order with a score and check it against an oracle over every pair. A direction per component is a mapping, not a new rule.
- Missing is not zero. An extreme needs a second piece of state (the count) to tell them apart.
- A ranking is part of the contract. Its tiebreakers must handle `None` and respect the direction.
- A test module that is in no list never runs. Register it where the others are.
- Test the layer that the end-to-end test cannot reach with its own mutation.
- Read the diff and `git status` after every step. Duplicates and missing commits show up there and nowhere else.

**Takeaway**

`sum`, `avg`, `min` and `max` now run in the Spark backfill, in the generic Flink job and online on Redis and Cassandra, with a missing value stored as `null` and a version ranking that respects the direction. Each operator is pinned to values calculated by hand and to the spec reference. ADR-017 steps 1 to 3 are delivered. Open limits: `last_k`, `approx_distinct` and the `window_replace` store, float components, composite keys.

---

## November 26, 2026

**FeatureForge | Phase 3 Starts: ADR-017, sum and avg in the Spark Backfill and a Cassandra TTL Flake**

The first step of Phase 3 is the spec language beyond count. I wrote the decision first (ADR-017), pinned `sum` and `avg` to values calculated by hand, and then let the Spark backfill compute them. The event-time training dataset builder reuses that backfill, so it picked up the two operators as well, and a test now covers that path. On the way, an unrelated Cassandra test failed in CI, and its cause was in the test, not in the store.

**Commits Merged**

| PR | Commit | Message |
|---|---|---|
| #136 | `156c59f` | docs: propose how the engines and stores handle operators beyond count (ADR-017) |
| #137 | `e1754a9` | test: pin sum and avg to hand-calculated values in the spec reference (ADR-017) |
| #138 | `68fe387` | docs: record the first two answers of ADR-017 and accept it |
| #139 | `9d8d7bc` | test: give the TTL contract tests room for one-second Cassandra TTL precision |
| #140 | `a458cc7` | feat: let the Spark backfill compute sum and avg (ADR-017) |

**Design | ADR-017: Operators beyond Count (#136, #138)**

- Started the day by checking `main`: `make check` passed with 1,069 tests, 5 skipped (they need Redis and Feast) and 113 integration tests deselected.
- Read the code before writing the decision. The Flink plan rejects every operator except count (`UnsupportedSpecError`), the Spark backfill raised `NotImplementedError` for it, and the spec model rejects the monotone update policies for non-count operators, because ADR-008 says only counts are monotone under added events.
- Noticed that this rule is stricter than it needs to be. Identity conflicts fail the job, so events are only ever added to a window. Then `count`, `sum` over a non-negative field and `max` can only grow, and `min` can only fall.
- Decided in ADR-017 that these four may use `componentwise_monotonic`, with one direction per component, and that `avg` is a derived value over a `sum` and a `count`, like the skip rate. It is never stored as a component.
- Also decided that `last_k` and `approx_distinct` need `window_replace`, and that a record carries an events-seen count. The rule of ADR-008, "accept a re-emission in the same window only if it is identical", would reject a legitimate late correction.
- Fixed the order of delivery: `sum` and `avg`, then `min` and `max`, then `last_k`, then `approx_distinct`, each with a hand-calculated fixture, parity at every window boundary and a store contract test.
- Merged it as Proposed (#136) and answered the first two open questions with the code (#138). `PlaySeconds` is a strict integer with `ge=0`, so a sum over it is a non-negative integer. A derived expression may return a missing value: `validate-spec` accepted `play_seconds_sum / play_count if play_count > 0 else None`, and the reference returned `None` for an empty window and 90.0 for the fixture. Then I set the status to Accepted.
- Two questions stay open: whether the record parser and the store accept a missing derived value, and the order of `last_k`.

**Testing | Hand-Calculated Targets (#137)**

- Wrote the target before the engine. A fixture of 8 events and a spec in `fixtures/specs`, not in `feature_repo/specs`: the service builder loads every real spec, and the store refuses `window_replace`, which the spec names because the model allows monotone policies for count only.
- Chose the events to hit every edge: the lower window bound (excluded), the upper bound (included), a duplicate delivery with another `ingested_at`, a `skip` event that the filter drops, a user without events and an empty average.
- Pinned five cases by hand. At 11:00, user 1 has 3 plays, 270 seconds and an average of 90, user 2 has 1 play, 200 seconds and 200, and a user without events has 0, 0 and a missing average. At 11:30, user 1 has 2 plays, 590 seconds and 295, and user 2 has 0, 0 and missing.
- Made sure the test can fail. Moving the lower bound of the window to inclusive (`window_start <= event_time`) and the upper bound to exclusive both made it fail, and `reference.py` was restored afterwards.

**Debugging | A Cassandra Flake in CI (#139)**

- The first CI run of #137 failed in a test I had not touched: `test_unchanged_and_stale_deliveries_do_not_extend_the_expiry[cassandra]`. The stale write returned `written`, which means the value had expired. I re-ran the job and handled the test in its own PR.
- My first guess was only the latency of two lightweight transactions. The real cause is the resolution: Cassandra counts a TTL in whole seconds, so a TTL of 3 s lives between 2 and 3 s. The test waited 2 s and then wrote twice, which left no margin in the worst case. Two neighbours had the same weakness: an expiry test with a TTL of 1 s and a restart test with a margin of one second.
- Changed the three tests to a TTL of 6 s (3 s for the plain expiry test) and replaced the fixed sleep by a poll (`wait_until_expired`). The expiry check now compares against the clock: without an extension the value is gone by `started + ttl`, an extension by the write at `started + 2` would keep it past `started + ttl + 1`. The restart test waits 3 s, writes, waits 3.2 s and reads, so the first write alone would have expired.
- Ran the three tests five times against Redis and five times against Cassandra locally, 3 passed in about 15 s each. The tests take about 8 s longer per backend.
- The first local run failed with `BusyLoadingError`. Redis was still loading its AOF file after `docker compose up`. The note from November 24 already says to wait for `PONG`.
- The merge commit of #139 shows 6 of 7 checks on `main`, with one red. I have not read yet which check it was. The next commit is green, and a Cassandra job that is green on `main` over several runs is the real proof that the flake is gone.

**Feature | sum and avg in the Spark Backfill (#140)**

- `backfill_spec` computes `sum` as the sum of the column over the events of a window, filled to 0 for an empty window, and `avg` as the average, which Spark leaves null for an empty window. That matches ADR-008. `min`, `max`, `last_k` and `approx_distinct` still fail with `NotImplementedError`, now with a message that names the supported operators.
- Two existing tests used `sum` as the example of an unsupported operator, so they use `min` now. The CLI test checked `"sum" in output`, which would have passed for the wrong reason, because the new message always contains the words "count, sum and avg". It checks `unsupported: ['min']` now.
- Added a test file with ten cases: the five hand-calculated values and parity with the spec reference. Three changes of the code made it fail: dropping the zero fill for an empty sum, moving the lower window bound to inclusive and moving the upper bound to exclusive.
- Found a side effect by following the callers. `training_dataset.py` calls `backfill_spec`, and its column list is generic, so the event-time dataset builder accepted `sum` and `avg` specs without any test. Added a test that builds a dataset with both features at two observation times (3 plays, 210 seconds, average 70, and an empty window with 0, 0 and a missing average) and compares every column with the reference. The `published_as_of` mode is unchanged, because its history comes from the Flink job, which supports count only.
- Updated the documents: README, STATUS, ARCHITECTURE, DESIGN, the demo guide and the streaming migration say what the Spark backfill, the Flink job and the dataset builder cover. Sentences that named both engines together were split.
- Cleaned up my own new test: it rebuilt the event schema by hand, and now it uses `events_to_frame`.
- Ran the unit suite (1,076 tests passed), `ruff` and `mypy`, and the two integration modules for the training dataset locally (13 tests passed in 31 s).

**Debugging | What Went Wrong on the Way**

- I chased "glued words" in the documents ("about0.92", "for20 ms"). `git diff --stat` stayed empty after the replacement, so they were never in the files. They were line breaks of the terminal when I copied the output.
- A documentation script did not run, and I noticed it only because `docs/DESIGN.md` was missing in `git diff --stat`. The diff list is worth reading before every commit.
- `match="sum"` and `"sum" in output` look like checks of an error, and they stop being one when the message changes. Assert on the specific rejected operator.
- A failing job on an unrelated PR cost time. The first guess at the cause (latency) was incomplete, and the number that explained it (one-second TTL resolution) came from the documentation, not from the log.

**Takeaway**

The Spark backfill and the event-time training datasets now compute `sum` and `avg`, pinned to values calculated by hand and to the spec reference, and ADR-017 is accepted. The Flink job still supports count only, so `sum` features cannot yet be computed in a stream or served online. Open limits: the Flink plan, the store policy for non-count values, and a check on `main` that I still have to read.

---

## November 25, 2026

**FeatureForge | Baselines after the Event-Loop Read, a Lag Metric, a Tour Notebook and a Documentation Refresh**

The day after the Redis read moved to the event loop, the numbers had to catch up with the code. I recorded fresh baselines for Redis and Cassandra on a clean `main` with the benchmark runner, added a metric that shows how late the event loop runs, and put a tour notebook and a refresh of nine platform documents on top. The repo now shows what the service does today, with ranges instead of single numbers and with the limits next to them.

**Commits Merged**

| PR | Commit | Message |
|---|---|---|
| #128 | `c40d4b6` | fix: record the git state of the benchmark script's own tree |
| #129 | `94625c4` | bench: extend the Redis rates of the record preset to 6,000 req/s (ADR-016) |
| #130 | `dca0138` | docs: record the Redis serving baseline after change 6 (ADR-016) |
| #131 | `3a31f56` | docs: add the second Redis record run and the latency monitor result (ADR-016) |
| #132 | `734f747` | docs: record the Cassandra serving baseline after change 6 (ADR-016) |
| #133 | `5420fb4` | feat: export the event loop lag of the feature service (ADR-016) |
| #134 | `6f259c0` | docs: add a tour notebook from a spec to a measured service (#134) |
| #135 | `9d473a8` | docs: refresh the nine platform documents for the current state |

#127 (`5386727`) is listed under Nov 25 by GitHub as well, but it belongs to the Nov 24 entry.

**Measurement | Baselines on a Clean main (#128 to #132)**

- Fixed the wrong commit first (#128). The A/B reports of change 6 named the commit of the working directory, while the base had run from a git worktree. The script now records the git state of its own tree (11 changed lines), and a new test of 59 lines covers it. The raw files of the three new reports carry the right commits in their names.
- Extended the Redis rates of the `record` preset to 6,000 req/s (#129), a one-line change. With a saturation near 4,900 the old top rate of 4,000 no longer showed where the service gives up.
- Recorded the Redis baseline with `make bench-record` on a clean `main`, one uvicorn process, 1,000,000 users, a 30 s warm-up and then 3 runs of 30 s per rate (#130). Redis holds 4,000 req/s with a p99 of 5.1 to 7.3 ms and saturates at about 4,600 to 4,900 req/s. CPU per request is 0.19 to 0.29 ms.
- Recorded a second Redis run of the same code (#131). The first run saturated at 4,824 to 4,871 req/s, the second at 4,611 to 4,744, about 4 percent lower. That is more than the 1 to 2 percent that earlier series showed, so the documents carry the range and not one value.
- Recorded the Cassandra baseline the same way (#132). The service holds 1,500 req/s with a p99 of 14.2 to 14.8 ms and saturates at about 2,100 req/s. CPU per request is 0.46 to 0.51 ms, still higher than with Redis.
- Updated the README and STATUS with the numbers in the same PRs (#130, #131, #132), so the front page no longer showed the numbers from before change 6.
- Counted the bursts of `backend_error` entries. Of 42 Redis runs, 3 had one: 1,200 entries at 2,000 req/s, 400 at 6,000 and 340 at 5,000, all `TimeoutError`. Three Cassandra runs had one (80 entries at 500 req/s, 700 and 90 at 2,500), all `OperationTimedOut`. In every case whole requests failed.
- The bursts sit in two groups. Two hit rates far below saturation: Redis at 2,000 req/s and Cassandra at 500 req/s, the first rate after the seed. Four hit at or above saturation (Redis at 5,000 and 6,000, Cassandra at 2,500), where the socket timeout of the async client also counts the time the event loop needs to come back to the call. That was not measured.
- Switched the Redis latency monitor on with a 20 ms threshold for the second run. It recorded two events of 20 ms or more in the whole run. That run had its own burst, 340 entries at 5,000 req/s, and the first run had no monitor.

**Observability | The Event Loop Lag (#133)**

- Moving the Redis read onto the event loop creates one new question: if a call times out, is Redis slow, or is the loop delayed? The metric `featureforge_event_loop_lag_seconds` is a histogram of how late the loop wakes a task that sleeps for 20 ms, about 50 times per second. The cost is estimated as very small and was not measured with an A/B.
- The PR has the metric in `service_metrics.py`, the start of the watcher in `service_api.py`, a 76-line unit test, a section in `observability.md` and the raw data of one run.
- Measured it once with Redis (60 s per rate, one uvicorn process). At saturation the loop woke the task 1.0 to 1.7 ms late on average, and in none of the 27 windows was a wakeup late by 25 ms or more. At 3,000 req/s the lag was close to zero.
- The run had no entries that were not ok, so the lag during a timeout burst is not measured. The result does not support the idea that the timeouts at saturation come from a stalled loop, and it does not rule it out.

**Visibility | The Tour Notebook and the Documentation Refresh (#134, #135)**

- Added `notebooks/featureforge-tour.ipynb` (#134), a walk from a spec to a measured service. It needs no Docker: the reference implementation needs no infrastructure, and the serving part uses a stand-in for Redis.
- The notebook is checked in with its outputs. A test (`test_tour_notebook.py`) checks the stored file: every code cell was executed, no output is an error, and no local path like `/Users/` is in it. It does not run the notebook again.
- Refreshed nine documents (#135): README, STATUS, CONTRIBUTING, ARCHITECTURE, DESIGN, PLATFORM_BLUEPRINT, demo, observability and streaming-migration. The diff is 1,904 insertions and 510 deletions, plus twelve SVGs (a hero, a quickstart terminal, a card with the serving numbers, a time-model diagram and one banner per document).
- The documents now describe the work by topic. Stage letters and step labels are gone, and the import steps of the streaming history keep their names, because those are the names of real steps.
- Fixed three stale facts: an old number table in `DESIGN.md` (now Redis 4,000 and Cassandra 1,500), the manifest name (`_manifest.json`) and the clone URL in `demo.md` and `CONTRIBUTING.md`.
- Added Demo E (feature serving) to the demo guide and listed all six CI jobs. `STATUS.md` has a new gap row for operations: no alert rules, runbooks only for the batch path, no soak run.
- Checked the result before the commit. The numbers on the SVG card match the baselines. A search for alert rules in `docker/prometheus` was empty, which confirms the new gap row. After the merge, every page, diagram and image rendered correctly on GitHub.
  
**Debugging | What Went Wrong on the Way**

- I ran the check commands on `main`, but the branch for the documentation change existed already at the same commit. `git branch --show-current` showed `main`, and the uncommitted files would have gone into a commit on `main`. Uncommitted changes follow `git switch`, so the fix was a switch before the commit.
- A `grep` with `':!docs/benchmarks'` failed with "No such file or directory". That exclusion is git pathspec syntax, not `grep` syntax.
- The first Redis record run had two bursts in 21 runs (1,200 and 400 entries). A single run cannot tell a defect from an artifact of the machine, which is why the second run was needed (#131).
- The reports of change 6 still name the wrong commit. I did not edit them. The limit is written next to the numbers, and #128 prevents it for new reports.

**What I Deliberately Skipped**

- An asynchronous Cassandra reader. The Cassandra reader still runs in the thread pool, and the effect of a change is not measured.
- The reason for the saturation at about 0.93 cores, and the behavior of the connection pool under longer overload.
- The cause of the `backend_error` bursts. The error type and the loop lag exist now, and the lag during a burst is not measured.
- A Cassandra-backed service in the Compose stack, a deadline over the whole request, and more than one service process.
- A repeatable profiling script. The profiles of change 6 used throwaway code.

**What I Understood**

- Fix the tool before you record a baseline, so the report carries the right commit. The file names of the three reports show that it worked.
- A record run is a distribution, not a number. Two runs of the same code were 4 percent apart, so the honest number is a range.
- Sort the bursts by where they happen before you explain them. Two hit far below saturation, four at or above it, and the second group has a plausible mechanism that was not measured.
- A metric can weaken a suspect without clearing it. The lag run had no burst, so it does not rule out the loop.
- After a large change, update the documents with the new numbers on the same day, or they describe the code of the day before.
- Check a long document refresh claim by claim. The numbers on the card had to match the baselines, and the claim about alert rules had to survive a search.
- Check my own entry against the sources before I publish it. Four of my statements were stronger than `benchmarks.md`.
- Run `git branch --show-current` before you commit. Changes do not belong to a branch until they are committed.

**Takeaway**

`main` now carries fresh baselines for both backends: Redis holds 4,000 req/s with a p99 of 5.1 to 7.3 ms and saturates at about 4,600 to 4,900 req/s, and Cassandra holds 1,500 req/s with a p99 of 14.2 to 14.8 ms and saturates at about 2,100 req/s. All numbers are local, from one laptop and one process, and the documents say so. A lag metric, a tour notebook and nine refreshed documents show it. Open limits: one machine, one process, a saturation at about 0.93 cores that I cannot explain, and bursts of timeouts with an open cause.

---

## November 24, 2026

**FeatureForge | Redis on the Event Loop, a Dev Container, a Quickstart, a Design Document and a Warm-up Test**

The Redis read path of the serving service moved from a worker thread to the event loop. A profile showed that two thirds of the CPU sat in worker threads, an A/B on a clean tree showed one process saturating at about 4,880 requests per second instead of about 4,030, and the p99 target held up to 4,500 instead of 3,000 in that series. Around it, the repo got the things a reviewer touches first: a design document, a `make quickstart`, a dev container that a Codespace builds, and a README that links the documents and shows both backends. A warm-up test closed an open question from the day before.

**Commits Merged**

| PR | Commit | Message |
|---|---|---|
| #117 | `575d958` | bench: count the error type of failed entries and judge the capacity by the median too (ADR-016) |
| #118 | `d852555` | bench: let the runner replace the warm-up of a preset (ADR-016) |
| #119 | `2205a4b` | docs: test whether a longer warm-up avoids the bursts after the seed (ADR-016) |
| #120 | `8b6cfc8` | docs: show Redis and Cassandra serving numbers and the serving path in the README (ADR-016) |
| #121 | `8a431e3` | docs: add the design document with the time model, store contract and comparison (ADR-016) |
| #122 | `6908063` | feat: add make quickstart that writes three demo values and reads them through the feature service (ADR-016) |
| #123 | `fc7ce15` | feat: add a dev container with Python, Docker and the quickstart (ADR-016) |
| #124 | `4ff9a2c` | docs: link the design, benchmarks and observability documents in the README (ADR-016) |
| #125 | `fa74891` | fix: pin the dev container base image to a distribution release |
| #126 | `514f735` | docs: add the measured Codespace setup and quickstart times |
| #127 | `5386727` | perf: read Redis on the event loop instead of a worker thread (ADR-016) |

#127 was merged a few minutes before midnight, GitHub lists it under Nov 25.

**Performance | Redis on the Event Loop (#127)**

- Profiled the running service before touching it. A sampler thread inside the service (200 Hz, all threads) showed about 85 percent of the thread samples in workers waiting for work and about 13 percent in `lookup` → `mget`, mostly socket reads. The feature code (`feature_service`, the value evaluation) did not show up as a leaf at all, which fits the two earlier optimizations.
- Asked where the CPU goes instead of guessing. Per-thread CPU time over 30 s at 3,500 req/s: 1.05 cores in total, 0.36 in the busiest thread (probably the event loop) and 0.69 in 45 other threads, and 27 percent of all CPU time was system time. That is the signature of a thread hop per request.
- Tested the idea in isolation before changing the service. A throwaway script that only compares the client path (10 keys per MGET, 60,000 requests, concurrency 32): 0.153 ms of CPU per request with a worker thread and blocking `redis-py`, 0.070 ms with `redis.asyncio`. Both rounds gave the same three digits.
- Added `fetch_async` to the Redis reader and `lookup_async` to the server, next to the synchronous path, which is unchanged. The endpoint is `async def` and falls back to the thread pool when the reader has no async client, so the Cassandra reader is untouched.
- Kept the behavior under overload: a pool of 40 connections (like the 40 worker threads before), no wait limit for a free connection, and the budget as socket timeout.
- Wrote 11 parity tests: reader, server and endpoint give the same entries on both paths for ok, missing and stale values, a wrong number of values and a failing backend, and the endpoint test checks which client was called. 1,054 tests passed.
- Fixed the acceptance rule before the run: saturation at least 5 percent higher in both rounds, no new entries that are not ok and no request errors, and no rise in CPU per request at 3,000 req/s.
- Measured an A/B on a clean tree, alternately base (`514f735`, in a git worktree), new (`5793a15`), base, new. 1,000,000 users, one uvicorn process, rates 3,000 to 6,000 req/s, 3 runs of 30 s per rate, only Redis running.
- Saturation went from about 4,030 (highest achieved 4,033 and 4,031) to about 4,880 req/s (4,881 and 4,887), +21 percent in both rounds. CPU per request fell from 0.30 and 0.29 ms to 0.24 and 0.23 ms at 3,000 req/s, and from 0.31 to 0.19 ms at 5,000 and 6,000 req/s (39 percent).
- The p99 at 3,000 req/s fell from about 11 ms to about 5 ms. The p99 target of 25 ms held in every run up to 4,500 req/s with the new code, with the base up to 3,000. The rates between 3,000 and 4,000 were not measured, so the exact point where the base stops is unknown.
- No request error and no entry that is not ok in all 60 runs. Two base runs against each other showed no change at any rate, so the 21 percent is far outside the noise.
- Wrote down what I do not know: the service saturates at 0.93 cores and not at one, and the cause is open. One thread at its limit would fit, but I did not test it.

**Tooling | Error Types, Median Verdicts and a Warm-up Test (#117, #118, #119)**

- Let the benchmark count the error type of failed entries (the report holds `entry_error_types`), so the next burst of `backend_error` says what failed instead of only that it failed (#117).
- Let the compare output judge the capacity by the median of the repeats as well as by the strict rule, because the strict rule turned single bursts into a verdict about a backend (#117).
- Let the runner replace the warm-up of a preset, so 30 s and 120 s can be compared with the same tool (#118).
- Tested whether a longer warm-up avoids the bursts after the seed: Cassandra at 500 req/s, three series per condition, nine runs each, 18 runs in total (#119).
- No entry was not ok in any of the 18 runs. The median p99 was 12.1 ms with 30 s and 11.9 ms with 120 s, so by the rule the warm-up has no effect here and the `record` preset keeps 30 s.
- The bursts did not repeat. Before, 3 of 6 runs at 500 req/s had entries that were not ok. Nine clean runs with 30 s in a row would happen in about 0.2 percent of cases, so something in the state of the machine was different then, and the warm-up was not the cause.
- One event remains open: the seed step of series 1 had 30 entries that were not ok at 100 req/s, the first measurement after a fresh start of the Cassandra container. Its error type was not kept, and a cold node is an untested guess.
- Wrote the limits: one machine, one node, one process, only 500 req/s, and nine runs per condition cannot exclude a rare event (a rate of up to about 15 percent per run is still possible).

**Visibility | README, Design Document, Quickstart, Dev Container (#120 to #126)**

- Put both backends into the README head (#120): Redis holds 3,000 req/s with a p99 of 6.8 to 7.7 ms and saturates near 4,000, Cassandra holds 1,500 req/s with a p99 of 16 to 23 ms and saturates near 2,100. Next to it: the machine, the commit, and the sentence that these are local measurements and that p99 at most 25 ms is a target, not an SLO.
- Wrote `docs/DESIGN.md` (#121): the time model, the store contract, serving, known limits and a comparison with Feast and Chronon, so a reviewer reads the trade-offs without opening ADRs.
- Added `make quickstart` (#122): it writes demo values for two users, leaves a third unknown, and reads all three through the feature service. The expected output is `ok` (7 plays, 60 s old, fresh), `stale` (4 plays, 1,200 s old) and `missing`. Without a running Redis it prints `backend_error` with the exception name instead of crashing. 94 lines of unit tests.
- Added a dev container (#123): Python 3.13, Docker-in-Docker, `make` and `pip install -e ".[serve]"` after creation, port 8080 forwarded, and a minimum of 4 CPUs, 8 GB and 32 GB for a Codespace. A unit test keeps the file valid and keeps what the quickstart needs.
- Linked `DESIGN.md`, `benchmarks.md` and `observability.md` in the README table (#124) and corrected the runbook names in `DESIGN.md`: it had named the failure simulations of `ARCHITECTURE.md`, and the runbooks are stale features, failed backfill and failed materialization.
- Built a Codespace for the first time and it failed (#125). The floating `base:ubuntu` tag now points to a newer Ubuntu release that the Docker-in-Docker feature does not support, and Codespaces fell back to a recovery container without Docker, Python or `make`. Pinned the image to `base:bookworm` and added a test that rejects floating tags such as `ubuntu`, `debian`, `alpine` and `latest`.
- Measured a fresh Codespace on `main` (#126): 4 minutes 22 seconds until the workspace was ready, and `make quickstart` took 1 minute 14.7 seconds, with the image pulls, and printed the expected table. The README says about 4 minutes 20 seconds and about 1 minute 15 seconds, and says it is one measurement without a prebuild.

**Debugging | What Went Wrong on the Way**

- The first Codespace did not build and I had not tested the config. A floating base-image tag is a dependency that moves without a commit. Now a test forbids it.
- `BusyLoadingError` right after `docker compose up -d redis`: the container loads its AOF file and answers with an error until it is done. Wait for `PONG` first.
- `pgrep -f uvicorn` found nothing. The benchmark starts the service as `python -m featureforge.service_api`, so uvicorn does not appear in the command line.
- `py-spy` failed with "Operation timed out" even with `sudo`. The service ran on the python.org framework Python, and macOS does not let a process attach to it.
- `yappi` in the service brought it down to 459 req/s at a target of 2,000, and no file was written, because uvicorn re-raises SIGTERM after shutdown and `atexit` never ran. A sampler thread that writes its own file after a fixed time worked, and per-thread CPU time answered the real question.
- Four identical runs at 3,500 req/s gave a p99 of 35.6, 21.2, 65.1 and 68.3 ms with almost the same CPU. The p99 near saturation is not a stable number. The comparison uses the saturation rate, the CPU per request and the service time.
- The base reports in the A/B carry the wrong commit. The base ran from a worktree, and the script reads the git state of the working directory. An import-path check before the run showed that the base loaded the worktree code, and the numbers matched the earlier baselines. The raw files are unchanged and the limit is written next to the numbers.
- The `awk` and one-liner checks were cheap, but every one of them needed the right process, the right file and the right terminal. Two failed runs were a second command typed into a terminal where the first was not running.

**What I Deliberately Skipped**

- Fixing the benchmark script so that it records the commit of its own tree, with a test.
- A fresh `make bench-record` on `main` after #127. The README table, `STATUS.md` and the Serving paragraph still show the numbers from before the change.
- An asynchronous Cassandra reader, which would need the driver's futures on the loop.
- The reason for the saturation at 0.93 cores, and the behavior of the pool under longer overload.
- The cause of the `backend_error` bursts. The counter exists now, and no burst has happened since.
- More than one service process.
- The notebook.

**What I Understood**

- Ask where the CPU goes before you optimize. Per-thread CPU time and a sampler said more in ten minutes than reading the code would have.
- Test an idea in isolation first. A 40-line script showed 0.153 against 0.070 ms before one line of the service changed.
- Fix the acceptance rule before the run, and compare against a second run of the same code.
- A number you cannot reproduce (a p99 between 21 and 68 ms) is not a metric. Use one that is stable.
- A floating tag moves without a commit, so pin it and test the pin.
- A sampler inside the process is a fallback when the OS blocks the profiler, and a process that is killed by a signal does not run `atexit`.
- A report that carries the wrong commit is a reason to write the limit down, not to edit the data.

**Takeaway**

One uvicorn process on one laptop now saturates at about 4,880 req/s with Redis instead of about 4,030, with 0.19 instead of 0.31 ms of CPU per request at saturation, because the read no longer hops to a worker thread. The p99 target of 25 ms held up to 4,500 req/s in this series. The README still shows the numbers from before until a fresh baseline is recorded. Open limits: one machine, one process, a saturation at 0.93 cores that I cannot explain, and base reports with the wrong commit.

---

## November 23, 2026

**FeatureForge | Cassandra Against Redis, Measured: Plain Tuple Rows, a Compare Tool, a Runner and the Serving Baselines**

The Cassandra reader got its numbers today. A benchmark that drives both backends showed that one process saturates at about 1,660 requests per second with Cassandra against about 4,000 with Redis. Reading plain tuple rows raised the Cassandra saturation to about 2,110. A compare script with a noise rule and a runner with presets and safety checks turned the measurement into a repeatable command. The baselines were recorded on a clean `main` and written down with their limits. At the end the docs lost six statements that these results had made stale.

**Commits Merged**

| PR | Commit | Message |
|---|---|---|
| #108 | `5ae169a` | bench: run the feature serving benchmark against Cassandra (ADR-016) |
| #109 | `d465dd5` | docs: benchmark the Cassandra serving reader against Redis (ADR-016) |
| #110 | `f4076ce` | bench: compare two benchmark reports with a noise rule (ADR-016) |
| #111 | `209da76` | perf: read serving rows as plain tuples from Cassandra (ADR-016) |
| #112 | `f6c102a` | docs: measure plain tuple rows for the Cassandra reader (ADR-016) |
| #113 | `5af38e1` | bench: set the comparison threshold to 10 percent and add make bench-compare (ADR-016) |
| #114 | `8989796` | bench: add a runner with presets and safety checks and a CI smoke job (ADR-016) |
| #115 | `19eb273` | docs: record the serving baselines of Redis and Cassandra after change 5 (ADR-016) |
| #116 | `1aa83e9` | docs: remove statements that the Cassandra reader and the benchmarks made stale |

PRs #105 to #107 were merged around midnight and are in the entry of Nov 22.

**Benchmark | Cassandra Against Redis on One Laptop (#108, #109)**

- Let the benchmark script start its own service against a second backend (`--backend cassandra`): 1,000,000 users with 2 features each, 5 entities per request, one uvicorn process with a 50 ms budget, open load from 4 client processes, 10 s warm-up, 30 s per run, 3 runs per rate, on a clean tree.
- Seeded Cassandra with 2,000,000 rows in 147 s, then ran `nodetool flush` and waited until no compaction was pending. Seeded Redis in 8 s.
- Redis held 3,000 req/s with a p99 below 10 ms in every run and reached 3,995 to 3,997 req/s at 4,000, with a queue (service p50 29 ms, 1.25 cores).
- Cassandra held 1,500 req/s and saturated at 1,662 to 1,674 req/s at 0.98 CPU cores. At saturation the service time was 72 ms p50 and 116 to 121 ms p99.
- Below the limit Cassandra had the higher tail at every rate: p99 of 12.0 to 15.7 ms against 6.5 to 8.0 ms at 500 req/s, and 40.2 to 46.6 ms against 4.5 to 7.5 ms at 1,500 req/s.
- CPU per request in the service at 1,500 req/s: 0.35 to 0.37 ms with Redis, 0.61 to 0.66 ms with Cassandra.
- Located the limit: the Cassandra container used 33 to 79 percent of one core, while the service process was at 0.98 cores. The ceiling is in the service process, not in the database.
- Read the failures: every count of not-ok entries was a multiple of 10 (5 entities times 2 features), so whole requests failed. That matches a reader that raises, and the reader is built that way.
- Wrote the limits next to the numbers: client and service share one machine, Cassandra is one node in Docker Desktop, Cassandra's own capacity was not measured, one service process only.

**Performance | Plain Tuple Rows from Cassandra (#111, #112)**

- Switched the row factory of the Cassandra session to plain tuples instead of named tuples.
- Measured it as an A/B on a clean tree, alternating base (`f4076ce`) and new (`209da76`) in two rounds, with 3 runs of 30 s at 1,500, 2,000, 2,250 and 2,500 req/s.
- Saturation went from about 1,660 to about 2,110 req/s (+27 percent). CPU per request fell by about 10 percent at 1,500 req/s and by 16 to 22 percent from 2,000 req/s. The p50 at 1,500 req/s fell from about 9 ms to about 3 ms.
- Did not claim the tail: the p99 at 1,500 req/s was 15.9 ms in round 1 and 42.8 ms in round 2 (base: 45.6 and 42.4), so the gain in the tail did not repeat.
- Tested two variants on a dirty tree and did not adopt them. Protocol version 4 instead of 5 changed the CPU by at most 6 percent, within the noise of two baselines. A switch interval of 1 ms was worse from 1,750 req/s on.
- Wrote down what I do not know: why the saturation point rose by more (27 percent) than the CPU per request fell (up to 22 percent).

**Tooling | A Noise Rule, a Threshold and a Runner (#110, #113, #114)**

- Wrote `scripts/compare_benchmarks.py`: it reduces the repeats of a rate to their median and marks a change as better or worse only when it is at least 10 percent and the ranges of the repeats do not overlap. With fewer than 3 repeats on one side it says inconclusive.
- Chose the threshold from data: two runs of the same code differed by 7 percent in the p50 near saturation. A second pair of runs of the base commit then showed no change at any rate at 10 percent (p50 differed by 4 percent, the highest achieved rate by 0.4 percent).
- Let each report state up to which rate it stays within the latency target (p99 at most 25 ms in every repeat, at most 0.1 percent of entries not ok, at least 99 percent of the rate achieved).
- Set the exit code to 1 only when the new report has not-ok entries beyond that budget where the base had none, or request errors where the base had none. Speed never changes the exit code. The script warns when the machine, setup or rates differ and when a report was measured on a dirty tree.
- Added `make bench-compare` and a runner, `scripts/run_serving_benchmark.py`, with two presets.
- `smoke` (2,000 users, 5 s per run, about 1 minute) only shows that the tool and the backend work and its numbers are not published.
- `record` (about 20 minutes) needs a clean working tree and only the services of the backend, because Kafka, Flink or Grafana change the result. It seeds fresh data, because the data expires after two hours. With Cassandra it flushes the table and waits for compaction, because compaction right after the seed had caused errors in the first runs.
- Added a CI job that runs the smoke preset against Redis.

**Baselines | Recorded on a Clean main (#115)**

- Recorded the baselines only after the runner was merged, on commit `8989796` with a clean tree. Everything measured before that was a preliminary before-measurement.
- Redis held 3,000 req/s with a p99 of at most 7.75 ms in every run. At 4,000 req/s it kept the rate (3,993 to 3,996) with a p50 of 35.0 to 37.5 ms.
- Cassandra held 1,500 req/s with a p99 of 16 to 23 ms, kept 2,000 req/s with a p99 of 69 to 216 ms, and saturated at about 2,090 req/s (2,085 to 2,098 at 2,500 req/s).
- Judged by the median of the runs, the p99 target of 25 ms held up to 3,000 req/s for Redis and at 500, 1,000 and 1,500 req/s for Cassandra.
- CPU per request from 2,000 req/s: 0.28 to 0.33 ms with Redis and 0.46 to 0.50 ms with Cassandra. That is about 1.5 times as much, and it was about 2 times before the tuple rows.
- Wrote down the bursts instead of hiding them: single runs had short bursts of `backend_error` with both backends (Redis at 1,000 req/s run 2: 400 entries, p99 39.3 ms; Cassandra at 500 req/s runs 1 and 2: 520 and 430 entries). The cause is unknown, Docker Desktop on macOS is a suspect, and the benchmark does not yet record the `error_type`.
- Changed the saturation figure in `STATUS.md` from 2,110 to 2,100 req/s, because the two series gave 2,107 to 2,118 and 2,085 to 2,098.

**Documentation | Six Stale Statements (#116)**

- Exported the whole project into one text file (283 files, and the number of sections matched the number of files Git knows) and checked the docs against it.
- Found six statements that were no longer true: the roadmap in `ARCHITECTURE.md` still listed a Cassandra backend and a serving service with load tests as planned, ADR-016 called the Cassandra measurement open, ADR-013 said the service does not read Cassandra yet, `STATUS.md` said the service still reads Redis only, its last-updated date was a day old, and it said the benchmark does not record statuses.
- Applied all six with one script that fails unless every pattern occurs exactly once and writes only after all of them matched.
- Found no keys or tokens. Compose holds only local defaults (a Postgres password for the Iceberg catalog, a Grafana admin default, anonymous viewer), which are documented as local only.

**Git | Cleaning Up After Squash Merges**

- Deleted the two merged branches and nine older ones, locally. `git branch -d` does not work after a squash merge, because the commits are rewritten.
- `gh` was not installed, so I used `git merge-tree --write-tree` to test whether merging a branch into `main` would change anything. If the result tree equals the tree of `main`, the content is already there.
- Matched four more branches by commit title in `git log main --grep`. One branch (replay idempotency) was not found by title, because the squash commit had a combined title of its two commits. `git log --diff-filter=A` on its test file found the commit that added it to `main`.
- The remote branches on GitHub are still there as a backup.

**Debugging | What Went Wrong on the Way**

- My first `grep` for two of the stale statements found nothing, because the prose in `STATUS.md` is hard-wrapped and a sentence runs over two lines. Whitespace-tolerant patterns (`\s+` between words) fixed it.
- I checked the key `entry_statuses` in a baseline JSON that was not on `main` yet, because #115 was not merged. I checked the benchmark script instead (it holds the key in three places).
- A comparison of an earlier recorded pair said that Cassandra is within the target at no rate and Redis only up to 500 req/s. A strict rule (every repeat must pass) turned single bursts of not-ok entries (950 and 400) into a verdict about the backend. The medians in the docs are the better summary, and I wrote that next to the table.
- I started the whole Compose stack after the comparison. A recorded run needs only the services of its backend, so I stopped Prometheus, Grafana, Kafka and Flink again before closing the day.

**What I Deliberately Skipped**

- The cause of the `backend_error` bursts: the benchmark has to count the `error_type` first.
- A longer warm-up after the seed, to see whether it avoids the bursts at the first rate.
- The write path: the cost of lightweight transactions with and without a concurrent writer.
- A profile of the Cassandra reader to see whether the partition reads, the driver or the row conversion take the CPU.
- A Cassandra-backed service in the Compose stack, and a deadline over the whole request.
- More than one service process.
- Deleting the old remote branches on GitHub.

**What I Understood**

- A baseline comes from a clean commit that is in `main`. A number from a dirty tree or from before the tool was merged is a hint.
- Measure the same code twice before you compare different code. The 7 percent difference between two identical runs set the threshold.
- A strict "every repeat must pass" rule and a median summary answer different questions. Know which one you read.
- When whole requests fail in multiples of the entries per request, the reader raised and did not return a partial result.
- A squash merge rewrites commits, so "merged" has to be checked by content or by title, not by ancestry.
- A limit that I cannot explain (+27 percent against up to 22 percent less CPU) goes into the docs as an open question.

**Takeaway**

In one process on one laptop, Redis holds 3,000 req/s with a p99 below 10 ms and saturates near 4,000, and Cassandra holds 1,500 req/s with a p99 of 16 to 23 ms and saturates near 2,100. Plain tuple rows gave Cassandra +27 percent. Open limits: bursts of `backend_error` without a known cause, no write-path numbers, and one machine, one node, one process.

---

## November 22, 2026

**FeatureForge | The Serving Read Path Runs on Redis or Cassandra Behind One Contract**

The feature serving service now reads through a `ServingReader`, with one reader per backend. The Redis reader moved behind the contract at a measured cost of about 1 percent of saturation, and a Cassandra reader answers from the same service. One end-to-end test runs a spec from raw events to the service answer on Cassandra with only `online.store` changed.

**Commits Merged**

| PR | Commit | Message |
|---|---|---|
| #99 | `8e61bc0` | ci: run the online store contract suite in the serving integration job |
| #100 | `9ceccc2` | feat: run a local Cassandra node and check the table schema and conditional writes (ADR-013) |
| #101 | `af9aabb` | feat: add CassandraSpecStore and run the store contract suite for both backends (ADR-013) |
| #102 | `3746261` | feat: let the materializer write to the online store that the spec names (ADR-013) |
| #103 | `25bd4b2` | docs: decide how the feature serving service reads from more than one backend (ADR-016) |
| #104 | `127378e` | refactor: read through a ServingReader and move the Redis read behind it (ADR-016) |
| #105 | `436a9c0` | docs: bring STATUS.md up to date and sort the open items of ADR-015 |
| #106 | `16f8a01` | feat: read from Cassandra in the feature serving service (ADR-016), merged around midnight on Nov 23 |
| #107 | `c668ebe` | test: run a spec from events to the service on Cassandra (ADR-013, ADR-016), merged after midnight on Nov 23 |

**Performance | Measuring a Refactor Against a Limit Set in Advance**

- Fixed the acceptance rule before measuring: the saturation point of one process may drop by at most 3 percent, which is about 3,910 requests per second.
- Measured before (`3746261`) and after (`54ae65f`) on a clean tree, with the same machine, the same method and the same rates: 2000, 3000, 4000, 4500 and 5000 requests per second, three runs of 30 seconds each, after a 10 second warm-up.
- Saturation of one process: 4,032 requests per second before, 3,988 after. That is minus 1.1 percent, and minus 0.5 percent without one slow run.
- CPU per request at 3,000 requests per second: 0.302 ms before, 0.287 ms after.
- Wrote down that differences below about 1 percent cannot be resolved with three runs per rate.
- Found one run at 2,000 requests per second with 1,850 not-ok entries and a p99 of 65 ms in the first after-run. The cause is unknown and it did not repeat in a second full run. I excluded it from the numbers, kept both raw JSON files in the repo and listed it as a known gap.
- Checked what the benchmark really hit: the metrics of the Docker container stayed at zero after eight minutes of load, because the benchmark starts its own uvicorn process on port 18080. Rebuilding the image was unnecessary.
- Ruled out key expiry as the cause: 2,000,001 keys with about 24 hours of TTL left, and the seed marker expires five minutes before the data.

> **Note: check what the benchmark really hit before you read its numbers.**
> Zero counters in the container I had just rebuilt showed that the load never reached it. The comparison stayed valid, because both runs used the code of their own commit, but I only knew that after I looked.

**Architecture | One Reader per Backend (ADR-016)**

- Wrote the decision first (#103): the service reads through a `ServingReader`, and the reader is chosen by `online.store`.
- Defined `ServingReader` with `fetch(plan)`, which returns one `RecordRead` per pair of spec and entity in the same order, and `ping()` for `readyz`.
- Made a reader raise when its backend fails and never return a partial result. The service turns the exception into `backend_error` for every entry of the request, and a wrong number of items is a `ProtocolError`.
- Built `RedisServingReader` with one `MGET` over all keys, and `FeatureServer.for_redis` to construct it. `FeatureServer(reader, specs)` takes any reader.
- Removed a test helper that read the private `_stores` of the server and built the key from namespace, version, name and entity instead.
- Moved `decode_read` into `store_common` so both backends decode the same way, and wrote a parity test against the Redis store for no payload, a valid payload, a broken payload and a payload of another entity.
- Went from 964 to 979 unit tests, and the 12 integration tests with the Toxiproxy fault tests stayed green.

**Cassandra | Write Path and Read Path**

- Wrote to Cassandra with a lightweight transaction: `INSERT ... IF NOT EXISTS` for a first value, `UPDATE ... IF payload = <value read>` for a replacement, at most 16 attempts, with serial consistency (#101).
- Let the materializer write to the backend that the spec names (#102), and proved it from Kafka to Cassandra in an integration test.
- Modelled the table with the partition `(entity_key, entity_value)` and the clustering column `feature`, so all features of one entity are one partition read.
- Read with one prepared statement `SELECT feature, payload ... AND feature IN ?` per entity, run concurrently with `execute_async`. Any failing query fails the whole request, because a partial result would depend on timing.
- Learned that a prepared statement binds a list to `IN ?`, while a simple statement needs a tuple. Preparing at construction also means a missing table fails at startup.
- Learned that the driver `timeout` is client-side: the node may keep working after the driver gave up, and the node has its own read timeout.
- Made `featureforge-serve` read the specs first and pick the reader from `online.store`. One process serves one backend, and specs that name different stores fail at startup.

**Testing | Reader Tests and the End-to-End Run on Cassandra**

- Wrote 15 unit tests with a fake session: one prepared statement and its consistency, other backends and composite keys rejected, one query per entity with the prefixes of all features, results in the order of the plan, separate queries for different entity keys, a failing query failing the request, undecodable payloads as error reads and `ping`.
- Wrote 4 integration tests against a real node that compare the reader with `CassandraSpecStore.read`, including a request over two features of one entity with the real `IN ?` binding.
- Ran the Redis end-to-end spec on Cassandra with a temporary copy that changes only `store: redis` to `store: cassandra`. The Flink job stayed unchanged and the materializer created the schema.
- Started `featureforge-serve` as a real process with `--cassandra-host` and asked it over HTTP: two entities came back `ok` with the hand-calculated count, one without a row came back `missing`.
- Found a real bug with the test: `ServiceMetrics` defaulted to `backend="redis"`, so a Cassandra service labelled its numbers as Redis. Fixed it in `main` and asserted `backend="cassandra"` through `/metrics`.
- Installed the Cassandra driver in the service image and checked it in the built image (version 3.30.1).

**What I understood**

- A refactor of a hot path needs a limit before the measurement, not after it.
- A reader that fails as a whole is simpler to reason about than partial results that depend on timing.
- Two backends need one shared decoder, or they drift apart in the error cases.
- A CI job that leaves a library out on purpose only protects the independence of the backends if the tests do not import across.
- An outlier without a cause belongs in the known gaps, not in the bin.

**Debugging | What Went Wrong on the Way**

- A patch script looked for `\\n` instead of `\n`, found no anchor and stopped without changing a file. Asserting that an anchor occurs exactly once before writing saved the file.
- `ruff` flagged `object()` as a default argument (B008). A module-level sentinel fixed it.
- A test for composite keys did not raise, because `keys` is a property derived from the field `entity`. I changed the source field and not the result.
- `ruff --fix` removed an import that I needed again for a later test.
- Two test files with the same name in `tests/unit` and `tests/integration` failed the full collection in CI with "import file mismatch". Locally I had run the two folders separately.
- The Cassandra CI job installs no `redis` on purpose. My integration test imported a unit test module that imports `RedisSpecStore`, and failed there. I reproduced it locally by setting `sys.modules["redis"] = None`.
- My first end-to-end version asked all entities with one reference time, and one value came back stale, because freshness is judged at request time.

**What I Deliberately Skipped**

- The load test against Cassandra and the cost of the lightweight transactions in the write path: the benchmark tool comes first as its own PR, then the measurement on a clean `main`.
- A Cassandra-backed service in the Compose stack.
- A budget as a deadline over the whole request instead of a timeout per call.
- Finding the cause of the 1,850 not-ok entries.
- A flamegraph of the serving hot path.

**Takeaway**

The serving read path now runs on Redis or Cassandra behind one contract. Moving the Redis read behind it cost about 1 percent of saturation, inside the 3 percent limit, and an end-to-end test proves that the same spec works on Cassandra from raw events to the service answer. Open limits: no load numbers for Cassandra yet, no deadline over the whole request, and one unexplained run with 1,850 not-ok entries.

---

## November 21, 2026

**FeatureForge | The Feature Serving Service Is Built, Measured and Observable**

One service answers feature lookups from Redis with an explicit status per value. It has a reproducible load test, two measured optimizations, a container, metrics and a dashboard. The online store is now a contract that a second backend can implement.

**Commits Merged**

| PR | Commit | Message |
|---|---|---|
| #89 | `5f763a7` | test: drill a stopped and a slow Redis behind Toxiproxy for the feature service (ADR-016) |
| #90 | `26c9a8f` | feat: add an open-load benchmark for the feature serving service (ADR-016) |
| #91 | `20b3da0` | docs: record the first feature serving baseline (ADR-016) |
| #92 | `b4f0306` | docs: update STATUS.md with the feature serving baseline and its limits (ADR-016) |
| #93 | `ab6b3e5` | perf: parse each spec expression once and check text with one regex (ADR-016) |
| #94 | `c400c3c` | perf: compile spec expressions once and decode records with a per-spec decoder (ADR-016) |
| #95 | `a9dc5bc` | feat: run the feature service as a container in the Compose stack (ADR-016) |
| #96 | `1178526` | feat: export lookup latency and entry status metrics from the feature service (ADR-016) |
| #97 | `d3ee450` | feat: add Prometheus and a Grafana dashboard for the feature service (ADR-016) |
| #98 | `f6edc82` | feat: add the OnlineStore protocol, a store factory and a backend contract suite (ADR-013), merged at 00:03 on Nov 22 |

**Performance | Measuring a Service Under a Fixed Request Rate**

- Ran an open-load benchmark: requests arrive at a fixed rate, whether or not the service keeps up, and latency counts from the time a request was due.
- Reported p50, p95, p99 and p99.9 together with achieved rate, errors, not-ok entries and CPU cores of server and client.
- Repeated every rate three times and wrote the raw runs to a JSON file with the commit and a dirty flag.
- Fixed the rule for excluding a run before measuring: a run with a service p50 above 35 ms counts as a machine slowdown.
- Compared before and after on a clean tree, with the same machine, the same method and the same rates.
- Measured what the metrics cost: the saturation of one process fell from about 4,140 to about 4,020 requests per second (about 3 percent), inside the limit of 5 percent I had set up front.
- Saw that 4,000 requests per second is now at the knee: before, three of three runs kept up, after, one of three.
- Found three of 36 runs at 4,000 requests per second or more that fell to about 85 percent of the capacity, with a service p50 near 38 ms. The cause is unknown and written down as a limit.

**Observability | Prometheus Metrics and a Grafana Dashboard**

- Exported a latency histogram per backend, a counter per entry status (`ok`, `missing`, `stale`, `backend_error`) and a counter per request outcome.
- Bound the counters once so that a lookup increments at most four of them.
- Gave each app its own registry. A test that imports Feast sets `PROMETHEUS_MULTIPROC_DIR`, and `prometheus_client` then shares counter values between registries. The test module resets the value class.
- Pinned Prometheus `v3.16.0` and Grafana `13.3.1` in Compose and bound both ports to `127.0.0.1`.
- Provisioned the data source and the dashboard from files in the repo, so the dashboard survives a container rebuild.
- Scraped the service that the benchmark starts on the host through `host.docker.internal`, so the dashboard shows a live benchmark run.
- Read quantiles with `histogram_quantile` and learned that Prometheus interpolates inside a bucket, so a p99 between 2.5 and 5 ms is an estimate.
- Learned what the latency panel measures: the time inside the lookup, without HTTP parsing, validation, the wait for a thread and the response. That is why it is lower than the benchmark's service time.

> **Note: a benchmark with the stack open is a demonstration, not a measurement.**
> With Prometheus, Grafana and a browser running on the same laptop, the tail at 3,000 requests per second got worse: p99 6.88 and 20.44 ms against 5.80 to 9.16 ms in the clean runs, p99.9 21.03 and 115.56 ms against 11.82 to 15.19 ms. These are two single runs, a hint and not proof. The rule: stop the stack before a run that is meant to be recorded.

**Architecture | One Contract for Every Online Store**

- Wrote the `OnlineStore` protocol with `read` and `write` using `typing.Protocol`, and a factory that returns the store for `online.store`.
- Moved the materializer to the factory and left the serving read path untouched, so the hot path needed no new benchmark.
- Turned the Redis store tests into one contract suite that runs once per backend: round trip, newer window, corrections, incomparable vectors, a record for another feature, replay, concurrent writers and expiry.
- Tested expiry through a short TTL and not through Redis commands, so the same test works for Cassandra later.
- Bounded the concurrent writer test with a proof: every failed `WATCH` attempt means another writer succeeded, so eight writers need at most seven retries, below the limit of 16.
- Wrote the open question into ADR-013: the service reads Redis with one `MGET` and needs its own reader before it can run on Cassandra.
- Checked that `cassandra-driver 3.30.1` installs and imports on Python 3.13. That only shows the import works, a connection comes with the real node.

**What I understood**

- A latency number without a load model, a run count and a rule for bad runs is not a result.
- A change that touches the hot path needs a before and after measurement, even if it only adds metrics.
- A contract suite is worth more than a second implementation without one: it decides what both stores must do.
- Writing a limit down early is cheaper than explaining it in an interview later.

**Debugging | What Went Wrong on the Way**

- `zsh: no matches found: --include=*.py`: zsh expands the `*` before `grep` runs, so the pattern needs quotes.
- Three integration tests timed out after 76 seconds with `Connection refused` on port 9092: Kafka was simply not running. The failure was in the environment, not in the refactoring.
- A unit test failed after the move to the factory because it asserted the old call signature. The assertion, not the code, was outdated.
- A link in `STATUS.md` pointed to an ADR file name I had guessed. I now check `ls` before I write a link.

**Takeaway**

The serving service now has a reproducible load test, two measured optimizations, a container, metrics and a dashboard. The cost of the metrics is measured (about 3 percent of saturation, within the 5 percent limit), and the online store is a protocol with a contract suite that a second backend must pass. Open limits: the unexplained slow runs at 4,000 requests per second or more, and a Cassandra reader for the service that does not exist yet.

---

## November 20, 2026

**FeatureForge | The Feature Serving Service Now Has a Measured Baseline (ADR-016)**

Today 15 PRs (#78 to #92) went into `main`, all with green CI. The serving service (ADR-016) got its tests, its failure drills and its first load benchmark. The numbers are documented with their limits.

| PR | Type | Commit | Topic | CI |
|---|---|---|---|---|
| [#78](https://github.com/oster-dev/featureforge/pull/78) | docs | [`7f36b8d`](https://github.com/oster-dev/featureforge/commit/7f36b8d) | State only what is proven in the README head, show the event fact store | ✅ |
| [#79](https://github.com/oster-dev/featureforge/pull/79) | docs | [`3b3707e`](https://github.com/oster-dev/featureforge/commit/3b3707e) | Describe work by topic instead of plan numbers | ✅ |
| [#80](https://github.com/oster-dev/featureforge/pull/80) | docs | [`8d33741`](https://github.com/oster-dev/featureforge/commit/8d33741) | Label the streaming migration log by topic and PR | ✅ |
| [#81](https://github.com/oster-dev/featureforge/pull/81) | test | [`59980a3`](https://github.com/oster-dev/featureforge/commit/59980a3) | Compare the Flink windows with the event table evaluation (ADR-015) | ✅ |
| [#82](https://github.com/oster-dev/featureforge/pull/82) | test | [`cddbf7d`](https://github.com/oster-dev/featureforge/commit/cddbf7d) | Compare the Redis value with the event table evaluation for duplicate and invalid input (ADR-015) | ✅ |
| [#83](https://github.com/oster-dev/featureforge/pull/83) | docs | [`cdcddc7`](https://github.com/oster-dev/featureforge/commit/cdcddc7) | Record the writer and Flink parity test in ADR-015 | ✅ |
| [#84](https://github.com/oster-dev/featureforge/pull/84) | docs | [`0176e66`](https://github.com/oster-dev/featureforge/commit/0176e66) | Name the spec-driven path as the platform and Feast as batch path v1 | ✅ |
| [#85](https://github.com/oster-dev/featureforge/pull/85) | docs | [`51f0058`](https://github.com/oster-dev/featureforge/commit/51f0058) | Describe the status by topic and drop plan-stage wording | ✅ |
| [#86](https://github.com/oster-dev/featureforge/pull/86) | docs | [`4bdc49b`](https://github.com/oster-dev/featureforge/commit/4bdc49b) | Add ADR-016 for the feature serving service | ✅ |
| [#87](https://github.com/oster-dev/featureforge/pull/87) | feat | [`b45ad00`](https://github.com/oster-dev/featureforge/commit/b45ad00) | Feature serving service with status per value and one round trip (ADR-016) | ✅ |
| [#88](https://github.com/oster-dev/featureforge/pull/88) | test | [`6294466`](https://github.com/oster-dev/featureforge/commit/6294466) | Serve features from a real Redis, check status, expiry and one MGET (ADR-016) | ✅ |
| [#89](https://github.com/oster-dev/featureforge/pull/89) | test | [`5f763a7`](https://github.com/oster-dev/featureforge/commit/5f763a7) | Drill a stopped and a slow Redis behind Toxiproxy (ADR-016) | ✅ |
| [#90](https://github.com/oster-dev/featureforge/pull/90) | feat | [`26c9a8f`](https://github.com/oster-dev/featureforge/commit/26c9a8f) | Open-load benchmark for the feature serving service (ADR-016) | ✅ |
| [#91](https://github.com/oster-dev/featureforge/pull/91) | docs | [`20b3da0`](https://github.com/oster-dev/featureforge/commit/20b3da0) | Record the first feature serving baseline (ADR-016) | ✅ |
| [#92](https://github.com/oster-dev/featureforge/pull/92) | docs | [`b4f0306`](https://github.com/oster-dev/featureforge/commit/b4f0306) | Update STATUS.md with the baseline and its limits | ✅ |

**Docs | README, STATUS and Plan Wording (#78 to #80, #84, #85)**

- The README head now states only what is proven and shows the event fact store.
- Work is described by topic instead of plan numbers, in the status and in the streaming migration log.
- The spec-driven path is named as the platform, Feast as batch path v1.

**Streaming | Parity Between the Writer, Flink and Redis (#81 to #83)**

- Compared the Flink windows with the evaluation on the event table.
- Compared the Redis value with the event table evaluation for duplicate and invalid input.
- Recorded the writer and Flink parity test in ADR-015.

**Serving | Service, Tests and Failure Drills (#86 to #89)**

- Wrote ADR-016 first, then the service: one status per value and one round trip to Redis.
- Tested against a real Redis: status, expiry and a single `MGET`.
- Drilled a stopped and a slow Redis behind Toxiproxy: the service answers `backend_error` within the budget and recovers when Redis returns.

**Benchmark | Open-Load Test and First Baseline (#90 to #92)**

- The generator sends requests at fixed times from several client processes. Latency counts from the due time, so a slow service shows its queue in the numbers instead of slowing the clients down.
- Each request asks for 2 features for 5 users, 10 entries, with Zipf-like access over 1,000,000 users in Redis.
- The report states latency from the due time, service time from the actual send, errors, entries that are not ok, CPU of service and clients, package versions, Redis version and git state.
- Three PRs on purpose: the tool (#90), the baseline run on a clean `main` (#91), the status (#92).

**Result: baseline on one laptop (Apple M4 Pro, one uvicorn process, Redis 7.4.12 in Docker Desktop)**

| Target req/s | Achieved req/s | p50 ms | p99 ms |
|---|---|---|---|
| 100 | 100 | 8.45 to 8.93 | 17.5 to 26.0 |
| 500 | 500 | 3.18 to 3.61 | 12.8 to 19.5 |
| 1000 | 1000 | 1.55 to 1.66 | 10.5 to 14.8 |
| 2000 | 2000 | 1.12 to 1.38 | 9.6 to 13.0 |
| 3000 | 2999 | 2.60 to 3.34 | 19.1 to 28.8 |
| 4000 | 3250 to 3256 | 3.5 s | 6.8 s |
| 6000 | 2816 to 3264 | 13 to 16 s | 24.9 to 33.6 s |

- From 500 to 2000 req/s the p99 stayed below 20 ms in every run.
- One process saturates at about 3,250 req/s. Above that the queue grows and the latency from the due time reaches seconds, while the service time stays near 36 ms (p50) and 55 ms (p99).
- No request errors in any run.

**What I understood**

- With open load, a queue becomes visible in the latency. A test that waits for each answer before sending the next hides it.
- The p99 target of at most 25 ms from 500 to 2000 req/s is a target, not a commitment. It holds in every run, but not at 100 req/s in one run (26.0 ms).
- A run is only a baseline if the code is committed and the tree is clean. The first run came from uncommitted code, so I repeated it on `main` and checked `dirty: false` in the JSON.
- The environment matters: I repeated one run with `caffeinate -dimsu` on AC power after the display went to sleep during it. Two runs show how much the same machine can differ at low load (p50 at 100 req/s: 4.7 to 8.9 ms).
- The 50 ms budget is the Redis client's socket timeout, per operation. It is not an end-to-end deadline for a request.
- A few requests hit this timeout and came back as `backend_error` (40 entries at 100 req/s in one run, 80 entries at 4000 req/s in the second run). The cause is not known.

**Relevance to Core Goal**

Feature serving is the online half of a feature store, and its latency under load is the number a platform team is asked for. Knowing how to measure it honestly (open load, due-time latency, clean commit, stated limits) matters as much as the number itself.

**What I Deliberately Did Not Do**

- No optimization before the baseline. Tool, baseline and optimizations stay in separate PRs, each with a before and after measurement and a parity test.
- No "low-latency" claim in the README. It says "measured on one laptop" and links to the limits.

**What Comes Next**

1. Profile the service with `py-spy` to see where one process spends its 1.2 CPU cores.
2. Choose the first optimization from the profile (`uvicorn[standard]` or the response without a Pydantic model).
3. Find out why some Redis calls exceed 50 ms (Redis latency monitor, AOF, Docker Desktop).
4. Run the service as a container in the Compose stack, for the demo video and the quickstart.

**Takeaway**

The serving service has tests against a real Redis, failure drills for a stopped and a slow Redis, and a baseline measured with open load on a clean commit. One uvicorn process holds a p99 below 20 ms from 500 to 2000 req/s and saturates at about 3,250 req/s. The numbers come from one laptop, and the cause of the occasional 50 ms timeouts is still unknown.

---

## November 19, 2026

**FeatureForge | WP2: Loaders, the Iceberg Event Fact Store and Snapshot-Pinned Datasets (ADR-014, ADR-015)**

Ten PRs landed on `main` today. The two dataset loaders of ADR-014 close the read side of the training datasets. ADR-015 then went from a proposal to a tested path: Kafka, validated events, an Iceberg fact table, and training datasets that read the table at a pinned snapshot and can be rebuilt at that snapshot. The benchmark found a real limit (the append gets slower with the number of data files), and the plan for the table maintenance is written down for tomorrow. Every merged PR showed green checks; one failure on the first ADR-015 run disappeared after a re-run.

| PR | Commit | What |
|----|--------|------|
| #68 | `b59be75` | Training dataset loader (ADR-014) |
| #69 | `bda7aab` | Arrow batch loader and its benchmark (ADR-014) |
| #70 | `f297f12` | Docs: ADR-015 proposed for the Iceberg event fact store |
| #71 | `9303f5d` | Event fact table contract |
| #72 | `e5971a4` | Idempotent event append with identity conflicts |
| #73 | `c0a079b` | Event writer that appends validated Kafka events |
| #74 | `24d0340` | `event_time` datasets read from the event table at a pinned snapshot, ADR-015 accepted |
| #75 | `2476fd3` | Rebuild a dataset at a chosen snapshot with `--events-snapshot-id` |
| #76 | `bb5d4ef` | Benchmark for the event append |
| #77 | `2535382` | `--max-batch-seconds` for the event writer |

**Training Datasets | The Two Loaders (#68, #69)**

- `load_training_dataset` reads a dataset directory written by `build-training-dataset` into a pandas frame.
- `open_training_batches` reads the same directory as Arrow record batches, with a default batch size, for training code that must not hold the whole dataset in memory.
- `scripts/benchmark_training_loaders.py` writes a synthetic dataset in the layout of `build-training-dataset` and reads it with each loader in its own process.
- It reports the time to the first batch, the rows per second and the peak memory the read adds (defaults: 5 million rows, 30 days, 3 repeats).
- The operating system caches the files, so the numbers describe a warm read. The pandas loader also sorts the rows by key, which the Arrow loader does not do, so the two are not a like-for-like comparison.

**Event Fact Store | Table Contract (#71)**

- The facts live in `facts.interaction_events`, partitioned by `day(event_time)`, with an `ingested_at` column next to the event payload.
- `ensure_event_table` creates the table, `check_event_table` compares the schema and the partition spec with the expected signature and raises `EventLogSchemaError` on a difference, and `open_event_table` opens an existing table and never creates one.
- The distinction matters for read commands: a read must not create a table as a side effect, the same lesson as `table_exists` for the history on November 18.
- `pinned_events_snapshot_id` returns the current snapshot and fails on an empty table.

**Event Fact Store | Idempotent Append (#72)**

- `EventLog.append` first removes repeated ids inside the call and fails if two copies of an id carry different payloads.
- It then refreshes the table, looks up the stored rows for the incoming ids with an `In("event_id", ...)` filter and appends only the ids it does not hold yet. It returns the number of rows added.
- The first row of an id wins and keeps its `ingested_at`.
- The same id with another payload (`ingested_at` excluded) raises `EventIdentityConflict` for the whole call and writes nothing.
- The check and the append are not atomic, so the rule is one writer per table.

**Streaming | Event Writer (#73)**

- The writer reads a raw topic in its own consumer group with auto commit off and starts at the committed offset, or at the low watermark when nothing is committed.
- `consume_batch` is the part that needs no Kafka: it validates every payload, appends the valid events and counts what happened to every payload. Rejected payloads are counted, not stored.
- The offset of a batch is committed only after the append. A re-read after a crash then adds nothing, because the append is idempotent.
- A bounded run stops at the high watermark, an unbounded run keeps polling and flushes a partial batch when the topic is idle.
- The batch size defaults to 1,000, and the offset commit is the helper that `materialize_spec` already uses.

**Training Datasets | Snapshot-Pinned Events (#74)**

- `build-training-dataset --mode event_time --events-root` pins the snapshot that is current at the start and records the table and the snapshot id in the manifest under `events`.
- `read_events` (new `events_spark.py`) reads the table at one snapshot and casts it to the frame of the JSONL path, so columns, order and types are equal.
- A dataset from the table equals the dataset from the same JSONL events, and an append after the pin is not visible at the pin.
- A missing or empty table fails and creates nothing. Exactly one of `--events` and `--events-root` is required, and `--events-root` is rejected in mode `published_as_of`.
- A JSONL dataset has no `events` block, so existing manifests do not change.
- The PR changed 11 files (428 insertions, 13 deletions): `cli.py`, `training_dataset.py`, `event_log.py`, the new module, and the tests `test_cli_training_dataset.py`, `test_events_spark_read.py` and `test_event_log_read.py`.
- ADR-015 changed from "Nothing is implemented" to Accepted with the open items listed. ADR-014 now says that the table path records the snapshot id where the JSONL path has only the open content hash. README and STATUS list the event fact store as delivered, with its limitations.

**Training Datasets | Rebuild at a Chosen Snapshot (#75)**

- The manifest named a snapshot, but the command could not be told to use it, so a dataset could not be rebuilt.
- `require_events_snapshot(table, snapshot_id)` returns the chosen snapshot if the table has it, the current one if none is given, and fails for an unknown id.
- `--events-snapshot-id` rebuilds a dataset at the recorded snapshot after the table grew: manifest and frame equal the first run, and the dataset at the latest snapshot differs, so the append mattered.
- An unknown id exits with 1 and writes nothing. The option needs `--events-root`.

**Performance | Benchmark of the Event Append (#76)**

- `scripts/benchmark_event_append.py` fills the table (one append per day) and measures `EventLog.append` for 1,000 new events and for 1,000 events the table already holds.
- The lookup filters only by `event_id`. Random UUIDs cannot be pruned, so the lookup read every data file.

| Rows | Data files | Files read by the lookup | 1,000 new events, median |
|-----:|-----------:|-------------------------:|-------------------------:|
| 999,990 | 30 | 30 | 0.14 s |
| 100,000 | 100 | 100 | 0.40 s |
| 99,900 | 300 | 300 | 1.18 s |

- The cost follows the number of files (about 4 ms each), not the number of rows. 100,000 and 1 million rows in 30 files took the same time.
- The duplicate column was not clean: at 300 files it was smaller than the new column. I could not explain it, so it is not part of the conclusion.
- Nothing is measured beyond 300 files, so a larger count is an extrapolation. Extrapolated writer capacity is about `250,000 / files` events per second.
- Decision: no filter on `event_time` in the lookup. It would prune partitions, but an event id that comes back with another time would no longer be found, which is the identity conflict the append must catch.

**Streaming | Why the Idle Flush Creates Small Files (#77)**

- The writer flushes a partial batch at the first idle poll, so every pause of one second writes its own append and its own file.
- Modelled with Poisson arrivals (a model, not a measurement): about `86400 · λ · e^(−λ)` idle flushes per day plus `86400 · λ / 1000` full batches.

| Rate | Data files per day (model) |
|-----:|---------------------------:|
| 0.1 events/s | about 7,800 |
| 1 event/s | about 31,900 |
| 10 events/s | about 900 |
| 100 events/s | about 8,640 |

- Low rates are worse than high rates: at 1 event per second nearly every pause writes a tiny file.
- When the writer falls behind, the idle flush stops by itself and the batches fill to 1,000, but the throughput drops with the file count.
- `--max-batch-seconds` (default 0 keeps today's behaviour) writes a partial batch on an idle poll only after its oldest event has waited that long. A default of 1 would have been worse: at 10 events per second it would flush every second.
- The decision is a pure function, `idle_flush_due`, with a unit test. The loop keeps its default behaviour under the existing Kafka test. That the loop really waits for a larger value is not covered, because it needs real time.
- There is no demo producer in `src` or `scripts`, only producers in tests, so the file growth is a property of the design and not an observed problem yet.

**Iceberg | Table Maintenance (Research for ADR-016)**

- Streaming ingestion creates many small files. The fix is compaction with the Spark procedure `rewrite_data_files`.
- PyIceberg does not do compaction or orphan file cleanup at the time of writing, so this belongs to Spark, which is already in my stack (PySpark 3.5.9).
- PyIceberg writes fast appends, so the manifest count grows too and `rewrite_manifests` becomes relevant.
- Compaction alone keeps the old snapshots readable. `expire_snapshots` removes them and would silently break the reproducibility that the manifests promise.
- Tags are named references to a snapshot with their own retention and protect it from expiry. PyIceberg 0.12.0 has `create_tag`, `remove_tag` and `create_branch`.
- A rewrite conflicts with a writer that appends to the same partition, so compact past days only and use partial progress.
- Order: compaction, then snapshot expiry, then orphan files with a 3 day safety window and a dry run first. The sources do not agree on the order and I follow the majority.

**Testing, CI & Git | What I Learned**

- The cost of an append in Iceberg is driven by the number of files, not by the number of rows. I expected rows to matter and the benchmark showed otherwise.
- A decision that depends on time belongs in a pure function. `idle_flush_due` could be tested without Kafka.
- Chaining Ruff, mypy, the tests, the commit and the push with `&&` means a red step stops the push.
- Patch scripts that assert each anchor matches exactly once wrote nothing when one anchor was wrong, which made a day of documentation changes safe.
- Before the CLI tests the state was Ruff, mypy, 45 unit tests and the Spark snapshot test green. Six new CLI integration tests then ran together with the three existing ones, nine in total.
- `git branch -d` warns "not yet merged to HEAD" after a squash merge, because the squash commit has a different hash. The warning is harmless once the PR is merged and `main` is pulled.
- `mypy` still checks only `src`, so tests and scripts are covered by Ruff only.

**Relevance to Core Goal**

A table that is correct but slows down with every commit is not production ready, and a dataset that cannot be rebuilt is not a feature store. Today's work gives both: facts that arrive exactly once, datasets that record and can replay their snapshot, and a measured limit with a written plan. Compaction, snapshot expiry and the link between snapshots and reproducible training data are core work of a Data & Feature Infrastructure engineer. Measuring the limit before fixing it, and refusing the fast filter that would weaken the identity guarantee, is the kind of decision this role needs.

**What I Deliberately Skipped**

- Compaction itself. ADR-016 for the maintenance of the event table comes first.
- The parity test between the event writer and the Flink path on the same events.
- A lag metric for the writer (end offset minus committed offset).
- Anything beyond 300 files in the benchmark, and an explanation of the duplicate column.
- A test that the writer loop waits for a larger `--max-batch-seconds`.
- A demo producer, so the writer has only been run bounded in tests.

**Takeaway**

The event fact store is delivered from the table contract to snapshot-pinned datasets that can be rebuilt at a recorded snapshot, next to the two loaders of ADR-014. The append costs about 4 ms per data file, measured up to 300 files, and the writer can now hold partial batches to write fewer, larger files. Open decision for tomorrow: should a dataset run write a tag on its pinned snapshot? It guarantees reproducibility per dataset, but it changes table metadata and breaks the earlier rule that a dataset run leaves the table unchanged.

---

## November 18, 2026

**FeatureForge | WP2: Training Datasets from Features and Labels, End to End**

Both modes of ADR-014 (event time and published-as-of), the proof that Redis and `published_as_of` agree, and a command line entry point are on `main`. The CI run of the last PR was green.

| PR | Commit | What |
|----|--------|------|
| #59 | `c2c15a8` | ADR-013 for the online store protocol and a Cassandra backend (decision only) |
| #60 | `fa0dade` | ADR-014 for training datasets from features and labels |
| #61 | `cd8ff57` | Event-time training dataset |
| #62 | `a05be67` | Published-as-of mode with a pinned history snapshot |
| #63 | `98c10c4` | CI runs the published-as-of and dataset integration tests |
| #64 | `55d490d` | All documents brought up to date |
| #65 | `2e6e1c2` | Parity test between Redis and `published_as_of` |
| #66 | `03b1cc0` | Docs: parity test marked as done |
| #67 | `dfa7d1f` | `build-training-dataset` command |

**Training Datasets | ADR-014 in Two Modes**

- Event time: features come from events over `(t - size, t]`, the label from events over `(t, t + horizon]`, and a label is never null.
- An observation with an incomplete label window is excluded and counted.
- The dataset is written as Parquet partitioned by the UTC day, and the manifest is written last, so a directory without `_manifest.json` is not a dataset.
- Published-as-of: a Spark join reads the history at a pinned snapshot, adds status columns and records the snapshot ids in the manifest.
- The Python `published_as_of` stays the oracle that the Spark join is checked against.
- Full test run after #61: 798 passed in 561.60 s.

**Online/Offline Parity | Redis vs `published_as_of` (#65)**

- `published_at` is the wall-clock time the materializer stamps after a `written` result, so time travel needs two bounded runs with an `as_of` taken between them.
- After run 1, Redis and the oracle agree on the counts and the observation time.
- Before run 1, the oracle returns `not_published`, never a value.
- After run 2, Redis holds 3 while `as_of` from between the runs still returns 2.
- The test sits in a file that `scripts/ci/run_flink_integration.sh` already runs, so no CI entry was needed.

**CLI | `build-training-dataset` (#67)**

- Takes feature specs, a label spec, events and observations as JSONL, a mode, `--data-end` and a new output directory.
- Exit codes follow `backfill-spec`: 0 ok, 1 invalid input or no complete label window, 2 a file or the history root is missing or PySpark is not installed.
- Mode `published_as_of` pins the current snapshot of every feature and records it under `history` in the manifest.
- Never overwrites an output: the second run prints `output already exists` and exits with 1.
- `HistoryTable` calls `ensure_table`, which creates a missing namespace and table, so a read command has to check `table_exists` first.

**Mutation Probes | Does the Test Really Test Something**

| Change | Expected | Result |
|--------|----------|--------|
| Day partition shifted by one day | Only the manifest test fails | 1 failed, 11 passed |
| `published_at > as_of` filter replaced by `if False:` | Parity test fails | Failed at the `not_published` check |
| `table_exists` guard replaced by `if False:` | CLI test for a missing table fails | Failed: the table was created and the message was "has no snapshot" |

**Testing & CI | What I Learned**

- `spark.jars.packages` only counts for the session that starts the JVM. A unit test with a plain Spark session ran first in the same pytest process, and the Iceberg test then failed with `DATA_SOURCE_NOT_FOUND`. Run alone, both files passed.
- A new integration module runs in CI only if it is in the pytest list and in `required_suites` of the report check.
- The report check prints `len(cases)` and has no fixed count, so a new test needs no number changed.
- `mypy` has `files = ["src"]`, so tests are not checked. Running it on a single test file gave `import-untyped` errors that CI never sees.

**Relevance to Core Goal**

A dataset that records its pinned history snapshot, its exclusion counts and its columns in a manifest is reproducible and auditable. That is the contract between a feature platform and the training code that reads from it. Proving that the online value equals the offline value at the same time is the core correctness claim of a feature store.

**Takeaway**

Training datasets can now be built end to end in both modes, with a manifest that records snapshots, exclusions and columns, and a command line entry point. Redis and `published_as_of` are shown to agree for one entity over two runs. Three mutation probes failed in the expected places. TTL expiry, several entities, the training loader and the Iceberg offline store remain open.

---

## November 17, 2026

**FeatureForge | WP2: Nine PRs Merged in One Day (#50–#58), the Label Side of the Platform**

Today `main` moved to `f9c30c0`. Every commit is signed (Verified). The day built the label side of the platform: ADR-012, the label spec, an exact reference and a Spark evaluation that matches it. Along the way it added the Spark backfill from the feature spec, a PostgreSQL catalog for the history table, a deterministic simulator and mypy in CI. The full suite grew from 747 to 769 to 786 tests.

| PR | Commit | Change | CI |
|----|--------|--------|----|
| #50 | `9c83d93` | feat: add a spec-driven Spark backfill with parity to the spec reference | 5/5 ✓ |
| #51 | `405f2b1` | feat: add `backfill-spec` to write spec-driven Spark backfills as Parquet | 5/5 ✓ |
| #53 | `23c2e3b` | docs: add ADR-012 for label specs | 5/5 ✓ |
| #52 | `eee8255` | feat: add a PostgreSQL catalog profile for the history table in Docker Compose | 5/5 ✓ |
| #54 | `e605399` | feat: add a deterministic behavioral simulator for interaction events | 5/5 ✓ |
| #55 | `421c1bb` | chore: add mypy to the dev tooling, fix type errors, run it in CI | 5/5 ✓ |
| #56 | `bc15dda` | feat: add the LabelSpec model, loader and `validate-label-spec` (ADR-012) | 5/5 ✓ |
| #57 | `a6f0ffc` | feat: add the exact label reference evaluation for ADR-012 | 5/5 ✓ |
| #58 | `f9c30c0` | feat: add the Spark label evaluation with parity to the reference (ADR-012) | ⏳ |

**FeatureForge | Labels: Window, Reference and Spark Parity**

- A label looks forward: its window is `(t, t + horizon]`, the mirror of the feature window `(t - size, t]`. An event at `t` belongs to the features and never to the label. That is the leakage rule ADR-012 carries.
- A window with `t + horizon > data_end` is unknown, not false. Such observations are excluded and counted in `excluded_incomplete`. A window ending exactly at `data_end` is complete.
- A complete window without events gives `false` for `exists` and `0` for `count`, never null. This differs from the feature backfill, where a missing rate is null.
- Identity conflicts are checked across all input events before any filtering. `ingested_at` is not part of the identity, so a redelivery with a later `ingested_at` counts once.
- The reference (`evaluate_labels`) is the oracle. The Spark evaluation (`backfill_labels`) must return the same values for the same input, including the excluded count.
- A repeated observation gives a repeated value in the reference. Spark would collapse it with `groupBy`, so every observation gets a row id before the join and the aggregation groups by it.

**FeatureForge | Tests That Can Fail**

- A test that passes on the first run proves nothing until it can fail. I changed one comparison at a time and checked which tests turned red.
- Window start `>` to `>=` and `data_end` `<=` to `<` each made nine tests fail. The hand-calculated boundary tests name the broken rule, and the parity tests catch it as well.
- The parity test checked its own data. The first random world had 5 users and almost every window held an event, so all values were true. The sanity assertions failed and showed that the test could not tell false from unknown. With 60 users, windows are empty in roughly one case in six.
- Spark `collect()` returns naive timestamps in the local time zone of the Python process. The tests compare `unix_micros` integers instead.

**Git and Shell**

- Create the branch before the first commit. I nearly committed on `main` and caught it before pushing.
- macOS `sed -i` needs an empty backup argument and read my expression as the suffix. A short Python replacement with `assert text.count(old) == 1` is portable and fails loudly if the line moved.
- Commit before a mutation probe. `git checkout` cannot restore a file that was never committed.
- `pytest | tail` shows nothing until the end. The full suite takes about nine minutes because the integration tests run Flink, Kafka and Redis in Docker. Low CPU on the host and no `java` process looked like a hang, but the JVM lives in the container. `docker ps` showed the recreated taskmanager. `tee` shows the progress live.
- A squash merge makes `git branch -d` warn that the branch is not merged. The content is on `main`.

**What I Deliberately Skipped**

- A CLI command to run label backfills.
- Extracting the shared identity check from reference and Spark into one function.
- Any claim about label quality on real data. The sources are still synthetic.

**What Starts Tomorrow**

1. The training dataset: features from `(t - size, t]` as published at `t`, joined with the label from `(t, t + horizon]` for the same observation.
2. An ADR for that join before the code.

**Relevance to Core Goal**

A feature platform is only as good as its training data. Features that look backward, labels that look forward and an exact rule for what counts as unknown are what keeps leakage out of that data. A Spark evaluation that matches an exact reference, with tests that were shown to fail when a boundary moves, is the evidence a platform team can trust.

**Takeaway**

The label side now has a spec, an oracle and a Spark implementation that must match it. The boundary rules are pinned by tests that fail when a rule is broken. PR #58 was still waiting for CI at the end of the day, so confirm it is green. Label quality on real data remains unproven because the sources are synthetic.

---

## November 16, 2026

**FeatureForge | WP1 Completed, WP2 Started: From Declarative Specs to Recorded Availability**

A YAML spec now drives the generic Flink job, the generic Redis store and the generic materializer. Both original streaming features run on this shared code, and the unified online client reads both of them. WP2 started the same day: the materializer now records when each online value became available, in an Iceberg history table that PyIceberg writes and Spark reads, and a read function answers what serving held at a given time.

| PR | Commit | Change | CI |
|---|---|---|---|
| #42 | `a02a378` | ADR-010: time and availability model of the streaming features | 5/5 ✓ |
| #43 | `a780341` | Original stores and materializers become thin wrappers over the spec-driven code | 5/5 ✓ |
| #44 | `4858bc7` | Provenance for stage 4l and ADR-010 in the streaming migration document | 5/5 ✓ |
| #45 | `09dc93d` | Skip rate in the unified client, identity-conflict test for the skip-rate job | 5/5 ✓ |
| #46 | `8207da2` | ADR-011: history table layout and evidence append | 5/5 ✓ |
| #47 | `870599a` | History table and idempotent evidence append for spec-driven features | 5/5 ✓ |
| #48 | `fbcf2ad` | The spec-driven materializer appends publication evidence to the history table | 5/5 ✓ |
| #49 | `3fc2dcf` | Published-as-of retrieval over the history table | merged ✓ |

**Data & Feature Infrastructure | ADR-010: Time and Availability Model (#42)**

- Wrote and accepted ADR-010 for the streaming time model before building any history table.
- Kept three questions apart that are easy to mix up: when an event happened (`event_time`), when a value was computed, and when it was actually available online.
- The rule that carries the design: availability time is never invented afterwards. A later backfill must not rewrite when an earlier online value became visible.
- The open point is how Redis and the history table stay consistent when one write fails. I chose to make this observable and reconcilable instead of claiming atomic publication.

**Data & Feature Infrastructure | Thin Wrappers over the Spec-Driven Store (#43)**

- Turned `RedisUserPlayCountStore`, `RedisUserSkipRateStore` and both materializers into thin wrappers over `RedisSpecStore` and `materialize_spec`.
- Constructors, typed models and command lines stayed the same, so no caller had to change.
- Side effect: `online.ttl` is now a real Redis expiry for all three streaming features, not only for the newest one.
- Left `decide_skip_rate_update` untouched as an independent oracle, so the generic decision function is still compared against an implementation it was not derived from.
- Deleted an 11-test module only after mapping every case to a test in the new module. Four cases had no counterpart, and I added those tests first.
- Takeaway: moving code is not the risky part, losing the tests that protected it is.

**Data & Feature Infrastructure | Unified Client Reads the Skip Rate (#45)**

- Added an optional `skip_rate_reader` to `OnlineFeatureClient`. Without it the client behaves exactly as before, so every existing test and caller still works.
- One private method now reads both streaming features, so missing, error, entity mismatch and freshness are handled the same way for each.
- A skip rate of `0.0` is a valid value and stays *present*. A missing key, including one that expired through its TTL, is reported as *missing*, never as zero.
- A read for one user and one content item now returns 17 entries instead of 16. This is a documented contract change.
- Wrote a Flink integration test showing that a conflicting payload for the same `event_id` fails the skip-rate job with `EventIdentityConflictError`. Before, this was proven for the play count only.

| Guarantee | Evidence |
|---|---|
| Skip rate is read next to the play count with explicit availability and freshness | `test_online.py`, `test_unified_online.py` |
| An expired or missing key is never reported as zero | `test_online.py` |
| The CLI forwards the skip-rate key prefix | `test_online_cli.py` |
| A conflicting payload for the same `event_id` fails the skip-rate job | `test_user_skip_rate_event_identity.py` |

**Data & Feature Infrastructure | ADR-011: History Table Layout and Evidence Append (#46)**

- ADR-010 left four points open. ADR-011 decides them: who appends the evidence, the catalog for the local profile, the table layout, and the partitioning.
- The spec-driven materializer appends the evidence itself. A second consumer reading the feature topic was rejected, because it cannot tell `written` from `stale` and has no reading of the store clock.
- One table per spec, named by `offline.table` of the spec, with columns derived from the spec: entity key, counts, derived values, `published_at` and a hash `update_id`. A new spec yields its history table without platform code.
- `update_id` is a SHA-256 over the update identity from ADR-010. Kafka offsets, `ingested_at`, `computed_at` and `published_at` are not part of it.
- Partitioned by `day(published_at)`, because published-as-of queries filter on `published_at`.
- Before writing the ADR I ran a feasibility check outside the repository: PyIceberg wrote a table through its SQL catalog on a SQLite file, and Spark 3.5 read the same table through the Iceberg JDBC catalog (`iceberg-spark-runtime-3.5_2.12` 1.12.0, `sqlite-jdbc` 3.46.1.3).
- The REST catalog with an object store is deferred as a second profile. It needs two more services and the local profile does not.

**Data & Feature Infrastructure | History Table and Idempotent Append (#47)**

- `history.py` derives columns, Iceberg schema and the `day(published_at)` partition spec from the spec, and fails loudly if an existing table does not match the spec.
- `HistoryTable.append` adds only evidence that the table does not hold yet. The first row of an update identity wins, also inside one batch. Check and append are not atomic, so one appender per table is safe.
- The first test run failed: writing a partitioned table needs `pyiceberg-core`, and my extra did not include it. The feasibility check had passed only because its table was not partitioned. Added `pyiceberg-core` to the `streaming` extra.
- The Iceberg catalog name is part of every catalog row. A Spark catalog that reads the table must use the same name, so the code fixes one constant for both sides.
- Spark test: PyIceberg appends, Spark reads the same table, including `published_at` to the microsecond.

| Guarantee | Evidence |
|---|---|
| Table, columns and partition come from the spec | `test_history.py` |
| A redelivery adds no row and keeps the first `published_at` | `test_history.py` |
| A table that does not match the spec fails loudly | `test_history.py` |
| Spark reads what PyIceberg appended | `test_history_spark_read.py` |

**Data & Feature Infrastructure | Evidence Append in the Materializer (#48)**

- `materialize_spec` takes `--history-root`. Without it nothing changes. With it, the materializer records one evidence row per accepted update.
- Per record: store write, then the UTC clock, buffered. `written` and `unchanged` are offered to the history, `stale` adds nothing. Per batch: the buffer is appended once, before the offset commit.
- A failed append raises and the offset is not committed. The replay records a later `published_at`, never an earlier one, so after a recovery `published_at` is an upper bound of the real visibility.
- The two original entry points read the new option defensively, so they stay unchanged.
- Integration test with real Kafka, Redis and the history table: outcomes `written`, `written`, `stale`, wall-clock `published_at`, and a replay with a fresh consumer group that adds no rows.
- CI failed on the first push. I had created two test files with the same name, one under `unit/` and one under `integration/`. Without `__init__.py` pytest imports modules by base name, and the collection of the whole directory stopped. Locally I had only run each file alone.
- Fix: unique module name for the integration test. Verified with a collection over the whole `tests` directory and a check for duplicate file names.

| Guarantee | Evidence |
|---|---|
| Evidence is appended after the store write and before the offset commit | `test_materialize_spec_history.py` |
| A stale update adds no evidence | `test_materialize_spec_history.py` |
| A failed append does not commit the offset | `test_materialize_spec_history.py` |
| A replay after a failed append records a later `published_at` | `test_materialize_spec_history.py` |
| Kafka to Redis to history, including a replay without new rows | `test_materialize_spec_kafka_to_history.py` |

**Data & Feature Infrastructure | Published-as-of Retrieval (#49)**

- `published_as_of(history, entities, as_of)` answers what serving held at a given time. The version with the latest `published_at` at or before `as_of` wins, ties go to the newer window.
- The value is available while `as_of` is before `published_at + online.ttl`. The cutoff is exact: one microsecond before it is *present*, at the cutoff it is *expired*.
- The result separates `present`, `not_published` and `expired`. A missing value carries no record, so it can never be mistaken for zero.
- A later version extends the availability, because a new accepted write refreshes `online.ttl`. An unchanged delivery adds no evidence, so it does not.
- The time filter runs in memory for now. Pushing it into the scan with partition pruning is a later optimization, because I could not verify how PyIceberg binds a `datetime` literal for `timestamptz`.
- 13 unit tests on a real local Iceberg table, no Spark needed. The baseline suite shows 633 passed, and a collection over the whole `tests` directory is clean.

| Guarantee | Evidence |
|---|---|
| Nothing is visible before the first publication | `test_published_as_of.py` |
| A correction replaces the value only from its own `published_at` | `test_published_as_of.py` |
| The TTL cutoff is exact to the microsecond | `test_published_as_of.py` |
| A later version extends the availability | `test_published_as_of.py` |
| A newer window replaces an older one, even with a lower count | `test_published_as_of.py` |
| A missing or expired value carries no record | `test_published_as_of.py` |

**CI | New Test Modules Must Be Registered and Named Uniquely**

- The Flink integration job runs a fixed `MODULES` list in `scripts/ci/run_flink_integration.sh`. A new test file that is not on that list passes locally and never runs in CI.
- Added each new module to the list in the same commit as the test, and to the matching list in CONTRIBUTING.
- Test file names must be unique across `unit/` and `integration/`. A quick check: `find tests -name "*.py" ! -name "__init__.py" -exec basename {} \; | sort | uniq -d` prints nothing.
- Takeaway: a green test that CI never executes proves nothing, and a collection over the whole directory is part of the check.

**Git | Squash Merges and Documentation Hygiene**

- A squash-merged branch is not "merged" for Git. `git branch -d` refuses, and `git branch -D` is the right command after checking the PR on GitHub.
- Updated STATUS, ARCHITECTURE, README, demo guide and the streaming provenance across the PRs, so no document still describes the hand-written stores as current or the history as not started.
- Used small Python scripts that assert every text pattern occurs exactly once. If a pattern did not match, the script stopped before writing anything.
- A wrong file path in my own command (`scripts/ci_...` instead of `scripts/ci/...`) was caught by the `grep` output, not by guessing.

**Shell | zsh and Pasted Commands**

- zsh tried to expand a `?` inside a pasted comment and failed with `no matches found`. I keep comments out of pasted command blocks now.
- A heredoc (`<<'EOF'`) has to run as one complete block. When only the Python part ran, the test file never existed, and `git status` showed no `??`. Checking `git status` before committing saved the PR.

**Relevance to Core Goal**

A platform guarantee only counts when a test exercises it and CI actually runs that test. Compatibility is a design choice, not an accident: an optional constructor argument kept every old caller working while the contract grew. Recording the moment a value became available, instead of reconstructing it later, is the foundation of point-in-time correct training data. The history table and the published-as-of rule are the first concrete step toward training data that contains only what serving could have known.

**What I Deliberately Skipped**

- Further aggregation operators (`sum`, `avg`, `min`, `max`) with a `window_replace` store. They belong to a later phase and would have made the PRs too large to review.
- JobManager-failure recovery. It is an operations drill, not a requirement for finishing WP1.
- A REST catalog with an object store. The local SQLite profile supports one writer, and a second profile comes when several writers matter.
- Several materializer processes and compaction of the history table. Both are named as open items in ADR-011.
- Pushing the time filter of the published-as-of read into the scan. Correctness first, optimization later.
- Any claim about production scale. Everything here is local, synthetic and production-inspired.

**What Starts Tomorrow**

1. Spark backfill from the spec, with parity to the spec reference on the golden fixtures.
2. A test that a backfill leaves recorded evidence unchanged.
3. A CLI for the published-as-of read.
4. The label spec and the training dataset API on top of the read.

**Takeaway**

WP1 is complete, and the first block of WP2 is in place: the materializer records when each value became available, the history table holds the evidence in a form that PyIceberg writes and Spark reads, and a read function applies the rule of ADR-010 to it, including the exact TTL cutoff. Two of today's failures came from assumptions I had not tested: a missing dependency for partitioned writes and two test files with the same name. Both showed up in the first run, and both are now covered by a check.

---

## November 15, 2026

**FeatureForge | WP1 Closed: A YAML-Only Feature Reaches Redis, Proven End to End and Enforced by CI**

Seven pull requests were merged today. A feature defined by a YAML spec alone now runs from raw events to Redis with no feature-specific Python file: one decision function, one store with a real Redis expiry and one materializer take the spec. The proof test is hand-calculated, and CI now runs it.

| PR | Commit | What shipped |
|---|---|---|
| [#35](https://github.com/oster-dev/featureforge/pull/35) | `52b113a` | ADR-009: one decision function, one store and one materializer driven by the spec |
| [#36](https://github.com/oster-dev/featureforge/pull/36) | `9e1324b` | `decide_count_vector_update`, compared with the hand-written skip-rate policy on 768 combinations |
| [#37](https://github.com/oster-dev/featureforge/pull/37) | `d42230f` | Feature record parser and `RedisSpecStore` with `online.ttl` as Redis expiry |
| [#38](https://github.com/oster-dev/featureforge/pull/38) | `9711627` | `materialize_spec`: Kafka feature topic to Redis for any count or ratio spec |
| [#39](https://github.com/oster-dev/featureforge/pull/39) | `7513240` | End-to-end proof: `content_play_count_1h` from events to Redis, no new Python file |
| [#40](https://github.com/oster-dev/featureforge/pull/40) | `764f779` | Nine documents updated so every claim matches a test |
| [#41](https://github.com/oster-dev/featureforge/pull/41) | `efa0ead` | Three new integration modules added to the CI selection |

**Architecture | Reading the Code Before Writing the ADR (PR #35)**

- Printed both materializers and both Redis stores and compared them instead of assuming. The materializers (210 and 215 lines) differ only in docstring, default topic, key prefix, store class, feature model and Kafka client id.
- Both stores share the same `WATCH`/`MULTI` shell with 16 retries. Only the write decision differs: inline for the play count, a function for the skip rate. A play count is a count vector of length 1, a skip rate one of length 2.
- My own first assumption was wrong. I had called `WriteResult` and `UpdateDecision` two vocabularies. The code showed they are the same three literals (`written`, `unchanged`, `stale`) under two names, and an incomparable vector is an exception, not a return value.
- Wrote ADR-009 with the open questions listed, then closed two of them by reading code: `EntityId` is `^\S+$`, so the stricter validation only affects direct callers, and the Flink plan emits the entity key as `spec.keys[0]`, so the content record carries `content_id`.
- Existing keys (`featureforge-stream:online:v1:user_play_count_1h:{user_id}`) already equal `v{spec.version}:{spec.name}:{entity}`, so no migration is needed.

**What I understood**

- An ADR written against the real code names its own wrong assumptions before they become code.
- The unit tests of the materializer patch module-level names (`module.Redis.from_url`, `module.Consumer`, `module.RedisUserPlayCountStore`). Turning the old module into a wrapper would have broken them, so the generic version is purely additive and the old code stays untouched until the wrappers.

**Python | Decision Function, Record Parser and Store (PRs #36 and #37)**

- `decide_count_vector_update` orders windows first, then compares same-window count vectors componentwise. One component is the append-only rule. Incomparable vectors raise `UpdateConflictError`. A rate is never ordered, because a falling rate can be a valid correction.
- A test compares it with the hand-written skip-rate decision on all 768 combinations (16 stored vectors, 16 incoming vectors, three window positions).
- `parse_feature_record` validates what the Flink job emits against the spec: field set, schema version, feature name, entity id, window length, non-negative integer counts (no booleans) and derived values recomputed from the spec expressions.
- Wire format unchanged: the new parser reads what the hand-written Pydantic models write, and the old models read what the new store writes. Both directions are tests.
- `RedisSpecStore` uses the same `WATCH`/`MULTI` loop with 16 retries. `online.ttl` is set with `SET ... EX` and refreshed only by a written update. Unchanged and stale deliveries do not extend it. An expired key reads as missing, never as zero.
- Unit tests use a mocked pipeline for the retry, the 16-attempt limit and the TTL argument. Nine integration tests run against real Redis.

**What I understood**

- A pure decision function separates the ordering rules from the storage mechanism. That is what makes a second backend possible later.
- A mock is honest about its limit: the `WATCH` retry is tested with a mocked pipeline, not with a real concurrent writer. I wrote that into STATUS as a known gap.

**Flink | End-to-End Proof With Hand-Calculated Windows (PRs #38 and #39)**

- `materialize_spec` derives the topic from the spec (`features.{name with hyphens}.v{version}`, equal to the two existing defaults), validates every record against the spec and keeps all guarantees of the hand-written materializers: single partition, empty ranges and tombstones refused, offsets committed only after a successful write.
- The proof test sends two contents through the validation job, the generic Flink job on the mounted spec, the materializer and the store.
- Content one has plays at 11:30 and 11:40 (the second delivered twice) and gives 70 windows ending 11:30 to 12:39. Content two has one play at 11:30 and gives 60 windows ending 11:30 to 12:29. Together 130 records.
- Final windows 12:39 and 12:29 hold a count of 1. A counted duplicate would show 2 in the last window.
- A second run with the same consumer group does nothing. A replay with a new group reads all 130 records and yields 128 `stale` and 2 `unchanged`, so a replay cannot undo the stored state.
- The first attempt failed: `/opt/flink/specs` is a read-only mount, so copying a spec into it was rejected. Using the mounted original is better anyway, because it proves that the YAML file in the repo is what runs.

> **Key insight:** the numbers were calculated by hand before the first run, and they matched on the first successful run. That is only possible if the expected values do not come from the code under test.

**CI | A Test That CI Does Not Run Proves Nothing (PR #41)**

- While updating CONTRIBUTING I read my own rule: a new Flink integration module must be added to `MODULES` in `scripts/ci/run_flink_integration.sh`, otherwise CI never runs it. Three tests from the day were not in it.
- Added `test_spec_store_redis.py`, `test_materialize_spec_kafka_to_redis.py` and `test_content_play_count_end_to_end.py`. The list went from 13 to 16 modules. No workflow change was needed.
- Checked locally first by running the three modules one after another, each after a TaskManager restart, exactly as the script does.
- Honest note on the order: the documentation merged first and already said CI runs them, so for about half an hour `main` claimed more than CI did.

**Docs | Writing Only What a Test Proves (PR #40)**

- Updated README, STATUS, ARCHITECTURE, CONTRIBUTING, the platform blueprint, the demo guide, the streaming provenance, the AWS profile and ADR-009 (now Accepted, open items named).
- Corrected statements that were no longer true: "stores and materializers are hand-written per feature", "`online.ttl` is declarative only", "`content_play_count_1h` is not materialized". The demo's expected spec list had been stale since PR #32 (three specs, not two).
- Added the limits the tests show: the proof covers one feature, the `WATCH` retry is mock-tested, the hand-written stores remain for the two original features.
- AWS profile: checked the new caveats against the AWS documentation. DynamoDB conditional writes replace `WATCH`/`MULTI`, DynamoDB TTL deletes expired items in the background and they keep appearing in reads until then, and Managed Flink enables checkpointing by default. The old claim that checkpoint recovery is not verified locally was outdated since stages 4h and 4i.

**Tooling | Whitespace Noise and an Editor Warning**

- My first docs diff showed 905 insertions instead of about 390. Text pasted into a chat shows doubled blank lines, and I had reproduced them. `git diff --stat -w --ignore-blank-lines` exposed it. A short script collapsing runs of three or more newlines restored the style in a second commit.
- VS Code showed nine yellow `reportMissingImports` warnings in `jobs/feature_from_spec.py`. PyFlink lives only in the Flink image with its own Python 3.11 environment, and no `apache-flink` release lists Python 3.13, so the local `.venv` cannot resolve it. A warning from static analysis, not a defect.
- Suite counts: 487 to 593 unit tests passed (+106: 24, 63 and 19 from #36 to #38), integration tests deselected from the baseline 44 to 55.

**What This Taught Me**

- An ADR is more useful when it is written after reading the code. My assumption about two vocabularies was wrong and cost nothing to fix before any code existed.
- A guarantee counts only when CI runs it. A test file that is not in the selection is documentation, not enforcement.
- Hand-calculated expectations make the first green run meaningful. A number copied from the code would also be green.
- Diffs deserve a noise check. A formatting artifact can double a pull request.

**Takeaway**

A feature defined only by a YAML spec now reaches Redis from raw events with one decision function, one store with a real expiry and one materializer, and a hand-calculated end-to-end test proves it. CI runs that test. Still unproven: a real concurrent writer against the spec-driven store, JobManager failure, the production TTL values and Spark features from a spec.

---

## November 14, 2026

**FeatureForge | Dedupe Expiry Fixed, a Feature Defined by YAML Only, Two Practitioner Commands**

Five pull requests were merged today. A test caught that the dedupe state never expired in PyFlink 1.20.3, and the job now enforces the retention with its own timer. A second feature, keyed by content instead of user, runs on the generic job from a YAML file alone. A spec can now be validated and tried on an event file without Docker.

| PR | Commit | What shipped |
|---|---|---|
| [#30](https://github.com/oster-dev/featureforge/pull/30) | `de74e6d` | Dedupe state expires with a timer, TTL behavior covered by a test |
| [#31](https://github.com/oster-dev/featureforge/pull/31) | `8146b70` | Merge commit of stage 4j recorded in the provenance document |
| [#32](https://github.com/oster-dev/featureforge/pull/32) | `a108622` | Content-keyed play count runs on the generic job from a YAML spec only |
| [#33](https://github.com/oster-dev/featureforge/pull/33) | `0386f97` | `validate-spec` command for feature specs |
| [#34](https://github.com/oster-dev/featureforge/pull/34) | `8360f83` | `test-spec` command evaluates a spec on a JSONL event file |

**Flink | Dedupe Expiry (PR #30)**

- Ran the generic job with a copy of the play-count spec and shortened values: 20 s windows, 5 s slide, 10 s allowed lateness, 30 s dedupe TTL. The spec rule "dedupe TTL >= window + allowed lateness" still holds, so the copy passes validation.
- A redelivery after about 15 s must not be counted. A second redelivery after about 36 s must be counted, so the window reaches 2.
- The first version of the test failed. The job used Flink state TTL (`OnCreateAndWrite`, `NeverReturnExpired`), and the state did not expire in PyFlink 1.20.3. The redelivery stayed ignored after 80 s, while a fresh event with a new ID still updated the same window. This matches the reported issue FLINK-34625.
- Fix: the job registers a processing-time timer when it first sees an event ID and clears the state when the timer fires.
- The test also shows that an ignored duplicate does not refresh the retention, because the third delivery depends on it.
- Replay protection is now explicitly bounded by the TTL: an event redelivered after expiry is counted again.
- Production values (24 h and 48 h) are configuration and are not exercised. Only the shortened spec is tested.

**What I understood**

- State TTL was configured in the code, yet it did nothing. A mechanism in code is not evidence until a test exercises it, which is exactly the rule I wrote into CONTRIBUTING yesterday.
- A shortened copy of the real spec tests the real code path in 40 seconds instead of waiting 24 hours.

> **Key insight:** the first, failing version of the test was the most valuable part of the PR. A test that had passed on the first try would have confirmed a TTL that never expired.

**Flink | A Second Entity from YAML Only (PR #32)**

- Added `content_play_count_1h`: the play-count spec with `entity: content_id` and its own name. No new job code, no new reference function.
- The plan assertions check that the entity key is `content_id` and the feature name is `content_play_count_1h`.
- Two contents run side by side. Content A gets 3 plays from 2 users, one of them playing twice, so plays of different users count together. Content B gets 1 play and must not influence A.
- Expected values are hand-calculated per window from the play offsets, and the test waits for a later event to move the watermark past the last window of both contents.
- Also asserted: no window is emitted twice, every window has the expected fields, and the too-late topic stays empty.
- This is the strongest evidence so far that the spec is the interface: a new feature for a different entity needs a YAML file, not platform code.

**Python | Two Spec Commands (PRs #33 and #34)**

- `validate-spec` checks a feature spec before anything runs.
- `test-spec SPEC --events FILE --entity KEY=VALUE --at TIME [--expect NAME=VALUE]` runs the exact Python reference on a JSONL file for one entity and one observation time. It needs no Docker.
- Exit codes: 0 ok, 1 invalid input or a failed expectation, 2 missing file. Event errors name the line.
- Real run on the play-count fixture: `play_count = 3` for `user_000001` at 11:30 UTC, checked by hand against the three events in the window (10:30, 11:30].
- Tested both directions: `--expect play_count=3` gives exit 0, and `--expect play_count=99` prints `expected 99, got 3` and exits 1.
- Limit written into STATUS: the command runs the reference, not Flink or Spark. It proves the spec semantics, not engine parity.

**Architecture | Reading the Code Before the Next ADR**

- Next target: spec-driven online stores. Before writing the ADR I read the current code instead of assuming.
- The two Kafka-to-Redis materializers (210 and 215 lines) differ only in names and constants: topic, key prefix, store class, feature model, client id. A generic materializer is a parametrisation, not a rewrite.
- Both Redis stores share the same shell: `key_for`, `_decode`, `read`, and a `WATCH`/`MULTI` loop with at most 16 retries. Only the write decision differs. A play count is a count vector of length 1, a skip rate one of length 2.
- Open points for the ADR: two return vocabularies (`WriteResult` vs `UpdateDecision`), different input validation strictness, and keeping the wire format of existing Redis and Kafka data unchanged.

**Docs | Writing Only What a Test Proves**

- STATUS and the provenance document now list dedupe expiry as "verified for the play-count spec with a shortened TTL", with the production values explicitly not exercised.
- The merge commit of stage 4j is recorded in the provenance document (PR #31), which closes yesterday's last "Next" item.
- README and STATUS describe `test-spec`, including that it runs the reference and not Flink.
- Still marked not verified: JobManager failure, multi-partition Kafka, sustained operation, and exactly-once delivery (not claimed).

**Tooling | Small Things Worth Remembering**

- `zsh: no matches found` aborts the whole command, not only the failing pattern. Quote globs such as `--include='*.py'` or use explicit paths.
- Squash merges change the hash, so `git branch -d` warns "not yet merged to HEAD" even though the PR is merged. Harmless if `git log` shows the squash commit on top.
- Baseline suite: 468 passed yesterday, 487 passed today. Deselected grew from 42 to 44 because the two new Flink tests are marked `integration`.
- A project export for sharing: exclude it in `.git/info/exclude` so it never lands in a commit.

**What This Taught Me**

- A failing test that exposes a real bug is worth more than ten passing ones.
- A shortened copy of a real spec makes slow behavior testable without changing the code under test.
- Reading the code before writing an ADR turns "I think they are similar" into "they differ in six constants".
- Stating clearly what is NOT proven (production TTL values, engine parity) is part of the evidence.

**Takeaway**

The dedupe retention is now enforced by an explicit timer after a test proved that Flink state TTL did not expire in PyFlink 1.20.3. A content-keyed feature runs on the generic job from YAML alone, and practitioners can validate and try a spec in seconds. Production TTL values, JobManager failure, multi-partition Kafka, and engine parity remain explicitly unproven.

---

## November 13, 2026

**FeatureForge | Streaming Core Runs on One Generic Spec-Driven Flink Job, Recovery Proven**

Nine pull requests were merged today. Both streaming features (`user_play_count_1h`, `user_skip_rate_24h`) are computed by the same spec-driven job, the hand-written jobs are gone, and the job has been shown to survive both a planned stop (savepoint) and a hard TaskManager crash (checkpoint).

| PR | Commit | What shipped |
|---|---|---|
| [#21](https://github.com/oster-dev/featureforge/pull/21) | `1ad56ce` | Skip-rate job scenarios run against the generic spec-driven job |
| [#22](https://github.com/oster-dev/featureforge/pull/22) | `0ea7156` | Play-count spec reproduces its golden fixture on the generic job |
| [#23](https://github.com/oster-dev/featureforge/pull/23) | `7d97afe` | Play-count late-event scenarios on the generic job |
| [#24](https://github.com/oster-dev/featureforge/pull/24) | `a8cb607` | Play-count replay and identity-conflict scenarios on the generic job |
| [#25](https://github.com/oster-dev/featureforge/pull/25) | `4535162` | Skip-rate Flink-to-Redis scenario on the generic job |
| [#26](https://github.com/oster-dev/featureforge/pull/26) | `8058076` | Joined play-count flow (validation to Redis) on the generic job |
| [#27](https://github.com/oster-dev/featureforge/pull/27) | `a3c2da2` | Hand-written feature jobs removed, tag `hand-written-jobs-final` keeps the last version |
| [#28](https://github.com/oster-dev/featureforge/pull/28) | `c2e9365` | Generic job resumes from a savepoint with its state intact |
| [#29](https://github.com/oster-dev/featureforge/pull/29) | `e56934d` | Generic job recovers from a TaskManager crash via checkpoint |

**Flink | Replacing Hand-Written Jobs Safely (PRs #21 to #27)**

- Moved both features onto one generic job in small steps: each PR ran the same scenarios on the hand-written job AND the generic job, so the old job served as a parity check until everything passed.
- Only after all scenarios were green on the generic job did PR #27 delete the hand-written jobs.
- Kept an independent oracle: the pure-Python references and hand-calculated golden fixtures never moved.
- Tagged the last hand-written version (`hand-written-jobs-final`) so the removal is reversible and the history stays readable.
- Scenario coverage that moved over: late corrections in both directions, too-late routing, both window edges, zero denominator, replay idempotency, event-identity conflict, Flink-to-Redis flow, and joined validation-to-Redis flow.

**What I understood**

- A refactor is only as safe as the evidence that it changes nothing: run old and new side by side first, delete second.
- Golden values calculated by hand are the one thing that does not depend on the code under test.

**Flink | Savepoint Resume (PR #28)**

- Stopped the generic job with `flink stop --savepointPath` and started a NEW job with `-s <savepoint>`.
- Needed a shared named volume (`flink-savepoints`) mounted into JobManager and TaskManager, plus `chown flink:flink` in the Dockerfile.
- A pre-existing Docker volume keeps its old permissions, so a new volume name avoids an invisible permission bug.
- Asserted the restore itself via the REST API (`/jobs/<id>/checkpoints` → `latest.restored.is_savepoint`).
- Asserted that a redelivered event is not counted again (dedupe state survived) and that a late correction lands in the restored window state.

> **Key insight:** the final counts alone prove nothing here. A job that replays from the earliest Kafka offset reaches exactly the same numbers as a job that restored state. Only the explicit "was a savepoint restored?" assertion separates the two.

**Flink | Crash Recovery with Checkpoints (PR #29)**

- Killed the TaskManager (`docker compose kill taskmanager`) while the job was running and started it again; the SAME job restarted by itself under the cluster restart strategy (fixed delay, 30 attempts).
- Did not use `--no-restart` here: for a recovery test the restart is the thing under test.
- Avoided a timing guess: checkpoint ids follow trigger order, so the test waits for a checkpoint with an id greater than `counts.total` at the moment the first output was observed. Only such a checkpoint contains the earlier state.
- Asserted `latest.restored` is empty before the crash, set afterwards, `is_savepoint` is false, and the restored id is not older than the covering checkpoint.
- Kafka sinks are `AT_LEAST_ONCE`, so the test checks the final value per window (waits for a count of at least 2, then asserts exactly 2) instead of counting emissions.
- Cleanup restarts the TaskManager so a failing test does not leave the local stack broken.
- Scope is deliberately narrow: JobManager keeps running and holds the checkpoints in memory, so JobManager failure is NOT covered.

> **Note on isolation:** a test that kills a container gets its own CI module. The CI script recreates the TaskManager before every module, so the next module starts clean.

**Docs | Writing Only What a Test Proves**

- Updated README, ARCHITECTURE, STATUS, CONTRIBUTING, the demo guide, and the provenance document so every claim matches a test.
- Split verification boundaries into "verified for the play-count spec" (savepoint resume, TaskManager crash recovery) and "not verified" (JobManager failure, dedupe after TTL expiry, multi-partition Kafka).
- Added a contributing rule: a recovery test must prove the restore itself, not only the final values.
- Added a second rule: a test that kills or restarts a container lives in its own module and restores the stack in its cleanup.
- Mechanisms in code (checkpointing, state TTL, watermarks) do not count as evidence until a test exercises them.

**Tooling | Two Small Bugs Worth Remembering**

- Markdown links of the form `[URL](URL)` had ended up INSIDE code blocks (for example `git clone`), which silently breaks copy-paste. Found with a back-reference regex over all tracked files, fixed with a short Python script, and confirmed by an empty `grep` afterwards.
- A chat or terminal display can add links that are not in the file, so the proof is a `grep` on the real bytes, not how the diff looks on screen.
- Baseline test count stayed at `468 passed` while `deselected` grew from 40 to 42: new integration tests are marked `integration`, so the infrastructure-free suite is unchanged.

**Git | Workflow Reminders**

- Branch first (`git switch -c ...`), check with `git branch --show-current`, never commit on `main`.
- Squash merge keeps one clean commit per step; `git pull --ff-only` after merging.
- `git branch -d` may warn "merged to origin but not yet to HEAD" when the pull happened a moment earlier. Harmless if `git log` shows the squash commit on top.
- Run `ruff format --check`, `ruff check`, the non-integration suite, and `git diff --check` before every commit; use `git status --short` and `git diff --cached --stat` to confirm exactly the expected files are staged.

**What This Taught Me**

- Tests that fail for the right reason matter more than tests that pass: asserting the restore, not only the result, is what makes a recovery test honest.
- Small, parity-checked steps make a large refactor boring, which is the goal.
- Stating clearly what is NOT proven is part of the evidence.

**Next**

1. Dedupe behavior after state TTL expiry (24 h and 48 h) with a controlled event-time jump instead of waiting.
2. Savepoint resume and crash recovery for the skip-rate spec.
3. Topic cleanup in the savepoint test.
4. JobManager failure and checkpoints on a shared volume.
5. Record the real merge hash for the crash-recovery stage in the provenance document.

**Takeaway**

The streaming core now runs on one generic spec-driven job, and the hand-written jobs were removed only after side-by-side parity. Recovery is proven for the play-count spec with assertions on the restore itself: savepoint resume and TaskManager crash recovery. JobManager failure, dedupe after TTL expiry, and multi-partition Kafka remain explicitly unproven.

---

## November 12, 2026

**FeatureForge WP1 Stages 1 to 3 | All Delivered in One Day**

The declarative feature spec went from idea to execution today. Stage 1 (spec model and validation), Stage 2 (exact reference), and Stage 3 (golden fixture, parity, job plan, generic Flink job) were all merged to `main`. At least 19 commits landed on `main` through 7 squash-merged PRs (#11, #12, #16 to #20), and the unit suite grew from 441 to 468 tests during the evening. Stage 4 (late data, replay, Redis path, play-count spec, deleting the hand-written jobs) starts tomorrow.

**Flink | Stabilising PyFlink Tests in CI (After Midnight)**

- Recreated the Flink TaskManager before every skip-rate test to isolate PyFlink jobs.
- Background: running many PyFlink jobs on one long-lived TaskManager became unstable in GitHub Actions after roughly 7 to 8 jobs. Jobs delivered no output and then failed with exhausted restart attempts.
- Raising timeouts and metaspace only delayed the failure, so I stopped tuning numbers and isolated the tests instead.
- Later hardened the CI workflow (PR #12): a fresh TaskManager per test module, `--parallelism 1`, waiting for a terminal job state after cancelling, metaspace logged per module, concurrency and timeouts, and Dependabot for Actions.
- Learned to separate isolation from explanation: the failure is contained, but the root cause is still open, and the docs say so.

**Docs | Rewriting the Documentation for the Current Platform State (Morning)**

- Rewrote README, ARCHITECTURE, and CONTRIBUTING so they describe what exists and is tested, not what is planned.
- Updated the platform blueprint with status, Mermaid diagrams, and alignment with the readiness plan: a bounded declarative spec with no universal SQL-to-Flink compiler, a serving service in WP4, and Metaflow and MLflow as Phase 3.
- Added a streaming walkthrough and refreshed the CI evidence in the demo guide.
- Updated the streaming provenance document through skip rate and the CI stabilisation.
- Added a streaming profile to the AWS production profile and fixed its lifecycle rules (S3 objects under 128 KB do not transition by default, and DynamoDB needs its own guarded writes to match the Redis contract).
- Added `STATUS.md` as the single place for delivered, in progress, and out of scope, so other documents link to it instead of repeating status.
- Learned to check docs mechanically before committing: every linked file exists, every linked test path exists, and CLI flags in examples match `--help`.

**Python | Declarative Feature Spec Model (Stage 1, PR #11)**

- Designed the spec as data: strict, frozen Pydantic models that reject unknown fields, with durations like `24h` parsed by a small grammar.
- Restricted expressions to a safe subset by walking the AST against an allow-list: comparisons, boolean logic, arithmetic, and conditional expressions, but no function calls and no attribute access.
- Added cross-field rules that protect correctness: the window slide must divide the window size, the dedupe TTL must cover window size plus allowed lateness (otherwise dedupe state is evicted while an event can still change a window), and the online TTL must cover the window.
- Learned why monotone update policies require count-only aggregations: only counts can never decrease when events are added. An average or a minimum needs a different policy, so the model rejects the combination.
- Accepted ADR-008: YAML instead of a Python DSL, because a DSL cannot be validated without executing it and cannot be catalogued statically.
- Noted the cost in the ADR: a 24 h window with a 1 minute slide assigns each event to 1,440 windows, so state growth has to be measured later.

**Python | Exact Reference Evaluated from a Spec (Stage 2, PR #16)**

- Wrote one reference that evaluates every operator over `(t − size, t]`, including composite keys, without `eval()`.
- Validated event identities across the whole input before any filtering, so a conflict outside the window or for another user still fails loudly.
- Returned `None`, never zero, for an empty average, minimum, or maximum.
- Added the event-field check to the loader: a spec that references a field the event contract does not have is rejected with the list of available fields.
- Added the `window_replace` update policy for non-count operators and documented that it has no store yet.
- All five checks passed on the PR, including the new Python 3.11 and 3.12 compatibility jobs and the Flink integration job.

**Python | Golden Fixture with Hand-Calculated Values (Stage 3a, PRs #17 and #18)**

- Built a 10-event fixture around the right-closed window: events exactly on the lower edge (excluded) and the upper edge (included), a duplicate delivery with a different `ingested_at`, `impression` and `complete` events that count toward nothing, a second user, and expiry down to an empty window.
- Calculated the expected values by hand before running code. For example, 2 plays and 2 skips give `0.5`, and one second later 1 play and 3 skips give `0.75`.
- Added a parity test that sweeps every event time, every event time plus 24 h, and one second around both, for both users, comparing the spec reference with the hand-written reference.
- Learned that expected values must never be generated from the code under test. Otherwise the test only proves that the code agrees with itself.

**Python | Job Plan Derived from a Spec (Stage 3b, PR #19)**

- Split the generic job into a pure Python plan module and the Flink job, so most of the logic is testable without Docker.
- The plan turns a validated spec into window size and slide, watermark delay, allowed lateness, dedupe horizon, counters with filters, and derived expressions, all in milliseconds.
- Supported `count` aggregations and one entity key. Anything else raises `UnsupportedSpecError` with a clear message instead of being computed approximately.
- Reproduced the five golden values through the plan and checked that its output record has exactly the fields of the hand-written job.

**Flink | Generic Spec-Driven Job and Its Integration Test (Stage 3c, PR #20)**

- Wrote `jobs/feature_from_spec.py`: it loads the spec with `--spec`, builds the plan, and runs the same Kafka source, dedupe, sliding window, and sinks as the hand-written job.
- Passed the plan into the Flink function classes through `__init__` and into `key_by` through lambdas so PyFlink can serialise it.
- Built an integration test that sends the fixture through the job and compares **every** emitted window with both references. It requires five hand-calculated windows, forbids duplicate windows, and requires an empty late topic.
- Sorted the input by event time and added one far-future `impression` event so the watermark passes all windows, since windows only fire when the watermark passes their end.
- Created the test topics with `message.timestamp.type=LogAppendTime`, because old event timestamps otherwise interact badly with broker retention.
- Submitted the job with `--no-restart`, because the cluster restart strategy allows 30 attempts and would hide a runtime error behind a long timeout.
- Made the test delete its own topics in `finally`.

**Docker | Why the First Run Failed: `No module named 'yaml'`**

- The Flink image installs the project with `pip install --no-deps`, so every runtime dependency of the job path is listed by hand in the Dockerfile.
- The spec loader is the first code on that path that imports `yaml`, so the dependency had never been needed.
- Added `PyYAML` to the Dockerfile and extended the build-time import check with `load_spec` and `build_flink_plan`, so a missing module now fails the build and not the test run.
- Learned the split: `jobs/` and `feature_repo/specs/` are mounted as volumes, but `src/` is copied into the image, so changes under `src/` need `docker compose up -d --build`.
- Reviewed the CI file: no change was needed, because the Flink job already runs every module in `MODULES`, rebuilds the image on each run, and the new test only needed one new line in the module list.

**Git | Branch Hygiene and Recovery**

- Committed on `main` by accident because I had not created the branch, and the push failed with `src refspec ... does not match any`.
- Recovered without losing anything: `git branch <name>`, `git reset --hard origin/main`, `git switch <name>`.
- Learned to run `git switch -c <name>` and `git branch --show-current` before the first `git add`, and to run `ruff format .` before staging, not after.
- Cleaned up after each squash merge with `git pull --ff-only`, `git branch -D`, and `git fetch --prune`, because a squash commit has different hashes and `-d` warns.
- Noticed that macOS BSD `grep` has no `-P` option. Use `-E`.

**Docs & Make | Aligning Tooling with CI and the New Engine (Evening)**

- Updated STATUS, README, ARCHITECTURE, CONTRIBUTING, the blueprint, and the demo guide so they describe four CI layers, ADR-008, and the spec engine, each with its limits.
- Found a stale command in the demo guide: it used a container name that does not exist in the current Compose project. Replaced it with `docker compose exec -T redis redis-cli ping`.
- Found that `make test` also ran integration tests and that `make lint` skipped the format check. Aligned the Makefile with CI, set the install extras to match the docs, and added `validate-specs`, `test-spec`, and `test-streaming`.
- Pushed the docs and the Makefile directly to `main` because this is a solo repository without branch protection. CONTRIBUTING still says never commit on `main`, so I will decide whether to keep that rule for myself.
- Final check on `main`: 468 unit tests passed, 39 integration tests deselected, `make test-spec` 104 passed, Ruff clean, both specs valid.

**Key Insight | A Test Only Proves What It Covers**

The generic job is verified for one feature, on time-ordered input. It is **not** yet verified for late corrections, too-late routing, replay, the Redis path, recovery, or a single-counter spec like the play count. Writing these limits into `STATUS.md`, the README, and the architecture document is as important as the green test.

**Relevance to Core Goal**

Declarative feature definitions, an exact reference as oracle, hand-calculated golden data, and engine parity tests are the core of a trustworthy feature platform. The same pattern applies to any feature store or streaming system where several engines must agree on semantics. Explicit dependency lists in container images and fail-fast diagnostics are everyday platform engineering.

**What I Deliberately Skipped**

- Running the play-count spec on the generic job: needs the play-count fixture and a single-counter accumulator, moved to Stage 4.
- Late-event, replay, and Redis-path tests for the generic job: planned as Stage 4a to 4c, by running the existing skip-rate scenarios against both jobs.
- Deleting the hand-written jobs: only after parity is proven for both features.
- Explaining the TaskManager instability: isolated, not solved.

**Next**

1. Confirm the CI run for the generic job on `main` finished green (it was at 4 of 5 checks when I closed the day).
2. Stage 4a: parametrize the existing skip-rate job test over the hand-written and the generic job.
3. Stage 4b: play-count spec on the generic job.
4. Stage 4c: generic job output through the materializer into Redis.
5. Stage 4d: switch to the generic job and delete the hand-written jobs.

**Takeaway**

Stages 1 to 3 of WP1 are delivered: a validated YAML spec, an exact reference, a hand-calculated golden fixture, and a generic Flink job whose every emitted window matches two independent references. The limits and the unexplained TaskManager instability are documented, not hidden, and Stage 4 closes the remaining gaps one by one.

---

## November 11, 2026

**FeatureForge | Streaming Routing, Late Events, and Skip Rate**

Today I completed two major FeatureForge streaming milestones:

1. Verified real Kafka/Flink routing, continuous late correction, and too-late event routing.
2. Integrated `user_skip_rate_24h` as the second streaming feature in the platform.

Both changes were merged into `main`.

**PR #8: Streaming Routing and Late Events**

PR #8 added real Kafka/Flink integration coverage for rejected-event routing, late corrections, and too-late event routing.

It was squash-merged into `main` as:

```text
7a9851f test: verify streaming routing and late-event behavior (#8)
```

### Rejected-Event Routing

The new routing test publishes invalid JSON, a valid play event, a contract-invalid event, and another valid play event.

It verifies that:

- Invalid JSON reaches the rejected topic.
- Contract-invalid events reach the rejected topic.
- Valid follow-up events continue through the validation job.
- Rejections contain structured error information.
- Both `INVALID_JSON` and `EVENT_CONTRACT_VIOLATION` reasons are produced.

This proves that invalid records do not block subsequent valid records.

### Continuous Late Correction

The late-event test submits the existing play-count job to the Flink cluster in detached continuous mode.

It publishes a play event, waits for the initial window output, then publishes a distinct second play for the same window.

The test verifies that the emitted window advances from count one to count two.

This is different from bounded replay: the correction arrives after the initial window has already been emitted.

### Too-Late Event Routing

After the correction, the test advances the watermark far enough that an additional event at the original timestamp is too late for all assigned windows.

It verifies that the event reaches the late Kafka topic with:

```text
TOO_LATE_FOR_ALL_ASSIGNED_WINDOWS
```

The test waits for observable watermark-driven outputs rather than assuming progress after a fixed sleep.

### Historical Fixture Timestamps

The initial expanded CI run exposed a potential issue with historical Kafka record timestamps and retention.

The tests now create isolated topics with:

```text
message.timestamp.type=LogAppendTime
```

This uses broker append timestamps for Kafka records while preserving historical `event_time` values inside JSON payloads.

The Flink feature job still derives event time from the payload fields.

### Local Verification

The complete local suite passed:

```text
299 passed in 58.87s
```

There were no reported skips, failures, or deselected tests.

After the run, Flink reported no running jobs.

**PR #9: User Skip Rate 24h**

PR #9 integrated `user_skip_rate_24h` as the second streaming feature in FeatureForge.

It was squash-merged into `main` as:

```text
94cad8a feat: add user skip rate 24h streaming feature (#9)
```

The feature computes:

```text
skip_count / (play_count + skip_count)
```

over the right-closed event-time window:

```text
(observation_time - 24 hours, observation_time]
```

Unlike the play-count feature, the skip rate can move in either direction. An additional play can lower the rate, while an additional skip can raise it.

**What I Integrated**

I added the following components:

- `src/featureforge/streaming/contracts/user_skip_rate.py`
- `src/featureforge/streaming/reference/user_skip_rate.py`
- `src/featureforge/streaming/skip_rate_store.py`
- `src/featureforge/streaming/materialize_skip_rate.py`
- `jobs/user_skip_rate_24h.py`
- Unit and integration tests for every layer
- CI selection for the new streaming tests
- Streaming provenance documentation
- ADR-007 for the skip-rate integration decision

The source implementation came from the frozen `featureforge-stream` repository at tag `v0.1.0`, commit `a681c281806af492a05b2b4a141f2683f752e1a9`.

I adapted package imports from `featureforge_stream` to `featureforge.streaming`, moved tests into FeatureForge's structure, and preserved the core semantics.

**Event-Time Semantics**

The feature uses event time, not Kafka arrival time.

An event belongs to a 24-hour window when:

```text
observation_time - 24 hours < event_time <= observation_time
```

The lower boundary is excluded, while the upper boundary is included.

Impression and complete events do not contribute to either count. The feature is user-level, so content IDs do not partition the result.

A zero denominator returns `0.0`. The output is a float between `0.0` and `1.0`, not a percentage.

**Identity and Deduplication**

Logical event identity is `event_id`.

Repeated identical logical events contribute once. The logical payload includes every event field except `ingested_at`, because ingestion time is receipt metadata rather than business meaning.

Identity validation happens across the entire supplied input before user, event-type, or time-window filtering.

Therefore, a conflicting payload outside the requested window or for another user still raises `EventIdentityConflictError`.

The Flink job deduplicates by `event_id` with a 48-hour processing-time state TTL.

This is finite-horizon duplicate protection, not unlimited replay protection.

**Flink Job**

`jobs/user_skip_rate_24h.py` uses:

- 24-hour sliding windows
- A one-minute slide
- A 10-minute bounded-out-of-orderness watermark strategy
- 30 minutes of allowed lateness
- A side output for events too late for all assigned windows
- Event-ID-based deduplication
- Explicit failure for conflicting logical payloads
- A 48-hour deduplication-state TTL
- Checkpointing every 10 seconds
- Continuous and bounded execution modes
- An optional `--no-restart` fail-fast mode

The job emits independent `play_count` and `skip_count` values plus the computed `skip_rate`.

It does not collapse the two counts into a rate-only representation.

**Redis Update Policy**

The Redis store compares `(play_count, skip_count)` componentwise within the same observation window.

It does not compare skip rates by magnitude.

| Incoming feature | Decision |
|---|---|
| Newer observation time | `written` |
| Older observation time | `stale` |
| Same time, identical count vector | `unchanged` |
| Both counts at least as large, one larger | `written` |
| Both counts at most as large, one smaller | `stale` |
| One count increases and the other decreases | `SkipRateUpdateConflictError` |

For example:

```text
(1, 1) -> 0.5
(2, 1) -> 1/3
(2, 2) -> 0.5
```

Changing `(1, 1)` to `(2, 1)` lowers the rate, but is a valid correction because the play count increases.

The store does not merge conflicting count vectors by taking componentwise maxima. That could manufacture a result the Flink job never emitted.

A newer window with a zero count vector replaces an older nonzero window. This represents the current state of a rolling 24-hour window, not a retraction of historical data.

**Materializer**

`src/featureforge/streaming/materialize_skip_rate.py` consumes skip-rate feature records from Kafka and writes them through the guarded Redis store.

The materializer:

- Supports exactly one Kafka partition.
- Rejects empty readable Kafka ranges.
- Rejects feature tombstones.
- Validates feature payloads before writing.
- Processes Redis writes before committing Kafka offsets.
- Does not commit a failed record as successfully processed.

A Redis write and a Kafka offset commit are not one distributed transaction. A failure between them can cause redelivery.

**Tests I Ran**

| Test module | Result |
|---|---|
| `tests/unit/test_skip_rate_update_policy.py` | 81 passed |
| `tests/integration/test_redis_skip_rate_store.py` | 12 passed in 0.74s |
| `tests/integration/test_skip_rate_materialization.py` | 1 passed in 1.91s |
| `tests/integration/test_skip_rate_flink_to_redis.py` | 1 passed in 40.90s |
| `tests/integration/test_user_skip_rate_job.py` | 8 passed in 176.64s |

The combined Flink-to-Redis test verified the path from actual Flink feature output through Kafka and the real materializer into Redis.

It covered:

- Late corrections in both rate directions
- Duplicate suppression
- Replay of retained feature output through a fresh materializer consumer group
- Redis values, counts, rate, and window metadata

The isolated Flink-job test verified golden reference values, late corrections, duplicate suppression, and too-late routing.

**What I Learned**

A feature's update policy must match its business semantics.

A play count is naturally append-only: an additional play increases the count, but a count should not decrease.

A skip rate is different: additional plays can lower the rate, while additional skips can raise it.

Therefore, forcing every streaming feature into one generic monotonic-count policy would be wrong.

The correct approach is to preserve the feature-specific count vector and define an explicit update policy for it.

**Verification Boundaries**

These tests establish the tested component and integration paths. They do not establish:

- Checkpoint or savepoint recovery
- Deduplication behavior after the 48-hour state TTL expires
- Sustained continuous-operation behavior or performance targets
- Multi-partition Kafka or Redis materialization
- End-to-end exactly-once delivery
- Versioned streaming-history publication
- Skip-rate snapshot export or historical retrieval
- Production readiness

The Flink Kafka sinks remain configured for `AT_LEAST_ONCE` delivery.

Passing replay, correction, duplicate, and guarded-write tests must not be described as an end-to-end exactly-once guarantee.

**Current State**

FeatureForge now has two integrated streaming features:

| Feature | Same-window policy |
|---|---|
| `user_play_count_1h` | Append-only count; count may only increase |
| `user_skip_rate_24h` | Componentwise count-vector ordering; rate may rise or fall |

The platform now demonstrates:

- Kafka validation and rejection routing
- Real Flink event-time computation
- Continuous late correction
- Too-late event routing
- Guarded Redis materialization
- Bounded replay idempotency
- Feature-specific update policies
- Unified batch and streaming online access

**Next Steps**

The next platform work is:

- Versioned streaming history and retrieval
- Recovery evidence
- Explicit TTL-boundary verification
- A reproducible completion demonstration

These items must be completed or explicitly scoped before declaring the broader blueprint-defined streaming phase finished.

**Takeaway**

Two merged PRs advanced FeatureForge's streaming path: PR #8 proved real Kafka/Flink routing with late corrections and too-late routing, and PR #9 integrated the second streaming feature with a feature-specific Redis update policy. The platform now demonstrates validation, event-time computation, late correction, too-late routing, guarded materialization, replay idempotency, and unified online access.

---

## November 10, 2026

**FeatureForge | From a Separate Streaming Repository to One ML Platform**

Today was a major consolidation day for FeatureForge. We stopped treating FeatureForge Stream as a separate repository and brought its proven streaming concepts, contracts, reference implementation, tests, and runtime into the main FeatureForge repository.

The goal is no longer to maintain an isolated streaming experiment. FeatureForge is now being built as one complete ML platform: feature engineering, offline feature storage, online serving, streaming ingestion, streaming feature computation, online materialization, and integration verification.

**What Changed Strategically**

FeatureForge Stream had already established strong foundations:

- Validated interaction-event contracts.
- Event-time and right-closed window semantics.
- A reference implementation for `user_play_count_1h`.
- Structured event routing.
- A guarded Redis online store.
- Kafka-to-Redis materialization.
- Unit and integration tests.

Instead of keeping these concepts in a separate repository, we integrated the proven work directly into FeatureForge. This makes the streaming path part of the platform rather than a parallel prototype.

**The Platform Boundary**

FeatureForge now has a clearer end-to-end boundary:

```text
Raw events
  -> Kafka
  -> Flink validation and routing
  -> Validated event topic
  -> Flink feature computation
  -> Feature topic
  -> Redis materializer
  -> Redis online store
  -> Online feature retrieval
```

This is the foundation for a real ML feature platform. The offline path remains responsible for historical feature computation and snapshots, while the streaming path keeps online features current from event data.

**First Merged PR: Redis Store Verification**

The first merged PR added real Redis integration coverage for the streaming play-count store.

It included:

- Redis round-trip tests.
- Window ordering tests.
- Idempotency tests for identical deliveries.
- Tests proving that older windows cannot replace newer features.
- Tests proving that same-window corrections can only increase.
- Concurrent `WATCH` retry coverage.

The key guarantee is that the Redis store implements a deliberate policy:

- Newer windows replace older windows.
- For the same window, counts may only increase.
- Identical deliveries do not change the stored value.
- Concurrent modifications trigger bounded `WATCH` retries.

This is not a generic revision policy for every feature. It is a policy specific to append-only counts without retractions.

**CI Acceptance for Redis**

The Redis integration tests were wired into the dedicated `Redis and Feast serving integration` CI job.

That job explicitly runs both new test files:

```text
tests/integration/test_streaming_redis_online_store.py
tests/integration/test_streaming_redis_online_store_concurrency.py
```

The job also validates the JUnit report and fails if any streaming Redis test is skipped, failed, or errored.

That distinction matters. A skipped Redis test must not be allowed to look like a successful integration verification.

**Second Merged PR: Flink Kafka-to-Redis Verification**

The second merged PR added the Flink runtime and proved the joined Kafka-to-Redis flow.

It added:

- Docker Compose services for Kafka, Flink, and Redis.
- A Flink image with PyFlink and the Kafka connector.
- A validation and routing job.
- A `user_play_count_1h` feature job.
- A joined Kafka-to-Redis integration test.
- Streaming migration provenance.

The joined test verifies the full path:

```text
Kafka input event
  -> validation job
  -> validated event topic
  -> user play-count job
  -> feature topic
  -> Redis materializer
  -> Redis online store
  -> Redis read
```

This was the first end-to-end proof that an event can travel from Kafka through Flink and become a readable online feature in Redis.

**Flink Runtime Details**

The Flink stack uses:

- Apache Kafka 3.9.1.
- Flink 1.20.3.
- PyFlink.
- Redis 7.4.
- Docker Compose.

The JobManager and TaskManager mount the local `jobs/` directory into the Flink containers. Kafka uses an internal listener for Flink and an external listener for host-side tools.

The Flink jobs use:

```text
kafka:29092
```

while host-side Kafka clients use:

```text
127.0.0.1:9092
```

That distinction is important because Flink runs inside the Docker network, while the test runner and materializer run on the host.

**Validation and Routing**

The validation job separates valid events from invalid events.

Valid events are written to:

```text
interaction-events.validated.v1
```

Invalid events are written to:

```text
interaction-events.rejected.v1
```

The routing function catches input-validation failures only. Unexpected programming errors remain visible rather than being silently converted into rejected records.

This is an important reliability boundary. A malformed event should not poison the valid stream, but a real bug should still fail loudly.

**User Play-Count Computation**

The `user_play_count_1h` job computes minute-aligned one-hour play counts.

Its pipeline is:

```text
Validated events
  -> timestamp assignment
  -> deduplication by event ID
  -> keying by user ID
  -> sliding one-hour windows
  -> play-count aggregation
  -> feature emission
```

The job emits features to:

```text
features.user-play-count-1h.v1
```

Late events are routed to:

```text
interaction-events.user-play-count-1h.late.v1
```

The deduplication state uses a 24-hour TTL. Repeated deliveries do not emit another event or extend the retention period.

**Right-Closed Window Semantics**

One of the most valuable lessons today was understanding the right-closed window behavior.

An event at exactly `11:30:00` belongs to the window:

```text
11:29 <= event_time < 12:30
```

Therefore, the emitted feature has:

```python
window_start_exclusive = 2026-01-01T11:29:00Z
observation_time = 2026-01-01T12:29:00Z
```

My first joined test expected:

```python
window_start_exclusive = 11:30
observation_time = 12:30
```

That expectation was wrong. The right-closed mapping preserves the reference semantics: an event exactly on a boundary belongs to the preceding window.

The corrected assertion is:

```python
assert feature.observation_time == datetime(
    2026, 1, 1, 12, 29, tzinfo=UTC
)
assert feature.window_start_exclusive == datetime(
    2026, 1, 1, 11, 29, tzinfo=UTC
)
```

This was not a bug in Flink. It was a bug in my test expectation.

**Package Adaptation**

The source repository used:

```python
featureforge_stream
```

FeatureForge uses:

```python
featureforge
```

That required adapting imports in the Flink jobs, Dockerfile, and integration test.

For example:

```python
from featureforge_stream.contracts.events import InteractionEventV1
```

became:

```python
from featureforge.streaming.contracts.events import InteractionEventV1
```

The materializer invocation also changed from:

```bash
python -m featureforge_stream.materialize
```

to:

```bash
python -m featureforge.streaming.materialize
```

This reinforced an important integration lesson: importing code from another repository is not complete until package names, module paths, fixtures, and test paths are consistent.

**Docker Dependency Conflict**

The first Flink image build failed because installing FeatureForge upgraded `pyarrow`.

The Flink base image already contained Apache Beam, which requires:

```text
pyarrow < 12
```

FeatureForge requires:

```text
pyarrow >= 17
```

That created a dependency conflict.

The solution was to install FeatureForge without transitive dependencies:

```dockerfile
RUN /opt/pyflink/bin/python -m pip install --no-deps --no-cache-dir . \
    && /opt/pyflink/bin/python -m pip install --no-cache-dir "pydantic>=2.8,<3"
```

The Flink jobs only need Pydantic for the streaming contracts. The Kafka and Redis materializer runs on the host, so it does not need to be installed inside the Flink image.

This avoided breaking Apache Beam inside the base image while still making the Flink jobs runnable.

**Docker Compose Port Conflicts**

The first attempt to start the streaming stack failed because the older `featureforge-redis` container already occupied host port `6379`.

The correct approach was to identify the conflicting container first:

```bash
docker ps --format 'table {{.ID}}\t{{.Names}}\t{{.Image}}\t{{.Ports}}\t{{.Status}}'
docker compose -p featureforge-stream ps
```

Then stop only the old Redis container:

```bash
docker stop featureforge-redis
```

After that, the streaming Redis service could start.

A second issue appeared: the existing Redis container had been created without a host port mapping. The container was running, but its port output showed only:

```text
6379/tcp
```

instead of:

```text
127.0.0.1:6379->6379/tcp
```

The fix was to recreate only the Redis service:

```bash
docker compose -p featureforge-stream up -d --force-recreate redis
```

That restored the expected host port mapping.

**Kafka Topic Naming**

Kafka rejected my initial topic names because they contained colons:

```text
featureforge-stream:integration:input:...
```

Kafka topic names may contain ASCII alphanumerics, periods, underscores, and hyphens. Colons are not allowed.

The test now uses valid topic names:

```python
featureforge-stream.integration.input.{run_id}
featureforge-stream.integration.validated.{run_id}
featureforge-stream.integration.features.{run_id}
featureforge-stream.integration.late.{run_id}
```

Redis key prefixes can still use colons because Redis does not have the same topic-name restriction.

**CI Test Boundaries**

The baseline test job initially ran the full test suite with:

```yaml
pytest -v
```

That caused the new Redis integration tests to fail because the baseline job does not provide Redis.

The correct fix was to exclude integration tests from the baseline job:

```yaml
pytest -v -m "not integration"
```

This does not remove the tests from CI. It assigns them to the correct CI job.

The baseline job now reports:

```text
254 passed, 5 skipped, 11 deselected
```

- `254 passed`: unit and non-Redis integration tests.
- `5 skipped`: existing online-serving tests that require Redis and materialized Feast snapshots.
- `11 deselected`: the 10 Redis store tests plus the joined Kafka-to-Redis test.

The streaming integration tests are explicitly executed in their dedicated CI jobs instead.

**Skip Versus Failure**

A key lesson today was the difference between a legitimate skip and a hidden integration failure.

The online-serving tests skip in the baseline job because Redis and materialized offline snapshots are unavailable there. That is intentional and acceptable.

However, the Redis store tests and joined Kafka-to-Redis test must not skip in their dedicated jobs. They must run and pass.

That is why the Redis CI job validates its JUnit report and fails on:

```text
skipped
failure
error
```

A skipped integration test must never be mistaken for a proven integration path.

**CI Architecture**

The CI now separates work by infrastructure requirement:

| CI job | Responsibility |
|---|---|
| `test` | Unit tests and tests that do not require Redis |
| `serving-integration` | Redis store tests and Feast serving integration |
| `streaming-flink-integration` | Joined Kafka-to-Flink-to-Redis verification |

The new Flink job:

- Starts the Docker Compose stack.
- Waits for Kafka, JobManager, and Redis health.
- Runs the joined Kafka-to-Redis test.
- Uploads diagnostics if the job fails.

This makes the streaming path a first-class part of the platform CI rather than a local-only experiment.

**Local Validation**

Before merging the Flink PR, the following checks passed:

```text
Ruff check: passed
Ruff format: passed
Baseline suite excluding integration tests: 254 passed
Redis store tests: 10 passed
Joined Kafka-to-Redis test: 1 passed
Total streaming integration coverage: 11 passed, no skips
```

The joined test passed in approximately seven seconds once the stack was healthy.

**What Was Merged**

Two PRs were merged today:

1. **Redis store verification**
   - Added real Redis integration tests.
   - Added concurrent `WATCH` retry coverage.
   - Registered the `integration` pytest marker.
   - Extended streaming migration provenance.

2. **Flink Kafka-to-Redis verification**
   - Added Docker Compose runtime.
   - Added Flink validation and play-count jobs.
   - Added the joined Kafka-to-Redis integration test.
   - Added a dedicated CI job.
   - Adapted package imports and runtime configuration.

The final merged commit on `main` was:

```text
132e3d1
```

**What FeatureForge Is Becoming**

FeatureForge is no longer just a batch feature platform.

It is becoming an ML platform with two complementary paths:

| Path | Responsibility |
|---|---|
| Offline path | Historical feature computation, backfills, snapshots, quality checks |
| Streaming path | Event ingestion, validation, real-time computation, online materialization |
| Serving path | Online feature retrieval, candidate ranking, batch lookups |
| Platform path | Shared contracts, tests, CI, provenance, and operational guarantees |

The streaming path now has a real execution boundary: events enter Kafka, are validated and transformed by Flink, materialized into Redis, and become available for online serving.

**Next Steps**

The next isolated step is replay idempotency.

The goal is to send the same play event to Kafka twice and prove that:

- Flink deduplicates the repeated event.
- The feature topic does not produce a duplicate count.
- The Redis materializer returns `unchanged`.
- The Redis feature value remains stable.

This directly tests an important production guarantee: repeated delivery must not inflate the play count or change the online feature value.

**Reflection**

Today moved FeatureForge from having streaming concepts in a separate repository to having a verified streaming path inside the platform.

The biggest progress was not simply adding Flink files. It was establishing a clear, testable boundary:

```text
Kafka event -> Flink computation -> Redis online feature -> readable result
```

The work also reinforced an important engineering principle: a platform is not complete when the happy path works locally. It is complete when its infrastructure dependencies, failure modes, concurrency behavior, and CI verification are explicit.

FeatureForge Stream is now officially part of FeatureForge. The next phase is to make the streaming path progressively more production-like: replay safety, late-event handling, operational diagnostics, and broader feature coverage.

**Takeaway**

FeatureForge is now one ML platform with a verified streaming path inside it: Kafka event -> Flink computation -> Redis online feature -> readable result. The next step is replay idempotency — proving that repeated delivery does not inflate the play count or change the online feature value.

---

## November 9, 2026

**FeatureForge Stream | Source Reconciliation, Checkpoint Recovery & Verified Skip-Rate Serving**

Today I strengthened the correctness evidence for FeatureForge Stream, implemented a second event-time feature, and verified its complete feature-job-to-Redis path.

The focus was not adding infrastructure. It was proving how the existing system behaves under late arrivals, duplicate delivery, replay, concurrent writes, and a controlled TaskManager failure.

**Source-to-Snapshot Verification**

Compared the persisted play-count snapshot with independent Python event-time reconstruction, checking both feature counts and complete minute-aligned window coverage.

The recorded replay contained:

- 3,424 unique input events.
- 200,399 existing snapshot rows whose counts matched reconstruction.
- 240 additional windows expected by full-input reconstruction.
- Four payload-verified late events explaining the difference.

Reconstruction from the remaining 3,420 events matched both counts and complete window coverage.

The full-input mismatch remains visible. Reconciliation explains the observed exclusions; it does not erase the mismatch or independently prove Flink watermark decisions.

This is source-to-snapshot verification with observed late-output reconciliation—not a Spark-versus-Flink parity suite.

**Manual TaskManager Checkpoint Recovery**

Completed a controlled local recovery drill for `user_play_count_1h`.

I killed and restarted the TaskManager while keeping the JobManager and Kafka running. The same job restored from checkpoint `23`.

Repeating an original play and adding a new play produced the reference count `2`, with no excessive count observed during the following 15 seconds.

Recorded the protocol, evidence, and limitations in a dedicated runbook.

This proves the demonstrated local TaskManager recovery scenario. It is not an automated recovery suite, full-cluster disaster recovery, or an end-to-end exactly-once guarantee.

**Second Feature: User Skip Rate 24h**

Implemented a deterministic Python reference and a separate Flink job for:

```text
skip_count / (play_count + skip_count)
```

The feature uses the right-closed event-time window:

```text
(observation_time - 24 hours, observation_time]
```

Defined and tested:

- Unique logical-event counting.
- A zero denominator returning `0.0`.
- Exclusion of impression and complete events from both counts.
- Identity conflicts across the full reference input.
- Repeated delivery without additional contribution.
- Microsecond-level lower and upper window boundaries.
- Late corrections that increase or decrease the rate.
- Routing when all assigned windows have expired.

The reference added 36 tests. All eight isolated Flink integration cases passed against the real local runtime.

The streaming deduplication horizon is 48 hours of processing time. That is a finite retention policy, not unlimited event-time replay protection.

**Guarded Redis Updates for a Non-Monotonic Feature**

Added a validated skip-rate payload and an explicit update policy, covered by 45 payload and policy tests.

The central design decision: compare the count vector, not the rate.

For the same observation window:

- Identical counts are unchanged.
- Componentwise increasing counts are accepted.
- Older count vectors are rejected.
- Incomparable count vectors raise a conflict without modifying Redis.

A newer observation window can replace an older value, including with `0/0 → 0.0`.

An additional play can legitimately lower the rate. Keeping the maximum rate would reject a correct update.

The policy does not invent merged count vectors and does not support retractions or repair inflated counts. Independent computations require independent namespaces.

**Real Redis Concurrency Proof**

Implemented a separate skip-rate Redis store using `WATCH`, `MULTI`, and `EXEC`, with bounded retries and a fresh policy decision after a concurrent modification.

All twelve Redis integration cases passed, including:

- Feature round trips and missing users.
- Increasing and decreasing rates.
- Newer zero-valued windows.
- Stale and identical deliveries.
- Incomparable-count conflicts.
- Protection against invalid stored payloads.
- A real `WATCH` conflict triggered through a second Redis connection.

The concurrency test verified that the retry preserved the more advanced same-window count vector.

**Kafka-to-Redis Materialization**

Added a separate skip-rate materializer without changing the existing play-count materializer.

Thirteen unit tests verified behavior including:

- Redis processing before synchronous offset commit.
- Resume from committed offsets.
- Bounded input ranges.
- Stale and unchanged outcomes.
- Invalid payload rejection.
- Count conflicts without committing the failed record.
- Consumer cleanup.

A real Kafka-to-Redis integration test also passed. It checked Redis values after each phase, read committed offsets through a separate consumer, verified caught-up behavior, and replayed the same output through a fresh consumer group.

Redis writes and Kafka commits remain separate operations. Redelivery is possible if a failure occurs between them.

**Joined Flink → Kafka → Redis Verification**

Closed the remaining integration gap before finishing the day.

The isolated test exercised:

```text
Interaction events → Flink → Feature Kafka → Materializer → Redis lookup
```

It used actual Flink output rather than publishing precomputed feature payloads directly to Kafka.

Verified these states through to Redis:

| Phase | Plays | Skips | Skip rate |
|---|---:|---:|---:|
| Initial output | 1 | 1 | 0.5 |
| Additional allowed-late play | 2 | 1 | 1/3 |
| Additional allowed-late skip | 2 | 2 | 0.5 |
| Repeated events plus a distinct play | 3 | 2 | 0.4 |

The test checked both counts, compared the rate with the Python reference at the stored observation time, and observed the target Kafka window for another 15 seconds after the final duplicate/probe phase.

Replaying the retained Flink output through a fresh materializer consumer group preserved the final Redis feature.

The joined test passed in 37.31 seconds, and its Flink job was successfully cancelled.

This proof starts at the feature-job input. It does not include upstream validation, Project 1 source integration, Project 3 consumption, skip-rate snapshots, or checkpoint recovery.

**Documentation and Validation**

Updated `README.md` and `ARCHITECTURE.md` to reflect:

- Both implemented features.
- Feature-specific online update policies.
- Processing-time deduplication limits.
- Snapshot and reconciliation boundaries.
- The manual recovery evidence.
- The completed joined skip-rate integration proof.
- Remaining cross-project and training integration work.

Final confirmed local validation:

- Ruff lint passed.
- Formatting checks passed.
- 380 standard tests passed.
- 36 integration cases were deselected in the standard run.
- 8 skip-rate Flink cases passed separately.
- 12 skip-rate Redis cases passed separately.
- 1 controlled Kafka-to-Redis case passed separately.
- 1 joined Flink-to-Redis case passed separately.

Code and documentation were committed and pushed. The working tree was clean.

Earlier commits had successful GitHub checks. Checks for the final joined-test commit `1d92946` and documentation commit `aa622ec` were not yet confirmed at this checkpoint.

Separately executed integration results remain distinct from CI evidence.

**What I Learned**

- A ratio can decrease while its underlying counts increase.
- Feature-specific write policies matter more than a generic "keep the latest" or "keep the maximum" rule.
- Event-time reconstruction is not historical online availability.
- Reconciliation should explain a mismatch without hiding it.
- Checkpoint configuration and successful recovery are separate proofs.
- Independently tested components still need a joined integration test.
- Replaying feature output is not the same as recomputing it from source events.
- Separate repositories need explicit, tested contracts—not just arrows in an architecture diagram.

**Next**

Define the skip-rate snapshot contract and its consolidation policy, then continue toward the remaining features and an explicit training handoff.

FeatureForge Batch remains unchanged. The existing source adapter connects Project 1 to Project 2, but canonical offline compatibility and the final handoff to Project 3 remain open.

Today's completed milestone is a verified skip-rate feature-job-to-online-store path—not a claim that the entire three-project platform is finished.

**Takeaway**

Today's milestone is a verified skip-rate feature-job-to-online-store path: source reconciliation with visible late-event explanations, a controlled TaskManager recovery drill, and a joined Flink-to-Kafka-to-Redis integration test with real concurrency. The proof is bounded and specific, not a claim of full platform completion.

---

## November 8, 2026

**FeatureForge Stream | Verified Online Materialization & Historical Stream Snapshots**

Today I completed repeatable verification of the Kafka-to-Redis materialization and added a versioned Parquet export of historical streaming feature windows.

FeatureForge v0.1.0 remained unchanged. Project 2 exports its own declared streaming output rather than rebuilding Project 1's canonical offline store.

**Kafka-to-Redis Verification**

- Added a parameterized checker accepting a Kafka topic and Redis key prefix.
- Verified 200,399 feature records against 436 Redis user values.
- Found zero differing or missing values and zero additional namespace keys.
- Tested offset gaps, truncated ranges, tombstones, timeouts, changing Kafka watermarks, and missing or differing Redis values.
- Kept verification read-only: no Redis feature writes or Kafka offset commits.

**Historical Stream Snapshots**

- Defined an explicit Parquet schema with UTC timestamps at microsecond precision.
- Preserved one row per `(user_id, observation_time)`.
- Consolidated same-window updates using the existing append-only maximum-count policy, while retaining different historical windows and zero-count values.
- Exported and reloaded 200,399 historical window rows.
- Compared the newest restored values for 436 users with Redis: zero mismatches.
- Recorded Kafka partition and offset boundaries, row counts, and the Parquet SHA-256 in a verification report.
- Protected existing export destinations from overwrites and excluded generated artifacts from Git.

**Architecture and Scope**

Confirmed that offline snapshots and consistency checks belong to Project 2, but a second canonical offline store does not.

The streaming one-hour count is not schema-compatible with Project 1's existing multi-feature, day-window batch tables. Documented that boundary instead of claiming compatibility or changing Project 1 to force a match.

**What I Learned**

- Matching Kafka output with Redis proves materialization consistency, not independent correctness of the feature calculation.
- Reading the Parquet file back before comparison verifies the persisted artifact, not just the in-memory values used to write it.
- Historical event-time reconstruction is not historical online availability.
- Maximum-count consolidation is specific to append-only counts without retractions; it is not a general feature revision policy.
- A snapshot and its report are not crash-atomically published. Incomplete exports must not be treated as accepted artifacts.
- Scope discipline means connecting existing responsibilities through explicit contracts—not duplicating an entire subsystem.

**Validation and Delivery**

- Ruff lint and formatting checks passed.
- Final local suite: `212 passed, 14 deselected`.
- Kafka-to-Redis verification committed as `cd4a253`.
- Snapshot export and provenance reporting committed as `6acf4f6`.
- Both commits pushed with successful GitHub checks.
- Working tree clean; generated snapshot data remained local.

**Next**

Define an independent source-to-feature comparison with aligned window and late-event semantics. Checkpoint recovery remains a separate, unproven task.

Today's completed proof is bounded replay snapshot-to-online consistency—not full batch-stream parity, historical training safety, or end-to-end exactly-once processing.

**Takeaway**

Today's result is verified online materialization and a reproducible historical snapshot path: 200,399 Kafka feature records matched Redis exactly, and the reloaded Parquet snapshot matched the newest Redis values for all 436 users. The proof is bounded replay snapshot-to-online consistency, not full batch-stream parity or exactly-once processing.

---

## November 7, 2026

**FeatureForge Stream | Late-Event Correctness, Redis Guards & First Cross-Project Replay**

Today I connected the existing FeatureForge source-event output to FeatureForge Stream and completed the first historical replay through Kafka and PyFlink.

FeatureForge v0.1.0 remained unchanged. Project 2 reads its existing Parquet events through an explicit adapter rather than rebuilding the generator or batch platform.

**Streaming Correctness**

Extended the Kafka/Flink integration coverage to verify:

- Late events correct previously emitted feature windows.
- Repeated late-event delivery does not inflate play counts.
- Valid events that are too late for all assigned windows reach the dedicated late-event topic with their original payload and reason code.

All four streaming integration cases passed together before the later replay-configuration changes.

**Redis Online-Store Foundation**

Added Redis to the local Docker Compose stack and implemented validated storage for `user_play_count_1h`.

Implemented and tested:

- Round trips for zero and nonzero counts.
- Missing-user lookup returning `None`.
- Newer observation windows replacing older values.
- Rejection of stale windows.
- Identical deliveries leaving the value unchanged.
- Increasing same-window corrections for the append-only play count.
- Protection against an older value undoing a correction.
- Optimistic locking with `WATCH` / `MULTI` / `EXEC`.
- A real concurrent write causing `WatchError`, followed by a retry that preserves the newer value.

The same-window merge policy is specific to append-only counts, not a general update policy for arbitrary features.

**FeatureForge → Streaming Pipeline**

Added a Parquet replay adapter that:

- Reads the existing FeatureForge `events.parquet`.
- Adapts `play` and `impression` events.
- Explicitly reports excluded event types.
- Maps source event IDs deterministically to UUIDs.
- Preserves entity IDs and historical timestamps.
- Orders deliveries by ingestion time.
- Retains repeated deliveries for downstream deduplication.
- Validates supported records before publication.
- Checks Kafka delivery outcomes.

Made both Flink jobs configurable through topic, consumer-group, and job-name arguments. Added bounded replay execution while retaining streaming runtime mode.

**Completed Replay**

```text
FeatureForge events.parquet
    → contract adapter
    → Kafka replay input
    → PyFlink validation
    → validated-event topic
    → PyFlink user_play_count_1h
    → Kafka feature updates
```

Observed results:

- Source dataset: 10,200 delivery records.
- Adapted: 3,424 records — 1,668 plays and 1,756 impressions.
- Explicitly excluded: 6,776 records across click, like, search, and watch.
- Repeated event IDs in the adapted selection: 0.
- Validated records: 3,424.
- Rejected records: 0.
- Validation replay: `FINISHED`.
- Feature-computation replay: `FINISHED` in approximately 229 seconds.

Compared five emitted feature values directly with unique play events from the original Parquet source. All five matched, including zero-count examples.

**Validation**

```text
Ruff lint:                  passed
Ruff format:                passed
Default tests:              120 passed, 14 deselected
Targeted Redis integration: 10 passed
Source-verified examples:   5/5 matched
git diff --check:           passed
```

The complete integration suite was not rerun after the job-configuration changes. The source comparisons are spot checks, not full batch-stream parity.

**What I Learned**

- An explicit adapter can connect separate projects without copying their implementations.
- Historical replay needs fresh processing state when existing jobs have already advanced their watermarks.
- Bounded Kafka input allows a finite replay to finish without shifting historical timestamps into the future.
- Job submission and `RUNNING` status do not prove completed processing.
- Task-level output metrics are not automatically counts of external Kafka writes; topic offsets and job state provide additional evidence.
- Overlapping windows produce multiple feature updates per source event.
- Green tests support specific guarantees, not blanket recovery or exactly-once claims.

**Documentation & Commit**

Updated the README with the connected architecture, replay procedure, Redis semantics, observed evidence, and remaining guarantee boundaries.

Committed and pushed to `main`:

```text
a1221f8 — feat: connect FeatureForge source events to bounded streaming replay
```

Working tree was clean after the push.

**Next**

Connect the replay's Kafka feature output to the tested Redis store and demonstrate an online lookup.

Kafka-to-Redis materialization, checkpoint recovery, and full parity remain open; they are not claimed by today's completed replay.

**Takeaway**

The first cross-project replay works: FeatureForge Parquet events now flow through Kafka and PyFlink into validated streaming feature updates, with Redis guards and late-event correctness tested. The next step is connecting the Kafka feature output to Redis for an online lookup.

---

## November 6, 2026

**FeatureForge Stream | Kafka → PyFlink → First Stateful Streaming Feature**

Today I moved FeatureForge Stream from a tested Python reference into a working local streaming pipeline. The first feature now runs through Kafka and PyFlink, writes results back to Kafka, and matches the existing golden reference in an automated integration test.

**Local Streaming Runtime**

- Built a custom Flink 1.20.3 image with Python 3.11 and the application package installed.
- Verified that Python operators execute successfully on the TaskManager.
- Configured two task slots so the validation and feature jobs can run together.
- Confirmed successful checkpoint creation through Flink's REST API.

**Validation and Error Isolation**

- Added validation of Kafka payloads against `InteractionEventV1`.
- Routed normalized valid events and rejected payloads into separate topics.
- Preserved original rejected payloads, reason codes, and validation details.
- Verified that a malformed record does not block following valid records.
- Made integration-test records unique per run so historical topic contents cannot accidentally satisfy assertions.

**First Stateful Feature**

- Implemented `user_play_count_1h` using Flink-managed state and sliding event-time windows.
- Added deduplication keyed by `event_id`, excluding `ingested_at` from logical identity.
- Made conflicting logical payloads fail visibly rather than silently corrupting counts.
- Configured minute-aligned observations, a 10-minute watermark delay, 30-minute window lateness, and a bounded 24-hour deduplication TTL.
- Added Kafka outputs for feature updates and events too late for all assigned windows.

**Correctness and Integration Evidence**

- Preserved the existing feature definition: `(observation_time - 1 hour, observation_time]`.
- Added a tested timestamp mapping between that definition and Flink's native `[start, end)` windows, including microsecond boundary cases.
- Reused the existing reference implementation instead of creating a second source of truth.
- Compared actual Kafka/Flink output with the golden reference: `user_000001 → 3`, `user_000002 → 1`.
- Used an explicit progress event to advance the watermark and trigger event-time output.

**What I Learned**

- A submitted or `RUNNING` job is not proof of correct feature values; end-to-end assertions are.
- Event time does not advance just because wall-clock time passes.
- Window boundaries are part of the feature contract, not an implementation detail.
- Successful checkpoints do not automatically prove recovery or end-to-end exactly-once delivery.
- Bounded deduplication state does not provide unlimited replay protection.
- Production-inspired engineering means using Flink and Kafka's strengths, keeping guarantees explicit, and avoiding unnecessary framework layers.

**Verified End-of-Day State**

- Ruff lint and formatting: passed.
- Default tests: `120 passed, 2 deselected`.
- Both integration tests: `2 passed`.
- README updated with setup, architecture, tested behavior, and limitations.
- Feature milestone committed and pushed as `39ce0ac`.
- Local Docker stack stopped after the session.

**Takeaway**

The first streaming feature works. The next step is proving its behavior under less orderly conditions—not adding more infrastructure.

---

## November 5, 2026

**FeatureForge Stream | Project 2 — Event Contracts, Golden Reference & First CI Baseline**

Today I established the first executable foundation of FeatureForge Stream: a validated interaction-event contract, a deterministic reference feature, and automated checks running successfully both locally and in GitHub Actions. The project extends the batch-first foundation of FeatureForge toward continuous feature computation. Today's focus was deliberately on input contracts and verifiable feature semantics before introducing distributed infrastructure.

**Python Package & Development Foundation**

- Created the `featureforge-stream` GitHub repository.
- Set up an installable Python package using a `src` layout and `pyproject.toml`.
- Established a Python 3.11 virtual environment.
- Added package-import and installed-version tests.
- Configured Ruff linting and formatting.
- Added Makefile targets for lint, formatting, tests, and the combined `make check` quality gate.
- Excluded virtual environments, caches, and generated packaging artifacts from version control.

**Validated Interaction Event Contract**

Implemented `InteractionEventV1` using Pydantic 2.

The model validates:

- UUID event identifiers.
- Required fields and supported schema version.
- Non-empty synthetic user and content IDs without whitespace.
- Supported interaction types: `impression`, `play`, `skip`, and `complete`.
- Supported sources: `web`, `mobile`, and `tv`.
- Timezone-aware timestamps normalized to UTC.
- Ingestion timestamps on or after event timestamps.
- Strict non-negative integer playback durations.
- Zero playback duration for impression events.
- Rejection of unknown fields.

Added tests for valid and invalid payloads, required fields, timestamp handling, JSON round trips, and normal field-assignment protection.

A useful debugging lesson was distinguishing general lint guidance from framework-specific behavior: I retained `ValueError` inside Pydantic validators so invalid inputs remain validation failures, with narrowly scoped and documented Ruff exceptions.

**First Feature Reference: user_play_count_1h**

Implemented a readable, in-memory reference calculation for unique user play events within:

```text
(observation_time - 1 hour, observation_time]
```

The reference:

- excludes the lower window boundary;
- includes the observation timestamp;
- counts only play events for the requested user;
- counts repeated deliveries of the same logical event once;
- rejects conflicting logical payloads sharing an event ID;
- validates identities before applying query filters;
- requires an explicit, timezone-aware observation time;
- returns zero when no eligible events exist;
- preserves input event objects.

Logical-payload comparison excludes `ingested_at`, which is receipt metadata rather than part of the event's business identity.

**Golden Fixture & Boundary Tests**

Created a version-controlled JSONL fixture containing eight delivery records representing seven distinct logical events.

At observation time `2026-01-01T12:00:00Z`, the hand-calculated results are:

| Requested user | Expected count |
|---|---|
| `user_000001` | 3 |
| `user_000002` | 1 |
| `user_unknown` | 0 |

The feature-reference tests cover:

- Golden-fixture results.
- Microsecond-level window boundaries.
- Non-play event exclusion.
- Empty input.
- Repeated delivery.
- Conflicting event identities.
- Input-order independence.
- Input preservation.
- Equivalent timezone offsets.
- Events received after the observation timestamp.
- Invalid query inputs.
- Expiry when the observation time advances.

The expiry test verifies that a play contributes before the one-hour boundary and stops contributing exactly when it reaches the excluded lower boundary.

**Important Distinction: Event Time vs. Availability**

One of today's most important lessons was separating two different questions:

```text
Did the event happen inside the feature window?
```

and:

```text
Was the event already available to the platform at that time?
```

The current reference answers the first question.

An event received after the observation timestamp can still contribute to event-time reconstruction. This does not mean the resulting value was available online at that historical moment.

Making that distinction explicit prevents a stronger correctness claim than the implementation actually supports.

**GitHub Actions Baseline**

Added a baseline workflow with:

- Python 3.11 on Ubuntu 24.04.
- A fresh virtual environment.
- Editable package installation with development dependencies.
- Dependency compatibility checks.
- Package-import verification.
- The same `make check` command used locally.
- A whitespace check for the checked-out commit.
- Read-only repository permissions and disabled persisted checkout credentials.

The first GitHub Actions run completed successfully.

```text
Dependency compatibility: passed
Package import: passed
Ruff lint: passed
Ruff formatting: passed
pytest: 90 passed in 0.21s
Job duration: 24 seconds
```

**Documentation & Version Control**

- Documented the implemented interaction-event contract.
- Documented the rolling-hour reference semantics and golden results.
- Updated the README with the current executable path, usage example, repository structure, and test evidence.
- Kept unfinished infrastructure placeholders outside the commits.
- Committed and pushed the implementation in focused steps.

Verified commits include:

```text
21b27a6 chore: initialize Python package and local quality checks
defae17 feat: add validated interaction event v1 contract
d35a5cd feat: add golden fixture and user play count reference
```

**What I Understood**

- A feature definition needs precise identity and time semantics, not just an aggregation name.
- Duplicate delivery and conflicting event identity are different problems.
- Hand-calculated fixtures provide an independent expectation for code.
- Window expiry matters as much as adding new events.
- Reference correctness and distributed execution are separate engineering responsibilities.
- Documentation is strongest when it describes implemented and tested behavior.
- A successful local run becomes stronger evidence when a fresh CI environment reproduces it.

**Takeaway**

Today's result is a tested correctness foundation for the streaming layer: validated events, explicit identity rules, a deterministic feature reference, and a successful CI baseline.

---

## November 4, 2026

**AWS MLA-C02 | Cheat Sheet Completed, 90% Quiz Score and a Big Roadmap Setback**

I finished the remaining Domain 4 pages and the final checklist of the pre-exam cheat sheet today. That completes the full cheat sheet across all four domains. I continued with the same routine: read twice, then answer aloud from memory on the third pass.

The day started with progress in preparation and ended with a serious problem: the beta exam is no longer visible in my booking portal, and the beta retake policy changes the plan I had built around November 6.

**Domain 4 | Final Review Completed**

Worked through Operating, Monitoring, and Securing ML and AI Solutions, including the keyword mappings, decision rules, and exam traps.

- Monitoring: inputs, outputs, ground truth, and system performance; data drift versus concept drift; A/B versus shadow testing.
- Agent troubleshooting: step-level traces, tool failures, timeouts, token limits, and runaway loops.
- Cost and performance: instance selection, Inference Recommender, purchasing options, cost allocation tags, budgets, prompt caching, and incremental embedding.
- Security: least-privilege execution roles, scoped access, temporary credentials, private networking, scanning, auditing, and Guardrails.
- Finished with the numbers, limits, and last-day checklist.

**Diagnostic Quiz | 18/20 Correct**

Completed a 20-question quiz in English, based on the cheat sheet. Both multiple-response questions were fully correct.

| Domain | Correct | Score |
|---|---|---|
| 1: Data Preparation | 6/6 | 100% |
| 2: Model and FM Development | 2/4 | 50% |
| 3: Deployment and Orchestration | 5/5 | 100% |
| 4: Operations, Monitoring and Security | 5/5 | 100% |
| Total | 18/20 | 90% |

The two mistakes were specific:

- Model selection: I chose Textract for a risk-prediction task on tabular data that required feature-level explanations. The correct choice was a custom gradient-boosted model with Clarify attributions. Extracting information from documents is not the same as predicting risk.
- Hyperparameter tuning: I chose Hyperband when the question asked for maximum parallelism with independent trials and no per-epoch reporting. The correct choice was Random Search.

The result is encouraging, especially in Domains 1, 3, and 4, which were marked Needs Improvement in my first attempt. It is still a small quiz based on familiar material, not a guarantee of passing.

**Booking Portal | Beta Exam Missing**

Checked the AWS Certification booking portal and could no longer find ME1-C02, the MLA-C02 beta exam.

- MLA-C01 was still listed, but the beta was missing.
- This was different from my previous DEA-C01 experience, where the exam remained visible during the retake waiting period.
- The missing exam led me to investigate the beta-specific policy rather than assume it was just the 14-day restriction.

The policy found today says a beta exam can be taken only once. A failed beta attempt must be followed by waiting for the standard version, rather than another beta attempt after 14 days.

This conflicts with the general 14-day retake wording in my result report. I need AWS Certification Support to confirm my eligibility and the availability of the standard version. I do not have a confirmed new exam date.

**Reflection | A Planning Mistake with Real Consequences**

I had treated November 6 as the earliest retake date and organized my preparation around it without independently checking the beta-specific restriction.

That was a serious planning mistake. I feel embarrassed, frustrated, and cornered by the timing. This is the first setback that materially disrupts the sequence of my roadmap, rather than simply adding another study session or another expense.

My first attempt scored 667 against a passing threshold of 720. After the structured review, the scenarios, practice exams, and active recall, I now feel much better prepared and believe I could pass another attempt. Not being able to book it is particularly frustrating.

But readiness and booking eligibility are separate dependencies. I checked one and assumed the other. I cannot undo that by studying harder.

**Takeaway**

Today showed progress in knowledge and a failure in planning. I completed the cheat sheet and scored 90% on the diagnostic quiz, but missed a policy dependency that blocks the planned retake. The lesson is not to excuse the mistake: verify eligibility, availability, and deadlines before making an external milestone a critical dependency in the roadmap.

---

## November 3, 2026

**AWS MLA-C02 | Domain 3 Worked Through with the Cheat Sheet (Active Recall)**

This was the third day of the final review phase. I worked through Domain 3, Deployment and Orchestration of ML and AI Workflows (24% of the exam), with the pre-exam cheat sheet, using the same method as on the previous days. Domain 3 was marked Needs Improvement in my first attempt on October 23, so I treated it as a repair domain.

**Method**

- Reading 1 and 2: read the Domain 3 pages twice, covering the official task scope (3.1 manage deployment infrastructure, 3.2 provision and configure resources, 3.3 orchestration and CI/CD), the "clue -> pick" tables, and the trap table.
- Reading 3: active recall using questions from the past practice exams. I said each answer out loud from memory before checking it.

**Domain 3 Anchors**

- Deployment targets: real-time for steady low latency (25 MB, 60 s), serverless for intermittent traffic (4 MB, 60 s), asynchronous for 500 MB inputs that take minutes (1 GB, up to 1 hour), batch transform for scoring a table nightly. 1,000 to 2,000 similar models go on a multi-model endpoint. Pre, model, and post containers in one call need a multi-container endpoint.
- Bedrock serving: on-demand for variable traffic, provisioned throughput for steady guaranteed capacity, batch for offline jobs (about 50% cheaper). A geographic cross-Region profile keeps data in the EU, and a global profile has no residency boundary. Custom Model Import brings fine-tuned open weights into Bedrock.
- Agents: AgentCore Runtime for serverless hosting with isolated sessions, Gateway to expose APIs as MCP tools, Memory for session and long-term state. MCP connects agents to tools and A2A connects agents to other agents. Agent state belongs in session memory or DynamoDB with a TTL, Step Functions checkpoints, summaries, and S3 for large artifacts.
- Provisioning: on-demand or serverless for spiky load, provisioned or committed for steady load. CloudFormation for templates, CDK for code that synthesizes CloudFormation. Endpoints in a VPC need VpcConfig, at least two subnets in different AZs, interface endpoints, and an S3 gateway endpoint. Boto3 deploys in the order model, endpoint config, endpoint, then invoke.
- Knowledge bases and scaling: a managed KB first, incremental sync for freshness and direct ingestion for urgent updates. Target tracking is the default scaling policy, step scaling for sharp spikes, scheduled scaling for known peaks. LLMs scale on high-resolution concurrency or GPU, with a warm minimum against cold starts.
- CI/CD and MLOps: CodePipeline orchestrates, CodeBuild builds and tests, CodeDeploy deploys, CodeConnections links GitHub and GitLab. SageMaker Projects give a ready-made MLOps template, and SageMaker Pipelines register a model only through a condition step. Release with blue/green, CloudWatch alarms, and automatic rollback, and use canary for a fast signal and linear for the lowest risk.
- Retraining and versions: triggers are EventBridge Scheduler, a drift alarm through EventBridge, or an S3 event for new data. The Model Registry (groups, versions, metadata, approval status) gates deployment through an approved event. Prompts are versioned in Prompt Management, agents in Git with a pipeline to AgentCore, and knowledge bases through scheduled or event sync.

**Traps I Want to Avoid on the Exam**

- Real-time endpoint for nightly scoring (use batch transform), and serverless for 100 MB payloads (use asynchronous).
- A multi-model endpoint for mixed frameworks (use multi-container), and dedicated endpoints for 1,000 models.
- A global profile when the question demands EU residency, and provisioned throughput for occasional traffic.
- Agents Classic for a new build (use AgentCore), and A2A to call a tool API (use MCP).
- One subnet, no S3 gateway endpoint in a private VPC, console clicks for production, and a custom image for standard PyTorch.
- CPU scaling for GPU LLMs, minimum zero on real-time LLMs, and step scaling by default.
- Big-bang deploys without alarms, no quality gate, retraining without a condition step, deploying unapproved versions, editing prompts in place, and Spot without max wait or checkpoints.

**Takeaway**

Domain 3 is a matching exercise between size, time, traffic, and model count and the right serving option, followed by automation with code, gates, approval, and rollback. Nothing ships without passing tests.

---

## November 2, 2026

**AWS MLA-C02 | Domain 2 Worked Through with the Cheat Sheet (Active Recall)**

This was the second day of the final review phase. I worked through Domain 2, ML Model and Foundation Model Development (24% of the exam), with the pre-exam cheat sheet, using the same method as yesterday. Domain 2 was the one domain marked Meets Competencies in my first attempt on October 23, so the goal today was to lock it in and not to repair it.

**Method**

- Reading 1 and 2: read the Domain 2 pages twice, covering the official task scope (2.1 choose modeling approaches, 2.2 train, fine-tune, and customize, 2.3 analyze and evaluate), the "clue -> pick" tables, and the trap table.
- Reading 3: active recall using questions from the past practice exams. I said each answer out loud from memory before checking it.

**Domain 2 Anchors**

- Choosing the approach: climb only as far as you must, from AI service to Bedrock FM to a pre-trained JumpStart model to a custom model. Textract extracts invoice fields without training. Regulated tabular decisions need an interpretable custom model with Clarify. Choose among FMs by evaluating on my own data and taking the smallest one that passes.
- Cost levers: Managed Spot with checkpoints cuts training cost by up to 90%. Bedrock batch inference saves about 50% for overnight jobs. A smaller or distilled model fixes a model that is too slow for real time.
- RAG patterns: RetrieveAndGenerate for standard document Q&A, Retrieve API for my own prompt, hybrid search for exact codes, text-to-SQL for tables, and Graph RAG with Neptune for entity relationships.
- Algorithms: XGBoost, LightGBM, and CatBoost as the tabular default, Linear Learner when it must be explainable. K-Means, PCA, Random Cut Forest, and IP Insights when there are no labels. DeepAR for forecasts, BlazingText for text, and script mode for my own PyTorch code.
- Tuning and training: Grid for few categorical options, Random for maximum parallelism, Bayesian for expensive jobs with few runs, Hyperband when the job reports per epoch. Model parallel when a model is too big for one GPU, data parallel for speed.
- Overfitting and forgetting: 99% training and 72% validation means overfitting, so regularize, stop early, and add data. A fine-tuned model that lost general skills needs LoRA, mixed-in general data, and a low learning rate.
- Customization: changing facts go to RAG, behaviour and format go to fine-tuning, domain language goes to continued pre-training. SFT for a strict house style, reinforcement fine-tuning for a scoring rule, distillation for big-model quality at small-model cost.
- Evaluation: a baseline is needed before drift detection, a shadow test gives zero user impact, Clarify Shapley values explain one prediction. Loss NaN means lower the learning rate, flat loss means raise it. Use ROUGE for summaries, BLEU for translation, BERTScore for meaning, an LLM judge at scale, and score retrieval and generation separately for RAG.

**Traps I Want to Avoid on the Exam**

- Custom OCR instead of Textract, and an FM for a regulated tabular decision.
- Picking an FM by benchmark or taking the largest one by default.
- Swapping the FM to fix retrieval (tune retrieval instead).
- Training longer to fix overfitting, or fine-tuning to add changing facts.
- Promoting a model on offline metrics only, or treating a shadow test as an A/B test.
- BLEU for summaries, and accuracy on rare classes.

**Takeaway**

Domain 2 holds together as one rule: use the least effort that meets the requirement, measure it on my own data, and fix the actual cause, whether that is retrieval, overfitting, or forgetting.

---

## November 1, 2026

**AWS MLA-C02 | Domain 1 Worked Through with the Cheat Sheet (Active Recall)**

I started the final review phase with Domain 1, Data Preparation for ML and AI (28% of the exam), using the pre-exam cheat sheet. Domain 1 was marked Needs Improvement in my first attempt on October 23, and it has the highest weight, so it comes first.

**Method**

- Reading 1 and 2: read the Domain 1 pages of the cheat sheet twice, covering the official task scope (1.1 collect and store data, 1.2 transform and engineer features, 1.3 validate quality and manage bias), the "clue -> pick" tables, and the trap table.
- Reading 3: active recall using questions from the past practice exams. I said each answer out loud from memory before checking it against the cheat sheet.
- This is the same method that worked for me before, so I will keep using it for the other domains and check the result with quizzes.

**Domain 1 Anchors I Can Now Recite**

- Storage: data bigger than disk means fast file mode. Highest throughput means FSx for Lustre. Shared file system with data already there means EFS. Millions of tiny files get combined into larger files.
- Streaming: Data Streams collect, Firehose delivers, Flink computes (rolling 5-minute features), MSK fits an existing Kafka ecosystem.
- Formats and joins: Parquet or ORC for few columns of many rows, JSONL for events and FM tuning data, CSV for small files. Glue for a serverless join, Athena for ad hoc SQL, EMR for huge custom Spark. Use point-in-time joins to avoid target leakage.
- Vectors and RAG prep: S3 Vectors for a cheap archive, OpenSearch for high QPS and hybrid search, pgvector beside relational tables, Bedrock Knowledge Bases for the least effort. The index dimension must equal the embedding model's output. Complex PDFs need Data Automation or an FM parser.
- Features: online store for latest features in milliseconds, offline store for history. Split first, then fit transforms on the training set only.
- PII and tuning data: Macie finds PII in S3, Comprehend in text, Guardrails masks it in live responses. Mask or redact before fine-tuning. SFT data is JSONL prompt-response pairs.
- Quality and bias: Glue Data Quality enforces rules in pipelines, impute and add a flag for missing values, keep outliers that are the real signal, dedupe on keys after joins. For a rare class use a stratified split and class weights, and judge by recall, precision, and PR-AUC.

**Traps I Want to Avoid on the Exam**

- Firehose for windowed features (the answer is managed Flink).
- Joining on current values (use a point-in-time join).
- Fitting a scaler or oversampling before splitting (split first).
- Training on raw PII and relying on guardrails afterwards (mask or redact first).
- Accuracy on rare-event data (use recall and PR-AUC).
- Dropping only the protected attribute (remove the proxies too).

**Next Steps**

1. Do the same three-pass routine for Domain 3 and Domain 4, which were also marked Needs Improvement, then Domain 2.
2. Build the domain quizzes from the cheat sheet and my missed-question lists, and track the score per domain.
3. Redo every missed practice-exam question and check it against the matching lesson.
4. Book the retake once the 14-day waiting period is over, which by my count is November 6, 2026 at the earliest. I will verify the date in the portal.

**Takeaway**

Reading twice and then answering aloud from memory is better than reading a third time. The test of whether Domain 1 holds is the quiz score, not how confident it feels.

---

## October 31, 2026

**AWS MLA-C02 | Pre-Exam Cheat Sheet Built for the Final Days**

This was the seventh study day of the retake preparation. After the course content, the 5 scenarios, and both practice exams, I built a condensed pre-exam cheat sheet today. It is based on the official AWS exam guide for MLA-C02 and my Core Concept Learning notes. I will use it, together with self-made quizzes, for the remaining days until the retake.

**What I Built**

- A 10-page PDF organized by the four official domains: D1 Data Preparation (28%), D2 Model and FM Development (24%), D3 Deployment and Orchestration (24%), D4 Operating, Monitoring, and Securing (24%).
- Page 1: exam facts, the scope, and 8 golden rules. Pages 2 to 9: two pages per domain. Page 10: key numbers, services closed to new builds, and a last-24-hours checklist.
- Each domain page has the official task scope (1.1 to 4.3), a "clue in the question -> pick" table with the keywords and decision rules, and a red trap table with "wrong choice -> exam answer".
- Earlier today I also compiled a longer master version of all 35 lessons, the 5 scenarios, and the practice-exam map. The 10-page version is the one meant for daily review.

**Decision Habits I Want to Drill**

1. Find the constraint first: size, latency, traffic pattern, model count, commitment, residency, or user impact.
2. Pick the least effort that fits: AI service, then Bedrock plus prompts, then RAG, then fine-tuning with LoRA, then a custom model.
3. Fix retrieval and not the model for bad RAG answers.
4. Split before scaling or oversampling, and judge rare events with recall and PR-AUC.
5. Release only through gates, approval, and a canary with alarm rollback. Retrain only through a condition step.
6. Tag and measure before optimizing cost. Spot is for training only.
7. Use one least-privilege role per component, private networking, and short-term credentials.

**Plan Until the Retake**

1. Read the cheat sheet daily, starting with the trap tables of D1, D3, and D4, which were my weak domains.
2. Cover the right column of the "clue -> pick" tables and quiz myself.
3. Create quizzes per domain from the cheat sheet and from my missed-question lists, and track the score per domain.
4. Redo every missed practice-exam question and check it against the matching lesson.
5. Book the retake once the 14-day waiting period is over, which by my count is November 6, 2026 at the earliest. I will verify the date in the portal.

**Takeaway**

Condensing everything into one cheat sheet turned the course into a drill tool. The next step is active recall: quizzes, trap tables, and missed questions, not more new material.

---

## October 30, 2026

**AWS MLA-C02 | Both Practice Exams Completed (Core Concept Learning)**

This was the sixth study day of the retake preparation. After the four domains, all 35 lessons, and the 5 scenario walkthroughs, I took the two course practice exams today. Each has 12 questions across the four domains, with the answer, the rule, and the common trap shown after each question, and a "Missed one? Watch this lesson" map back to the course. The real exam has 65 questions (50 scored, 15 unscored), the beta had 85, and the pass mark is 720 of 1000.

**Practice Exam 01**

- Training data access (Domain 1): 6 TB of images with slow starts and "no space left on device" means fast file mode for the S3 input channel. The trap is Pipe mode, which is largely replaced (lesson 01).
- Feature Store (Domain 1): latest features within milliseconds come from the online store. The offline store is for training history (lesson 06).
- Class imbalance (Domain 1, two answers): stratified splits keep the 1% ratio in every split, and class weights plus recall, precision, and PR-AUC judge fairly. The trap is oversampling before splitting, which leaks copies into validation (lesson 10).
- Hyperparameter tuning (Domain 2): per-epoch validation reports with early stopping of weak configurations means Hyperband. Grid search supports only categorical values (lesson 15).
- FM customization (Domain 2): 10,000 approved request-and-contract pairs mean supervised fine-tuning with labelled pairs. Continued pre-training adds knowledge, not format (lesson 17).
- GenAI evaluation (Domain 2): comparing summaries to human references is ROUGE. BLEU is the translation trap (lesson 20).
- Hosting many models (Domain 3): 2,000 per-tenant XGBoost models called a few times an hour fit one multi-model endpoint. A multi-container endpoint is for different containers, not thousands of similar models (lesson 21).
- Deployment strategies (Domain 3): 10% first, then the rest, with automatic rollback on alarms is blue/green deployment guardrails with canary traffic shifting. A shadow test never returns responses to users (lesson 27).
- Agent deployment (Domain 3): serverless hosting with isolated sessions, MCP tools, and long-term memory is AgentCore Runtime, Gateway, and Memory. Agents Classic is closed to new customers (lesson 23).
- Instance selection (Domain 4): the cheapest instance that keeps p95 latency under 100 ms comes from SageMaker Inference Recommender load tests. Managed Spot applies to training jobs (lesson 32).
- FM credentials (Domain 4): a production app that must use an API key rather than SigV4 should use a short-term Bedrock API key (up to 12 hours). Long-term keys are for exploration only (lesson 34).
- Compliance auditing (Domain 4): continuous evidence that every endpoint uses a customer managed KMS key, with history, comes from AWS Config with an encryption rule. CloudTrail records API calls, not configuration compliance (lesson 35).

**Practice Exam 02**

- Streaming data (Domain 1): card transactions per card over the last 5 minutes as a model feature are computed by Managed Service for Apache Flink. Firehose delivers streams but does not compute windows (lesson 02).
- RAG document prep (Domain 1): wrong answers when facts sit in tables and charts need a Bedrock Data Automation or FM parser. A larger model cannot use information that was never extracted (lesson 07).
- FM training data (Domain 1, two answers): before fine-tuning on transcripts with names and card numbers, use Macie to discover PII in S3 and mask or redact it, then build validated JSONL pairs. The trap is training on raw PII and relying on guardrails afterwards (lesson 08).
- Retrieval optimization (Domain 2): queries like a part number need hybrid search combining keyword and vector matching. A bigger model does not fix what retrieval returns (lesson 13).
- Overfitting (Domain 2): 98% training and 70% validation means add regularization and early stopping. Training longer makes it worse (lesson 16).
- Model testing (Domain 2): comparing latency and outputs on real traffic without any user seeing responses is a SageMaker AI shadow test. An A/B test serves real users (lesson 18).
- VPC hosting (Domain 3): an endpoint in private subnets that fails to load artifacts from S3 needs an S3 gateway VPC endpoint. Opening internet access breaks the isolation requirement (lesson 25).
- Retraining (Domain 3): a drift metric that crosses a threshold should trigger a CloudWatch alarm, then EventBridge, then a SageMaker pipeline with a condition step. Always deploying the retrained model can ship a worse one (lesson 28).
- GPU scaling (Domain 3): an LLM endpoint with low CPU but queued requests should scale on concurrent requests (high-resolution) or GPU utilization. Tuning CPU thresholds tracks the wrong resource (lesson 26).
- Model monitoring (Domain 4): stable input distributions with rising missed fraud is concept drift, found by joining ground-truth labels to stored predictions as they arrive. Feature-distribution checks alone miss it (lesson 30).
- FM cost (Domain 4): a 4,000-token system prompt repeated on every request is reduced by prompt caching. Provisioned throughput buys capacity but does not shrink repeated tokens (lesson 33).
- Purchasing options (Domain 4): steady all-year SageMaker hosting with changing instance families and Regions fits SageMaker AI Savings Plans. Managed Spot is for interruptible training (lesson 32).

**Patterns Across Both Exams**

- Most questions have one clear service that fits the stated constraint (size, latency, traffic pattern, model count, commitment). The "common trap" is nearly always a service from the right family used for the wrong job.
- The same trap types repeat: Spot for endpoints, shadow versus A/B, offline versus online store, feature drift versus concept drift, oversampling before splitting, and long-term keys in production.
- The "Missed one? Watch this lesson" maps link every question back to one lesson, so any miss can be reviewed in a few minutes.

**Status**

| Block | Status |
|---|---|
| Domains 1 to 4 | Completed Oct 25–28 |
| 5 scenario walkthroughs | Completed Oct 29 |
| 2 practice exams | Completed Oct 30 |

**Takeaway**

Two practice exams in one day confirmed the pattern behind the questions. Read the constraint, find the one service that fits it, and check for the trap from the same family. The next step is targeted review of every miss, not more new material.

---

## October 29, 2026

**AWS MLA-C02 | All 5 Scenario Walkthroughs Completed (Core Concept Learning)**

This was the fifth study day of the retake preparation. After the four domains and all 35 lessons, I worked through the five scenario walkthroughs in the Core Concept Learning course. Each one combines lessons from several domains into a realistic exam case, with exam traps and a self-check. All five are done, and the two practice exams are next.

**Scenario 1: Fraud Detection from Stream to Endpoint**

- Streaming features: Kinesis transactions go into Flink with 5-minute windows, then into the online store (latest per card) and the offline store (full history), with Firehose to S3 as a raw archive. Flink computes, and Feature Store serves (lessons 02 and 06).
- Training on rare fraud: XGBoost as the strong tabular default, explainable with Clarify. Class weights (scale_pos_weight) with stratified, time-aware splits. Bayesian tuning for few expensive jobs. Judge by recall and PR-AUC, not accuracy, because 99.5% is easy by saying "never" (lessons 10, 14, 15, and 20).
- Real-time serving: payment API, online store read, real-time XGBoost endpoint, auto scaling on an invocations target, and a score in under 50 ms (lessons 21 and 26).
- Monitoring and retraining: baseline from feature statistics at launch, scheduled data drift checks, ground truth from chargebacks that join predictions weeks later, and a gated pipeline that retrains and deploys only if better (lessons 18, 28, and 30).
- Traps: Firehose for windowed features (use managed Apache Flink), the offline store at serving time (use the online store), accuracy on 0.5% fraud (use recall and PR-AUC), and batch transform for live payments (use a real-time endpoint).
- Self-check answers: 5-minute spend per card, live, is managed Apache Flink. Latest features in milliseconds come from the Feature Store online store. The metric for rare fraud is recall and PR-AUC. Fraud patterns that change over time are concept drift, handled by retraining with a gate.

**Scenario 2: Fine-Tuning and Serving a Domain FM**

- Prompting first: a clear template (sections, headings, abbreviation rules), two approved summaries as few-shot examples, and a golden set of 200 notes scored against the format. The format still drifted in 15% of cases, so fine-tuning was justified (lesson 17).
- Training data: find PII with Comprehend and Macie, mask names, IDs, and dates, build JSONL pairs (note to summary), validate schema, length, and dupes, and screen for quality and safety (lesson 08).
- Tuning safely: Bedrock supervised fine-tuning (labelled JSONL pairs, managed training, billed tokens times epochs, few epochs and a modest learning rate) or LoRA on SageMaker (open-weight model, small adapters with the base frozen, less forgetting, import to Bedrock or host) (lessons 16 and 17).
- Evaluate and serve: ROUGE and BERTScore against approved summaries, LLM-as-a-judge plus clinicians reviewing a sample, general benchmarks to catch forgetting, and serving with on-demand deployment or provisioned throughput by load (lessons 20, 22, and 29).
- Traps: fine-tune before trying prompts (prompt engineering first), train on raw patient data (mask PII first), fine-tune to add new facts (use RAG), and only task metrics (check general skills too).
- Self-check answers: supervised fine-tuning data is JSONL prompt-response pairs. Limit forgetting with LoRA, few epochs, and a low learning rate. Compare with reference summaries using ROUGE and BERTScore. Serve steady high volume with provisioned throughput.

**Scenario 3: Production RAG Pipeline on AWS**

- Ingestion: S3 manuals (PDFs), Bedrock Data Automation for tables and diagrams, hierarchical chunking, metadata (model, year, access), and the vector store with embeddings. Retrieval quality is built at ingestion (lesson 07).
- Retrieval: hybrid search so part numbers match exactly while meaning still counts, reranking (retrieve 20, keep the best 5), metadata filters (model and year, exclude retired manuals), and managed knowledge base permissions so partners see only what they may (lessons 13 and 24).
- Evaluation and grounding: a retrieval test set of 300 engineer questions with expected passages, context relevance and coverage, tuning one change at a time, plus answer quality (correctness, faithfulness, citations required, contextual grounding check, and saying so when confidence is low) (lesson 20).
- Freshness and cost: incremental sync for new and retired manuals on S3 events, direct ingestion for urgent safety bulletins, re-embedding only changed documents, and vector storage matched to query rate (lessons 24, 29, and 33).
- Traps: default parser for table-heavy PDFs (use the Data Automation parser), semantic-only for part numbers (use hybrid search), swap the FM for vague answers (fix retrieval), and retired manuals still cited (sync deletions and filter).
- Self-check answers: exact part numbers plus meaning is hybrid search. Partners see only allowed manuals through managed KB permissions. Block unsupported answers with the contextual grounding check. An urgent bulletin goes in through direct ingestion.

**Scenario 4: MLOps Pipeline with Safe Deployments**

- Training pipeline: Glue Data Quality, process features, train (tracked in MLflow), evaluate against the current model, and register if better (lessons 09, 18, and 28).
- Approval and promotion: the registry holds the model as pending approval, the planner signs off, an EventBridge event fires, the pipeline deploys to staging and production, and CloudFormation stacks define the infrastructure (lessons 25, 27, and 29).
- Shadow, then canary: a shadow test copies live requests, compares forecasts and latency, has no user impact, and catches surprises early. Canary guardrails send 10% to the new fleet, watch CloudWatch alarms, then shift the remaining 90%, with automatic rollback (lessons 18 and 27).
- Automatic retraining: a weekly EventBridge Scheduler run, a drift alarm for an early run, actual sales as ground truth for forecast error, and the same gates every time (quality, approval, canary) (lessons 28 and 30).
- Traps: retrain without data checks (data quality rules), deploy unapproved versions (registry approval), all-at-once without alarms (canary with rollback), and shadow to measure user impact (use an A/B test). No gate, no release.
- Self-check answers: stop a corrupted extract with Glue Data Quality rules. Register only better models with a condition step. Approval starts deployment via an EventBridge event. 10% first with automatic rollback is canary guardrails.

**Scenario 5: Securing and Cost-Optimizing an ML Platform**

- Locking down the network: private subnets for training and endpoints across two AZs, VPC endpoints (PrivateLink for SageMaker and Bedrock, S3 gateway), network isolation mode so training containers make no outbound calls, and Inspector scans on ECR images in the pipeline (lessons 25 and 35).
- Identity and credentials: execution roles per job, endpoint, pipeline, and team, scoped access (S3 prefixes, KMS keys, model ARNs), Bedrock credentials (roles and short-term keys, revoke the long-term key), and auditing with CloudTrail calls and Config rules over time (lesson 34).
- Seeing the costs: cost allocation tags (team, project, and model on every resource), Cost Explorer for spend by tag, AWS Budgets with alerts per team at 80%, and Cost Anomaly Detection for sudden spikes (lesson 33).
- Cutting the costs: idle endpoints (serverless, multi-model endpoints, batch), GPU training (Managed Spot with checkpoints, up to 90%), oversized hosts (Inference Recommender to right-size), and big prompts (caching, batch, routing) (lessons 12, 21, 32, and 33).
- Traps: a long-term API key in production (roles or short-term keys), one shared admin role (a role per component), Spot for real-time endpoints (Spot for training), and cutting costs before tagging (tag and measure first). Private, least privilege, then lean.
- Self-check answers: an endpoint reaches S3 privately through an S3 gateway endpoint. Prove encryption over time with AWS Config rules. GPU training at 90% off is Managed Spot with checkpoints. Steady hosting with flexible commitment is SageMaker AI Savings Plans.

**Where I Am Now**

| Block | Status |
|---|---|
| Domain 1: Data Preparation (28%) | Completed Oct 25 |
| Domain 2: Model and FM Development (24%) | Completed Oct 26 |
| Domain 3: Deployment and Orchestration (24%) | Completed Oct 27 |
| Domain 4: Operations, Monitoring, Security (24%) | Completed Oct 28 |
| 5 scenario walkthroughs | Completed Oct 29 |
| 2 practice exams | Open |

**Takeaway**

The scenarios show how the domains connect: fresh features and honest metrics, prompt before fine-tune, fix retrieval and not the model, automate with gates and gradual rollout, and keep everything private, least privilege, and lean.

---

## October 28, 2026

**AWS MLA-C02 | Domain 4 Completed (Core Concept Learning, Lessons 30–35)**

This was the fourth study day of the retake preparation. I worked through all of Domain 4, Operating, Monitoring, and Securing ML and AI Solutions (24% of the exam), in the Core Concept Learning course. Domain 4 was marked Needs Improvement in my first attempt on October 23. With Domains 1 to 3 from the previous days, I am now through all lessons 01 to 35. Only the scenario walkthroughs and practice exams are left.

**Monitoring Models in Production (Lesson 30)**

- What to monitor: inputs (distribution drift), outputs (prediction mix), quality (against ground truth), and system (latency, errors).
- Monitoring FM apps: CloudWatch GenAI observability (invocations, tokens, latency by model), invocation logging of prompts and responses to S3 or CloudWatch, sampled evaluations scored with Bedrock Evaluations, and user feedback as a quality signal.
- Data drift means input features change (new customer segments, seasonality, new products) and is found with statistical distance tests. Concept drift means the input-output link changes (fraud patterns evolve, accuracy falls) and needs ground truth. In both cases, compare live data to the baseline.
- Errors and ground truth: inference errors (4xx, 5xx, timeouts) get CloudWatch alarms, pipeline failures get EventBridge notifications, CloudWatch anomaly detection flags unusual metric patterns, and a ground-truth loop joins later labels to predictions.
- An A/B test sends production variants real traffic (for example 90/10) and compares business metrics. A shadow test copies live requests, discards the shadow responses, has no user impact, and compares latency and errors.
- Traps: no ground-truth loop (join labels to predictions), a shadow test to measure user impact (use an A/B test), infrastructure-only monitoring (add quality and drift), and Model Monitor for new customers (it is closed).

**Monitoring Agents and Troubleshooting Tools (Lesson 31)**

- Agent failure modes: coordination failures (agents hand off wrongly or wait forever), truncated streaming (timeouts or token limits), tool failures (errors, timeouts, bad parameters), and loops with runaway cost (too many steps, tokens, or tool calls).
- Observability tools: CloudWatch for metrics, logs, and dashboards, AgentCore Observability for step-by-step agent traces (tool calls, reasoning steps), and AWS X-Ray for traces across services (slow or failing hops).
- Reading a trace: request, plan, tool call (for example a 4.2 s error), retry, timeout with a truncated answer. Find the step that broke.
- Dashboards: latency p50, p95, and p99, error and tool error rate by model, tool, and step, tokens and cost per request, and steps per task as a drift signal.
- Troubleshooting flow: symptom, trace, logs (Logs Insights), fix, then an alarm to catch it next time.
- Traps: checking only final answers (trace each step), no tracing across services (use X-Ray), average latency only (use p95 and p99), and no step or token limits (set limits and circuit breakers).

**Instance Selection and Purchasing (Lesson 32)**

- Instance families: CPU (C, M) for classic ML and small models, GPU (P, G) for deep learning and LLMs, Inferentia for cost-efficient inference, and Trainium for cost-efficient training of large models.
- Inference Recommender: take the registered model, run load tests on many instance types, compare latency and throughput, compute cost per inference, and pick the best value. Load-test instead of guessing.
- Right-sizing: pick size and count from measurements, use auto scaling with a sensible minimum and maximum, share instances (multi-model endpoints, inference components), and spread across multiple AZs for reliability.
- Purchasing options: on-demand for variable or unknown load, Savings Plans for a lower price with commitment on steady SageMaker usage, Managed Spot (up to 90% off) for interruptible training, and provisioned throughput for committed FM capacity and steady Bedrock load.
- SageMaker AI Savings Plans commit to dollars per hour and stay flexible across instance family, size, Region, and component (notebooks, training, hosting). Spot can be interrupted, so checkpoint to S3 and use it for training jobs and not for endpoints.
- Traps: a GPU for a small XGBoost model (use a CPU instance), Spot for real-time endpoints (use it for training), guessing instance types (use Inference Recommender), and plans tied to one family.

**Managing ML and FM Costs (Lesson 33)**

- Visibility: Cost Explorer (spend by service, tag, and time), cost allocation tags (attribute spend to teams, projects, and models), Cost Anomaly Detection, and Trusted Advisor for idle and underused resources.
- Budgets and limits: AWS Budgets (monthly or custom periods, alerts at thresholds, by service, tag, or account, actions on breach). Hard limits are Service Quotas, rate limits per app, max tokens per request, and step limits for agents.
- FM cost levers: model routing (a small model for easy tasks), prompt caching (reuse long fixed prefixes), batch inference (about 50% cheaper for offline jobs), and shorter context (prune history, fewer chunks).
- Tokens and embeddings: track tokens per feature with CloudWatch, embed incrementally (only changed documents), run batch embedding jobs for large corpora, and cap output length.
- Vector storage costs: S3 Vectors for low-cost storage (best at low query rates), fewer dimensions for smaller vectors (some accuracy loss), binary vectors for much less storage (less precise), and a right-sized cluster (monitor latency).
- Traps: re-embedding the whole corpus (use incremental sync), no tags or budgets, provisioned throughput for bursty traffic (use on-demand), and real-time calls for overnight jobs (use batch inference).

**Access Control and Credentials (Lesson 34)**

- Execution roles follow least privilege with one role per component: training job (read data, write model), endpoint (read model artifacts), pipeline (start jobs and pass roles), and data scientist (notebooks, experiments).
- Scoping access: S3 prefixes, KMS key policies (who may decrypt artifacts), Bedrock model ARNs (InvokeModel only on approved models), and condition keys (require VPC, tags, or source).
- Bedrock credentials: IAM role credentials (temporary through STS) are the default for apps, short-term API keys (up to 12 hours) fit production key use, and long-term API keys (until expiry, tied to an IAM user) are for exploration only. Roles first.
- No hard-coded keys: keys in notebooks, container images, Git, or shared long-term keys are risky. Execution roles, Secrets Manager, short-lived credentials, and rotation and auditing are safe.
- Auditing: CloudTrail (who called which API and when), IAM Access Analyzer (overly broad or external access), registry approvals (who approved each model version), and regular reviews that remove unused roles and permissions.
- Traps: long-term API keys in production, one admin role for everything (use a role per component), and keys hard-coded in notebooks (use roles and Secrets Manager).

**Network, Pipeline and AI Security (Lesson 35)**

- Network isolation: training and endpoints run in private subnets in my VPC across two AZs, security groups allow only required traffic, VPC endpoints (PrivateLink) cover SageMaker and Bedrock, and an S3 gateway endpoint covers S3. Network isolation mode means training containers make no outbound calls, so there is no public internet path to models or data.
- Pipeline and image security: Amazon Inspector scans ECR container images and Lambda functions for known vulnerabilities with continuous rescans. CodeGuru Reviewer finds code defects and secrets, but takes no new repository associations since November 7, 2025, so I choose other scanners. Scan what you ship.
- Auditing and compliance: CloudTrail records API calls (who did what, when), AWS Config records resource configurations and rules (are we compliant over time), invocation logging records prompts and responses (what did the model see), and Macie finds sensitive data in S3 (where is the PII).
- Troubleshooting security: most failures are permissions or paths. AccessDenied points to the role policy or KMS key policy, artifacts that will not load or a stuck endpoint point to the S3 endpoint or bucket policy, public exposure (an open bucket) points to Config rules and Macie, and prompt injection (odd model behaviour) points to Guardrails and input checks.
- AI safeguards with Bedrock Guardrails: content filters (harmful categories, including prompt attacks), denied topics and word filters (block off-limits subjects and terms), sensitive information filters (mask or block PII), and grounding and reasoning checks (contextual grounding, Automated Reasoning). Filter inputs and outputs, mask PII, and check grounding.
- Self-check answers: Scan container images in ECR with Amazon Inspector. Prove endpoints stay encrypted with AWS Config rules. Block outbound calls from training with network isolation mode. Mask PII in FM responses with the Guardrails sensitive information filter.
- Closing rule: private, scanned, audited, guarded.

**Where I Am Now**

| Domain | Weight | First attempt (Oct 23) | Course status |
|---|---|---|---|
| 1: Data Preparation | 28% | Needs Improvement | Completed Oct 25 |
| 2: Model and FM Development | 24% | Meets Competencies | Completed Oct 26 |
| 3: Deployment and Orchestration | 24% | Needs Improvement | Completed Oct 27 |
| 4: Operations, Monitoring, Security | 24% | Needs Improvement | Completed Oct 28 |

**Takeaway**

Domain 4 comes down to four habits: watch inputs, outputs, quality, and system against a baseline, pick compute and purchasing from measurements, give every component short-lived least-privilege access, and keep everything private, scanned, audited, and guarded.

---

## October 27, 2026

**AWS MLA-C02 | Domain 3 Completed (Core Concept Learning, Lessons 21–29)**

This was the third study day of the retake preparation. I worked through all of Domain 3, Deployment and Orchestration of ML and AI Workflows (24% of the exam), in the Core Concept Learning course. Domain 3 was marked Needs Improvement in my first attempt on October 23. With Domains 1 and 2 from the previous days, I am now through lessons 01 to 29 of 35. Domain 4 is next.

**Inference Options (Lesson 21)**

- Four options: real-time (25 MB, 60 s, steady low latency), serverless (4 MB, 60 s, no idle cost, intermittent traffic), asynchronous (1 GB, up to 1 hour, large or slow requests), and batch transform (whole datasets, offline scoring).
- Reading the clues: users waiting with steady load means real-time. A few requests per hour means serverless. 500 MB inputs that take minutes mean asynchronous. Scoring yesterday's table nightly means batch transform.
- A multi-model endpoint hosts many similar models in one container, loaded from S3 on demand. It is cheap, but has a cold start on the first call. A dedicated endpoint keeps one model always loaded, with predictable latency and higher cost per model.
- Multi-container endpoints chain different containers (prepare, model, format) in one call.
- Compute and orchestration: SageMaker AI endpoints (CPU, GPU, Inferentia), Bedrock for managed FMs, Lambda, ECS, and EKS for light models or custom stacks, and SageMaker Pipelines, Step Functions, and MWAA as orchestrators.
- Traps: real-time endpoint for nightly scoring, serverless for 100 MB payloads, a multi-model endpoint for mixed frameworks (use multi-container), and dedicated endpoints for 1,000 models.

**Deploying FMs and External Models (Lesson 22)**

- Bedrock billing: on-demand per token for variable traffic, provisioned throughput hourly per model unit for steady load and guaranteed capacity, batch inference about 50% lower for offline jobs.
- Cross-Region inference: a geographic profile routes within a geography (for example the EU) and supports data residency. A global profile routes to any commercial Region for the highest throughput, with no residency boundary.
- SageMaker AI for FMs: JumpStart for open-weight models, large model inference containers, GPU or Inferentia instances sized to the model, and my own scaling rules, VPC, and endpoints. It gives full control of model, GPU, and container.
- Models built elsewhere: put weights in S3, use Custom Model Import, then call InvokeModel on demand, serverless with no endpoints.
- Sizing: GPU memory holds the model weights plus the KV cache per request. Tensor parallelism splits large models across GPUs, and inference components let several models share an endpoint.
- Traps: self-hosting a model Bedrock already offers, provisioned throughput for occasional traffic, a global profile with EU residency, and rebuilding infrastructure for an imported model.

**Deploying Agents (Lesson 23)**

- An agent is more than a model: it needs hosting with isolated sessions, tools, memory (short and long term), and observability.
- AgentCore services: Runtime (serverless hosting, any framework), Gateway (turns APIs and Lambda into MCP tools), Memory (short-term session and long-term), and Identity, Policy, and Observability.
- MCP connects an agent to tools. A2A connects an agent to other agents.
- Managing state: session state in AgentCore Memory or DynamoDB with a TTL, long workflows with Step Functions checkpoints, summarized history to keep context small, and large artifacts in S3 with references.
- Bedrock Agents is now called Agents Classic and is closed to new customers. New deployments start on AgentCore.
- Traps: Agents Classic for a new build, A2A to call a tool API (the answer is MCP), and unbounded growing state.

**Knowledge Bases and Retrieval Pipelines (Lesson 24)**

- A managed knowledge base is the recommended starting point, with built-in connectors, document-level permissions, and agentic retrieval. A customer-managed one gives more control but means more to operate.
- Vector store choices: OpenSearch for hybrid search and high query rates, Aurora PostgreSQL for vectors beside relational data, Neptune Analytics for graph RAG, and S3 Vectors or partner stores (Pinecone, Redis, MongoDB Atlas) for low cost.
- Keeping it current: sync jobs are incremental, re-embed only changed documents, and delete removed ones from the index. Direct ingestion handles one-step updates when it is urgent.
- Retrieval configuration: search type (semantic or hybrid), number of results, metadata filters, and a reranker model.
- Retrieve API returns chunks and scores for my own prompt and any model. RetrieveAndGenerate returns a cited answer with a managed prompt and a Bedrock model, with the least code.

**Provisioning, Containers and VPC Endpoints (Lesson 25)**

- On-demand or serverless is pay per use for spiky or unknown load. Provisioned or committed capacity has a lower unit cost for steady, predictable load.
- Infrastructure as code: CloudFormation (declarative templates), CDK (real code that synthesizes CloudFormation), outputs and exports to pass values between stacks, and pipelines that create and update stacks.
- Containers: start from an AWS Deep Learning image, add pinned dependencies, scan with Amazon Inspector, push to ECR, and deploy to SageMaker, ECS, or EKS.
- Endpoints in a VPC: VpcConfig on CreateModel with subnets and security groups, at least two subnets in different Availability Zones, interface VPC endpoints (PrivateLink) for the SageMaker API and runtime, and an S3 gateway endpoint to load model artifacts privately.
- Deploying by code with Boto3 follows the order model, endpoint config, endpoint, then invoke once the endpoint is InService.
- Traps: one subnet for a VPC endpoint, no S3 endpoint in a private VPC, console clicks for production (use CloudFormation or CDK), and a custom image for standard PyTorch (use the AWS framework container).

**Auto Scaling (Lesson 26)**

- Flow: CloudWatch metric, target value (for example 70 per instance), compare, add or remove instances, then a cooldown.
- Metrics: InvocationsPerInstance for classic request-rate target tracking, high-resolution ConcurrentRequests for faster reaction, per inference component copy scaling, and CPU or GPU utilization.
- Policies: target tracking is the default choice, step scaling suits sharp spikes, and scheduled scaling fits known daily peaks such as a 9 a.m. weekday spike.
- LLMs are limited by concurrency and not CPU, so scale on concurrency or GPU with high-resolution metrics.
- Cold starts: large models load slowly, so keep a warm minimum, scale early with lower targets and scheduled scaling, and use async scale to zero only for queued work that can wait.
- Traps: CPU scaling for GPU LLMs, minimum zero on real-time LLMs, reactive scaling only for known peaks, and step scaling by default.

**CI/CD and Deployment Strategies (Lesson 27)**

- Developer tools: CodePipeline orchestrates stages, CodeBuild builds, tests, and scans, CodeDeploy automates deployment, and CodeCommit and CodeConnections handle Git repos and links to GitHub, GitLab, and Bitbucket.
- SageMaker Projects give a ready-made MLOps template: model build pipeline code, registry approval, model deploy to staging and production, repeatable on every change.
- Deployment guardrails use blue/green: a new green fleet, gradual traffic shifting, CloudWatch alarms, and automatic rollback.
- Traffic shifting: all at once has the highest exposure, canary sends a small slice first (low risk, fast signal), and linear moves in equal steps (lowest risk, slower).
- Testing gates: code and data tests, model quality against metric thresholds versus the current model, prompt and safety tests (golden prompts, guardrails), and load tests with Inference Recommender.
- Traps: big-bang deploy with no alarms, no quality gate in the pipeline, CodeStar Connections by its old name (the answer is CodeConnections), and linear when a fast signal is needed (use canary).

**Training Jobs, Retraining and Pipelines (Lesson 28)**

- A training job needs an algorithm or image, input channels (S3 File, Fast file, Pipe, FSx, EFS), compute (instance type and count, optional Managed Spot), and an output path, IAM role, and max runtime.
- Inference jobs: a batch transform job uses S3 input and output paths and leaves no endpoint running. An endpoint is always available, with auto scaling and real-time or async modes.
- SageMaker Pipelines: process, train or tune, evaluate, condition (better than current?), then register and deploy.
- Retraining triggers: a schedule through EventBridge Scheduler, drift through an alarm to EventBridge, and new data through an S3 event to the pipeline.
- Ungated retraining can make things worse. A gated pipeline compares with the current model, lets a condition step decide, registers only winners, and can require manual approval.
- Traps: retrain with no evaluation gate, manual notebook retraining, an endpoint for nightly scoring, and Spot without max wait or checkpoints (set both).

**Versioning and Approval (Lesson 29)**

- What to version: ML models in the Model Registry or MLflow (released by approval and pipeline), prompts in Prompt Management (a version per change), agents in Git with a pipeline to AgentCore, and knowledge bases through data source versions and scheduled sync.
- Model Registry: model groups (one per use case), versions, metadata (metrics, training data, lineage), and approval status (Approved, PendingManualApproval, Rejected).
- Approval as a gate: pipeline trains and evaluates, registers as pending, review (human or automatic), an approved event is emitted, and the pipeline deploys. Approval triggers deployment through an EventBridge event.
- Testing AI artifacts: golden prompt set, schema validation, safety tests that check guardrails block what they should, and regression against the previous version with compared LLM-as-a-judge scores.
- Traps: deploying unapproved versions, editing prompts in place, refreshing knowledge bases by hand, and no regression tests for prompts.

**Takeaway**

Domain 3 comes down to matching size, time, traffic, and model count to the right serving option, then automating everything with code, gates, and rollback. Nothing ships without passing tests, and retraining without an evaluation gate can make things worse.

---

## October 26, 2026

**AWS MLA-C02 | Domain 2 Completed (Core Concept Learning, Lessons 11–20)**

This was the second study day of the retake preparation. I worked through all of Domain 2, ML Model and Foundation Model (FM) Development (24% of the exam), in the Core Concept Learning course. Domain 2 was the one domain marked Meets Competencies in my first attempt, so this was a deepening pass and not a repair. Together with Domain 1 from yesterday, I am now through lessons 01 to 20 of 35.

**Choosing the Approach (Lesson 11)**

- Four options, from least to most effort: AI service (Textract, Rekognition), Bedrock FM, pre-trained model (JumpStart open models, when I need hosting control), and a custom model (for example an XGBoost churn model for narrow tabular prediction).
- AI services: Textract for text, forms, and tables from documents, Rekognition for images and video, Comprehend for entities, sentiment, and PII in text, Transcribe for speech to text.
- Selecting an FM: define needs, shortlist by context, latency, and price, evaluate on my own data, compare quality against cost, and choose the smallest model that passes.
- Regulated tabular decisions (credit) need an interpretable custom model with Clarify attributions, and not an FM.
- Traps: custom OCR instead of Textract, picking an FM by benchmark only, and choosing the largest FM by default.

**Cost, Latency and Performance (Lesson 12)**

- Performance, time, and cost trade off against each other. Improving one usually moves the others.
- Traditional levers: bigger model (accuracy, but more time and cost), more data and epochs, early stopping, distributed training.
- Managed Spot Training can be up to 90% cheaper, but needs checkpoints saved to S3 to resume after an interruption.
- FM levers: a smaller or distilled model is fast and cheap, but quality needs validation. Bedrock batch inference is about 50% cheaper, but not interactive.
- Decide with numbers: set the bar, measure candidates, filter out those that miss it, and pick the cheapest that remains.

**RAG (Lesson 13)**

- RAG flow: question, embed with the same model, retrieve top-k chunks, augment the prompt, generate a grounded answer.
- Patterns: managed Knowledge Base (RetrieveAndGenerate) for standard document Q&A, retrieve-only (Retrieve API) for custom prompts and models, hybrid search (OpenSearch, Aurora) for exact codes plus meaning, text-to-SQL for structured data, and graph RAG (Neptune Analytics) for entity relationships.
- Optimizing retrieval: chunking, embedding model, query reformulation, and number of results, changing one thing at a time.
- Reranking improves the order, and metadata filters narrow the scope. Filters need metadata at ingestion.
- Measure retrieval separately with test questions that have known relevant passages. Do not swap the FM to fix a retrieval problem.

**SageMaker Algorithms (Lesson 14)**

- Tabular: XGBoost, LightGBM, and CatBoost are the strong default. Linear Learner is fast and explainable. AutoGluon-Tabular and TabTransformer handle ensembles and deep tabular models. Factorization Machines and k-NN fit sparse data and neighbours.
- No labels: K-Means for clusters, PCA for fewer dimensions, Random Cut Forest for anomalies, IP Insights for unusual IP usage.
- Forecasting and text: DeepAR for many related time series, BlazingText for Word2Vec and text classification, LDA and Neural Topic Model for topics, Seq2Seq for sequence translation.
- Vision: image classification (label per image), object detection (boxes and labels), semantic segmentation (label per pixel).
- Script mode: my training script runs in an AWS-managed framework container through an Estimator, and the model artifact lands in S3. No custom container is needed for PyTorch code.

**Tuning and Faster Training (Lesson 15)**

- Automatic Model Tuning (AMT): define ranges, an objective metric, and a strategy. AMT runs the training jobs and returns the best settings.
- Strategies: grid for few categorical options, random for maximum parallelism, Bayesian for expensive jobs with few runs, Hyperband for iterative algorithms that report per epoch.
- Early stopping: in tuning jobs (setting AUTO) and in training itself, when validation loss stops falling.
- Distributed training: data parallel for speed (a full model copy per GPU), model parallel for size (a model too big for one GPU).
- Learning rate is the most sensitive hyperparameter. Traps: grid over continuous ranges, Hyperband for non-iterative jobs, and raising the learning rate when loss explodes.

**Overfitting, Forgetting and Ensembles (Lesson 16)**

- Overfitting (train high, validation low): regularize, add data, stop early. Underfitting (both low): more capacity or features. Adding regularization to an underfit model is a trap.
- Regularization: L1 and L2, dropout, early stopping, augmentation.
- Catastrophic forgetting: narrow fine-tuning degrades general skills. Prevent it with LoRA and adapters, mixing in general data, gentle training, and broad evaluation.
- Ensembles: bagging lowers variance, boosting lowers bias, stacking uses a meta-model, and a cascade (cheap model first, big one for hard cases) lowers cost. Under tight latency, measure first.

**FM Customization (Lesson 17)**

- Customization ladder: prompting, RAG for current and private facts, fine-tuning for behaviour and format, pre-training for domain language, training from scratch (rarely needed). Climb only as high as needed.
- Prompts: clear instructions, few-shot examples, output schema (JSON), and versioned iteration against a golden set with Prompt Management.
- Fine-tuning by data: supervised (labelled pairs), reinforcement (prompts plus reward function), distillation (teacher answers prompts), continued pre-training (unlabelled domain text).
- LoRA and adapters train a sliver of the weights, with less memory and a small file per task. Full fine-tuning updates all weights and carries the highest forgetting risk.
- Costs: training tokens times epochs, storage per custom model, provisioned throughput for steady load, on-demand for supported models.
- Traps: fine-tuning to add changing facts (use RAG), full fine-tune by default (use LoRA), and unlabelled text for supervised fine-tuning.

**Experiments, Baselines and Shadow Tests (Lesson 18)**

- Reproducible experiments: data version, code and config, random seeds, and metrics and artifacts logged per run.
- Managed MLflow: track and compare runs, Model Registry (register and deploy to SageMaker), and tracing for GenAI applications.
- Drift detection needs a baseline from training statistics. No baseline, no drift detection.
- SageMaker Model Monitor is closed to new customers. New designs use scheduled Processing jobs, Clarify for bias drift, CloudWatch metrics and alarms, and pipelines to retrain.
- Shadow testing copies live requests to a shadow variant, logs its responses, and never serves users. It is not an A/B test.

**Explainability and Convergence Debugging (Lesson 19)**

- Clarify attributions: local explanation for one prediction, global explanation for overall feature importance. Shapley values share credit among features.
- Explaining FM outputs: citations in RAG, traces for agents and flows, LLM-as-a-judge explanations, and brief reasoning output.
- Loss curves: exploding or NaN means lower the learning rate and check the data. Flat means raise the learning rate. Oscillating means lower it and use a bigger batch. Rising validation loss means overfitting.
- SageMaker Debugger is closed to new customers, so alternatives are CloudWatch metrics, MLflow charts, TensorBoard, and framework profilers.
- Workflow: check data, tiny run that overfits one batch, watch curves, adjust the learning rate first, then scale up.
- Trap: a model card to explain one prediction (the answer is Clarify SHAP).

**Evaluation (Lesson 20)**

- Classification: precision (of flagged, how many are real), recall (of real, how many caught), F1, ROC-AUC, and PR-AUC for rare classes. Pick the metric for the costly error.
- Regression: MAE, RMSE (big errors weigh more), R-squared.
- GenAI evaluation: automatic metrics for scale, LLM-as-a-judge for open-ended quality with reasons, human evaluation for tone and high stakes, NLP metrics for overlap with references.
- BLEU for translation, ROUGE for summaries, BERTScore for meaning with new words.
- RAG evaluation: score retrieval (context relevance, coverage) and generation (correctness, faithfulness, completeness, citations) separately.

**Takeaway**

Domain 2 is a decision tree: use the least effort that meets the requirement. Service first, then prompting, then RAG, then fine-tuning, then a custom model, and measure on my own data before committing.

---

## October 25, 2026

**AWS MLA-C02 | Domain 1 Completed (Core Concept Learning, Lessons 01–10)**

This was the first study day of the retake preparation. I worked through all of Domain 1, Data Preparation for ML and AI (28% of the exam), in the Core Concept Learning course. Domain 1 was marked Needs Improvement in my first attempt on October 23. Today covered lessons 01 to 10 of 35, and each lesson ends with exam traps and a self-check.

**Storage and Data Sources (Lesson 01)**

- S3 is the default data lake for ML. RDS and DynamoDB hold application data, EBS and EFS are block and shared file storage, and OpenSearch handles search indexes and vectors.
- S3 input modes: File mode downloads everything first and only fits data that fits the disk. Fast file mode streams objects on demand, so training starts without a full download. Pipe mode is legacy and mostly replaced.
- FSx for Lustre gives the highest throughput for repeated, heavy training. EFS is simpler and shared across jobs and users.
- Capacity fixes: a full disk or a slow start points to fast file mode, an idle GPU points to FSx for Lustre, and millions of tiny files should be combined into larger ones.
- Trap: ignoring compliance in the storage choice. Encryption, Region, and retention rules matter.

**Streaming Ingestion (Lesson 02)**

- Data Streams collect, Firehose delivers, Flink computes, and MSK fits an existing Kafka ecosystem.
- Firehose lands a stream in S3 as files without servers, with optional Lambda transformation and conversion to Parquet.
- Real-time features: Kinesis stream into Flink with 5-minute windows, into the online Feature Store, read by the endpoint for a fraud score in milliseconds.
- Lambda handles light per-record transforms. Spark or Flink handle heavy, stateful logic.
- Traps: Firehose for windowed analytics (the answer is managed Flink), Data Streams just to land files (the answer is Firehose), and hourly batch for second-level fraud.

**Formats and Merging Sources (Lesson 03)**

- Columnar formats (Parquet, ORC) read only the needed columns and suit wide tables. Row formats (CSV, JSON) suit streaming records and small data. JSON Lines is for events and FM fine-tuning data.
- Merging: Glue for serverless Spark ETL, Spark on EMR for very large or custom joins, Athena for ad hoc SQL over S3.
- Target leakage: join point-in-time on event time, and only use data known at prediction time. Joining on today's customer table gives great offline scores but fails in production.

**Vector Stores and Multimodal Data (Lesson 04)**

- A vector store embeds content, indexes the vectors with metadata, and returns the nearest top-k neighbours.
- Options: OpenSearch for high query rates and hybrid search, RDS or Aurora pgvector for vectors beside tables, S3 Vectors for the lowest cost at scale.
- The index dimension must equal the embedding model's output. Bedrock Knowledge Bases is the least-effort choice for RAG.
- Multimodal: raw media in S3, metadata and vectors beside it. Exact codes need hybrid search and not semantic search alone.

**Transformation Tools (Lesson 05)**

| Need | Tool |
|---|---|
| Analyst, no code, repeatable | Glue DataBrew |
| Nightly serverless code ETL | AWS Glue |
| Petabytes, custom Spark tuning | Spark on EMR |
| ML features and leakage check | Data Wrangler (now in Canvas) |
| Custom script step in a pipeline | SageMaker Processing |

**Feature Engineering and Feature Store (Lesson 06)**

- Scaling: normalization to 0–1 for distances such as k-NN, standardization for linear models and neural nets, log transform for skewed values.
- Binning, feature splitting, one-hot encoding for unordered categories, label encoding for ordered ones.
- Split first, then fit transforms on the training set only, and apply the same code at serving.
- Feature Store: the online store serves the latest record with low-millisecond reads for real-time inference. The offline store keeps full history in S3 for training and batch prediction.

**Embeddings and RAG Document Prep (Lesson 07)**

- Embeddings turn text or images into vectors, and similar meaning gives nearby vectors. Titan Text Embeddings V2 takes up to 8,192 tokens and uses 1,024 dimensions by default.
- Use the same model and settings for indexing and querying.
- Parsing: the default parser for plain text, Bedrock Data Automation or an FM parser for complex PDFs.
- Chunking: fixed-size, hierarchical for precise match plus fuller context, semantic for topic-shifting text. Test per document type, and tag metadata for filters and citations.

**Masking, PII and FM Training Data (Lesson 08)**

- Masking hides part of a value, redaction removes it, and pseudonymization replaces identities.
- Finding PII: Macie in S3, Comprehend in text, Bedrock Guardrails in prompts and responses, Glue and DataBrew to mask or hash columns.
- Supervised fine-tuning needs labelled JSONL prompt-response pairs. Continued pre-training uses unlabelled domain text. Distillation uses prompts that a teacher model answers.
- Validate schema, content, and length of every record, and screen the dataset for harmful content.

**Data Quality, Cleaning and Labelling (Lesson 09)**

- Glue Data Quality (DQDL rules) stops bad data automatically in pipelines. DataBrew offers profiles and rules for analysts.
- Outliers: investigate before deleting. Fix data errors, cap real extremes, and keep the signal itself, such as the fraud you want to find.
- Missing data: drop only when few rows are affected. Otherwise impute and add a missing flag.
- Deduplicate on keys, check row counts after every join, and avoid duplicates across train and test splits.
- Labelling: SageMaker Ground Truth (closed to new customers), FM pre-labelling with human review, clear instructions, and consensus plus audits.

**Bias and Class Imbalance (Lesson 10)**

- Bias sources: selection, measurement, label bias, and proxy features such as a postcode.
- Clarify bias metrics: CI measures class imbalance of a facet, DPL the difference in label rates, KL and JS the distribution divergence.
- Mitigation: stratified splitting, shuffling, augmentation, and removing proxies, not only the protected attribute.
- Imbalance: oversample (duplicate or SMOTE) only after splitting, undersample loses information, class weights penalize minority errors.
- Metrics: accuracy hides the minority class on rare events. Use precision, recall, F1, PR-AUC, and the confusion matrix.

**Takeaway**

Domain 1 comes down to one habit: match the service to scale, latency, and effort, and never leak information from the future or from the test set into training.

---

## October 24, 2026

**AWS MLA-C02 | New Study Material for the Retake**

Today I spent the day searching for a course that works like the StackSessions-style material I used before, but for the MLA-C02 exam. I found one at last: "MLA-C02: AWS Certified Machine Learning Engineer Associate — Full Course" by Core Concept Learning, a YouTube playlist with 42 videos.

**What the Course Covers**

- 35 lessons that follow the official exam blueprint task by task.
- 5 scenario walkthroughs and 2 practice exams.
- Each lesson covers the key concepts, the exam traps, and self-check questions with answers.
- It follows the four domains and weights of the exam guide: Domain 1 (28%), Domain 2 (24%), Domain 3 (24%), and Domain 4 (24%).
- The first lessons cover Domain 1, for example data sources and storage (S3 modes, FSx, EFS), streaming ingestion (Kinesis, Firehose, Flink), and data formats (Parquet, CSV, JSON).

The channel says the facts are checked against AWS documentation, but also that it is unofficial study material and is not affiliated with or endorsed by Amazon Web Services. I will treat the AWS documentation and the official exam guide as the final reference.

**Why It Fits My Retake**

The result from October 23 showed Domains 1, 3, and 4 as Needs Improvement and Domain 2 as Meets Competencies. The blueprint order of this course lets me go through those domains in a structured way. The exam traps in each lesson target the depth I was missing, and the self-check questions give me a direct check after each topic.

**Retake Plan**

1. Start tomorrow with the course, beginning with Domain 1, which has the highest weight.
2. After each lesson, match it against my own missed-question lists and rework the weak spots.
3. Use the two practice exams in the course as a checkpoint before booking the retake.
4. Book the retake for after the 14-day waiting period.

**Open Item | Udemy Voucher**

The Udemy and AWS cases about the missing MLA voucher are still open. I will keep the invoice and screenshots as evidence and ask for a written answer.

**Takeaway**

The first attempt showed a gap in depth and not in effort. A course that follows the blueprint, explains the exam traps, and comes with practice exams is a better base for the retake than more volume alone.

---

## October 23, 2026

**AWS MLA-C02 Beta | First Attempt: 667 / 720**

Today I took the Beta AWS Certified Machine Learning Engineer – Associate exam (ME1-C02) at 11:30 Berlin time. I did not pass. My score was 667, and the minimum to pass is 720, so I am 53 points short.

**Result Breakdown**

| Domain | Weight | Result |
|---|---|---|
| 1: Data Preparation for ML and AI | 28% | Needs Improvement |
| 2: ML Model and FM Development | 24% | Meets Competencies |
| 3: Deployment and Orchestration of ML and AI Workflows | 24% | Needs Improvement |
| 4: Operating, Monitoring, and Securing ML and AI Solutions | 24% | Needs Improvement |

The exam uses compensatory scoring, so I do not have to pass each domain on its own. AWS also notes that section-level feedback is less reliable than the total score. I treat it as a direction and not as an exact measurement.

**Reflection**

I did not have a good feeling during the exam, and the result confirms it. I answered 85 questions by 12:50 and was on schedule. What was missing was depth, not time or knowledge of the basics.

- Practice questions gave me breadth, but the scenarios required deeper reasoning about trade-offs.
- Domains 1, 3, and 4 together make up 76% of the scored items, so that is where the lost points are.
- Domain 2 is solid and does not need much more time.

**Retake Plan**

I can retake the exam after 14 days. By my own count that is November 6, 2026 at the earliest, and I will check the date when I book.

1. Sort my missed-question lists by domain and focus on Domains 1, 3, and 4.
2. Build small hands-on labs for data preparation, deployment options, pipelines, drift monitoring, and security.
3. Read the explanations of wrong answers, especially why the other options are wrong.
4. Keep only general topic notes and no exam questions, as required by the Candidate Code of Conduct.

**Open Item | Udemy Voucher**

The original voucher case with Udemy and AWS is still unresolved, and there is no written explanation yet. I will keep the case open, keep the invoice and screenshots as evidence, and check whether the retake needs to be paid for again.

**Takeaway**

667 against 720 is a clear and fixable gap. Two weeks of targeted, hands-on work on three domains is a better plan than more volume. The attempt gave me an honest map of what to fix.

---

## October 22, 2026

**AWS MLA-C02 | Exam Booked for Tomorrow**

No reply came from AWS or Udemy, so I followed through on my plan. I paid for and booked the beta exam ME1-C02. It is tomorrow, October 23, at 11:30 Berlin time.

**Final Review**

- Did a last review of the weak areas I collected over the past few weeks.
- Went through the topics I had missed most often in practice.
- Kept the session focused and did not try to learn anything new at this stage.

The previous days added up to 290 practice questions between October 17 and 21, and today's review rounds off the preparation. I feel ready.

```text
Oct 17:  40 questions
Oct 18: 100 questions
Oct 19:  50 questions
Oct 20:  40 questions
Oct 21:  60 questions
Total:  290 questions in five days
Oct 22: final review of weak areas (no new topics)
```

**Voucher Status | Still Open**

- AWS has still not replied.
- Udemy has not sent anything beyond the acknowledgement email.
- The old MLA voucher is still unexplained, and I have no refund confirmation.

I paid for the exam separately so the open case would not delay the roadmap. I will keep both cases open, ask for a written answer, and pursue a refund or reinstatement after the exam. The invoice and screenshots stay saved as evidence.

**Exam Day Checklist**

1. Sleep well and eat before the exam.
2. Check the booking details, time, and ID requirements.
3. Prepare the testing environment, if I take it online.
4. Stay calm and manage the time per question.

**Next Steps**

1. Take the MLA-C02 beta exam tomorrow at 11:30.
2. Follow up with AWS and Udemy in writing afterwards.
3. Update the roadmap and GitHub notes with the result.

**Takeaway**

The booking is done and the preparation is complete. The voucher problem is only a cost issue, so I will deal with it after the exam.

---

## October 21, 2026

**AWS MLA-C02 | Return Flight and Exam Decision**

Today I flew back to Cologne. During the flight I answered 60 more questions in the MLA-C02 app. Since October 17, that makes 290 practice questions in five days (40 + 100 + 50 + 40 + 60).

**Practice Progress**

```text
Oct 17:  40 questions
Oct 18: 100 questions
Oct 19:  50 questions
Oct 20:  40 questions
Oct 21:  60 questions
Total:  290 questions in five days
```

**Corfu | Takeaways**

Corfu is definitely worth a visit, but only for a few days. It is a small island, so the main attractions are limited. That length of stay was enough to relax before the exam.

**Voucher Status | Decision**

- AWS has still not replied.
- Udemy has not sent anything beyond the acknowledgement email.
- I have no written explanation for the missing MLA voucher and no refund confirmation.

I will pay for the beta exam again, since waiting longer only risks delaying the roadmap. I am not giving up on the old voucher. I will keep both cases open and ask for a written answer, so I can still pursue a refund or reinstatement afterwards.

**Next Steps**

1. Book and pay for the MLA-C02 beta exam now that I am back in Cologne.
2. Keep reviewing lightly until exam day.
3. Follow up with AWS and Udemy in writing and keep the invoice and screenshots as evidence.
4. Keep the GitHub notes up to date.

**Takeaway**

Practice is steady at 290 questions in five days. The voucher problem is only about cost and logistics, so I am paying again and moving on.

---

## October 20, 2026

**AWS MLA-C02 | Practice Continues, Voucher Still Open**

Today I answered 40 more questions in the MLA-C02 app. Since October 17, that makes 230 practice questions in four days (40 + 100 + 50 + 40).

**Practice Progress**

```text
Oct 17:  40 questions
Oct 18: 100 questions
Oct 19:  50 questions
Oct 20:  40 questions
Total:  230 questions in four days
```

**Corfu | Off-Road Day**

It was an action-packed day on Corfu. I drove an off-road go-kart and rented a 600 cc buggy. I can recommend both. It was a good break from studying, and I still kept up the daily practice.

**Voucher Status | No Updates**

- Udemy has not sent any update since the acknowledgement email.
- AWS has still not replied.
- I have no written explanation for the missing MLA voucher and no refund confirmation.

The most likely outcome is that I will have to pay for the exam again. I will decide on that once I am back in Cologne. I will keep both cases open and ask for a written answer, so I can still pursue a refund afterwards.

**Next Steps**

1. Keep reviewing lightly before the exam.
2. Follow up with Udemy and AWS if they stay silent.
3. Book and pay for the MLA-C02 exam after returning to Cologne, unless the voucher is restored.
4. Keep the GitHub notes up to date.

**Takeaway**

Practice is steady at 230 questions in four days. The voucher problem is a cost issue and not a knowledge issue, so I will not let it delay the exam.

---

## October 19, 2026

**AWS MLA-C02 | Practice Continues & Udemy Replies**

Today I answered another 50 questions in the MLA-C02 app. Since October 17, that makes 190 practice questions in three days (40 + 100 + 50).

**Practice Progress**

```text
Oct 17:  40 questions
Oct 18: 100 questions
Oct 19:  50 questions
Total:  190 questions in three days
```

**Corfu | Blue Lagoon Boat Trip**

I spent the day on a rental boat that I was allowed to drive. We went to the Blue Lagoon, an island near Kavos on Corfu. It was a good way to switch off before the exam, and I still fit in the practice session.

**Voucher Status | First Reply from Udemy**

Udemy replied for the first time. The email only says that they take my request seriously and have forwarded it to the department that handles it.

- It contains no explanation of why the MLA voucher disappeared.
- It does not say whether the voucher is still active, replaced, or cancelled.
- It does not mention a refund or a timeline.

This is an acknowledgement, not a resolution. I still have no written confirmation about the voucher or a possible refund, and AWS has not replied.

**Plan**

- My working assumption stays the same: if there is no solution by the time I am back in Cologne, I will pay for the exam again.
- I will keep the Udemy case open and ask for a written answer once the department responds.
- The voucher expires on December 31, 2026. Any refund can still be pursued after I book the exam.

**Next Steps**

1. Keep reviewing lightly and rest in Corfu.
2. Follow up with Udemy and AWS if I hear nothing.
3. Book the MLA-C02 exam after returning to Cologne, unless the voucher is restored.
4. Keep the GitHub notes up to date.

**Takeaway**

Practice is on track at 190 questions in three days. Udemy has acknowledged the case, but nothing has changed yet. I will not let the open question hold up the exam.

---

## October 18, 2026

**AWS MLA-C02 | Final Practice Sprint on the Way to Corfu**

Today I flew to Corfu and answered 100 MLA-C02 practice questions during the flight. The last stretch before the exam is well covered, and I feel ready.

**Practice Session**

- 100 questions answered in the MLA-C02 app during the flight.
- This comes on top of the 40 questions from yesterday.
- The goal now is to keep the knowledge fresh and not cram.

```text
Oct 17: 40 questions
Oct 18: 100 questions
Total over two days: 140 questions
```

**Corfu | Reset Before the Exam**

Corfu is a good place to slow down. The people are relaxed, and the weather is better than in Cologne. A few calm days now should help me go into the exam focused.

**Voucher Status — Still Unresolved**

Neither AWS nor Udemy has replied yet, so I have no confirmed explanation for the missing MLA voucher and no refund confirmation.

- The voucher expires on December 31, 2026.
- My working assumption is that I will pay for the exam again once I am back in Cologne.
- I will keep both support cases open and ask for a written answer on the old voucher and any possible refund.

This is a pragmatic decision. The administrative blocker should not delay the roadmap, and any refund can still be pursued afterwards.

**Next Steps**

1. Rest and reset in Corfu, with light review only.
2. Follow up with AWS and Udemy if they still have not answered.
3. Book and pay for the MLA-C02 exam after returning to Cologne, unless the voucher is restored.
4. Keep the GitHub profile and roadmap notes up to date.

**Takeaway**

140 practice questions in two days show the preparation is solid. The voucher problem is only a cost and logistics issue, not a knowledge issue, so I will resolve it separately and keep moving toward the exam.

---

## October 17, 2026

**AWS MLA-C02 | Continued Practice & Voucher Investigation**

Today I answered 40 questions in the MLA-C02 prep app to reinforce knowledge while the exam booking issue remains unresolved.

**Voucher Status — New Inconsistency Discovered**

Discovered that my Machine Learning Engineer – Associate voucher is no longer visible in Udemy's certification voucher overview.

- The original invoice still documents the purchase on April 29, 2026: €167.99 for the exam voucher plus a retake.
- The purchase history shows a generic entry named `Certification Voucher 351 Prüfungsgutschein`.
- The refunds section shows no pending or completed refunds.
- The other AWS vouchers remain visible, but the MLA voucher is missing.

There is no confirmed explanation yet. AWS may have coordinated with Udemy, but that is only speculation—not evidence of a refund or a resolution.

Prepared a detailed message for Udemy requesting clarification of:

- The voucher's current status.
- The changed purchase description.
- Any refund activity.
- Whether AWS or Pearson VUE contacted them.

**AWS Support & Booking Deadline**

AWS has still not responded to my voucher support ticket.

- The voucher expires on December 31, 2026.
- No other Associate-level certification is planned after MLA-C02.
- Leaving the voucher unused would mean losing an already-paid purchase.

My deadline remains unchanged: if there is no workable solution after my Greece holiday, which ends on October 21, I will pay for the beta exam separately and proceed with the roadmap.

**GitHub Profile Maintenance**

Continued maintaining my GitHub profile and removed the outdated Romania location information. I am actively based in Cologne again, and my public profile should reflect that.

**Open Source | LUML Outreach**

Prepared a reply to Oleh about LUML, an open-source MLOps platform built around coding agents.

- I have looked at the GitHub repository and was impressed by the first impression.
- I have not yet tested the platform or its MLflow plugin.
- The reply distinguishes initial interest from hands-on evaluation rather than claiming experience I do not have.

**Next Steps**

1. Clarify the missing voucher directly with Udemy and continue pursuing the AWS support case.
2. Keep knowledge fresh through practice and targeted review of the remaining weaknesses.
3. Move forward with exam booking after the holiday rather than wait indefinitely.
4. Keep GitHub accurate and aligned with the final stretch of the roadmap.

**Takeaway**

Today combined continued exam practice, portfolio maintenance, and a closer investigation of the voucher issue. A missing voucher is not proof of a refund—I need a documented explanation, but I will not let the administrative blocker hold up the roadmap indefinitely.

---

## October 16, 2026

**AWS MLA-C02 | Targeted Retest — Previous Mistakes**

Today I completed a 12-question retest covering the concepts I answered incorrectly in the earlier diagnostic quizzes.

- Result: **9 / 12 correct (75%)**.
- Correctly answered new scenarios on Clarify pre-training bias, asynchronous inference, leakage-safe resampling, XGBoost, Comprehend PII redaction, Inferentia, Ground Truth, distillation evaluation, and batch size.
- Three topics still need reinforcement.

**Remaining Weaknesses**

### Hyperparameter Tuning

Use **Bayesian optimization plus automatic early stopping** for expensive training jobs, not a wide grid search.

### NLP Evaluation Metrics

- **ROUGE** — recall-oriented overlap, useful for summarization.
- **BLEU** — precision-oriented overlap.
- **BERTScore** — semantic similarity.

### Training Instability

For loss spikes or NaN values:

- Apply gradient clipping.
- Lower the learning rate or use warm-up.
- Do **not** remove input normalization.

All three remaining mistakes were multiple-response questions where I selected one correct and one incorrect option. I need to justify each selected answer independently rather than recognize only the main concept.

**AWS Support | Still No Response**

AWS has still not replied to my support ticket about redeeming the exam voucher for the MLA-C02 beta exam (ME1-C02). I am becoming increasingly impatient with the unresolved booking issue.

- I already paid for the voucher at the beginning of this roadmap.
- It expires on December 31, 2026.
- No further Associate-level exam is planned after MLA-C02.
- Paying separately would mean leaving the original voucher unused.

**Travel and Booking Deadline**

I will be on a short holiday in Greece from Sunday, October 18, through Wednesday, October 21.

I will continue studying in the meantime, focusing on the three remaining retest weaknesses and keeping the broader material fresh.

If there is still no workable solution from AWS after the holiday, I will pay for the beta exam myself and proceed without using the already-purchased voucher. I do not want this administrative issue to delay the final stretch of my roadmap indefinitely.

**Takeaway**

The retest narrowed the remaining weaknesses to three specific concepts. I now also have a clear deadline for the voucher issue: after the holiday, I will move forward with the exam rather than keep waiting.

---

## October 15, 2026

**AWS MLA-C02 | Final Coverage Quiz — 13 / 13 Correct**

Today I completed the final 13-question coverage quiz, targeting the topics previously identified as untested or only partially tested.

- Today's result: **13 / 13 correct (100%)**.
- Combined result across all six diagnostic sessions: **101 / 113 correct (89.4%)**.
- Completed the planned topic-level mapping across all four MLA-C02 domains. This marks the end of the coverage pass—not proof that every facet of every skill has been mastered.

**Topics Tested Today**

- Extracting RDS data without overloading production.
- Serverless Spark ETL with AWS Glue and job bookmarks.
- Automated data and model-quality tests in ML CI/CD.
- Detecting invalid outputs and failures in data workflows.
- CloudWatch dashboards and alarms for inference endpoints.
- Interpretable model selection for credit decisions.
- Prompt engineering before model fine-tuning.
- Comprehensive RAG evaluation with automated and human assessment.
- Managed GPU inference for steady, latency-sensitive traffic.
- Bedrock Provisioned Throughput.
- Query-time retrieval, filtering, reranking, and generation.
- Agent runtime infrastructure, session isolation, and scoped tool access.
- Bedrock credential options.

**Exam Booking | AWS Support Still Unresolved**

I still have not received a response from AWS about the exam voucher redemption issue.

- The voucher was purchased at the beginning of this roadmap.
- It expires on December 31, 2026.
- No further Associate-level exam is planned after MLA-C02, so using it for another certification is not a practical alternative.
- Paying separately would leave an already-paid voucher unused.

I will set a firm deadline for a resolution. I cannot leave the roadmap on hold indefinitely while waiting for support. Once that deadline is reached, I will decide how to proceed with booking while continuing to pursue a solution for the voucher.

**Roadmap Status**

I feel exam-ready and am now in the final stretch of the roadmap. The focus shifts from broad topic coverage to keeping knowledge fresh, revisiting known mistakes, and resolving the booking blocker.

**Takeaway**

The final coverage quiz is complete with 13/13 correct. Preparation now needs a clear endpoint—and the unresolved voucher issue needs a deadline rather than an indefinite wait.

---

## October 14, 2026

**AWS MLA-C02 | Two Diagnostic Quizzes — Remaining Exam Guide Topics**

Today I completed two additional 20-question quizzes covering previously untested topics from the MLA-C02 exam guide.

| Assessment | Result |
|---|---:|
| Quiz 4 — Additional data, training, deployment, and operations topics | 17 / 20 (85%) |
| Quiz 5 — Remaining ML, GenAI, agent, and infrastructure topics | 18 / 20 (90%) |
| Today's combined result | 35 / 40 (87.5%) |
| All five diagnostic quizzes | 88 / 100 (88%) |

**Quiz 4 — Topics Tested**

- Training storage with FSx for Lustre and S3.
- Kinesis hot partitions and ingestion throughput.
- Firehose record transformation with Lambda.
- Class imbalance, resampling, and evaluation without data leakage.
- Missing-value imputation and outlier handling.
- SageMaker built-in algorithms and PyTorch script mode.
- Training instability, learning rates, and gradient clipping.
- Managed Spot Training with checkpoints.
- Large-model inference with multi-GPU tensor parallelism.
- SageMaker hosting, boto3 deployment sequence, and VPC configuration.
- Blue/green deployment, traffic shifting, and automatic rollback.
- CodeBuild permissions for ECR.
- Batch Transform, production A/B testing, latency metrics, and scheduled scaling.
- S3 and KMS permissions for encrypted training data.

Three incorrect answers:

- Oversampling must happen after splitting, on the training split only.
- XGBoost fits tabular churn prediction; BlazingText Word2Vec does not.
- Training loss spikes or NaNs call for a lower learning rate and gradient clipping, not additional layers.

**Quiz 5 — Topics Tested**

- Spark broadcast joins and shared training storage with EFS.
- Continued pre-training and model distillation data.
- Data parallelism versus model parallelism.
- Ensemble quality, latency, and cost trade-offs.
- Batch size, optimizer updates, and training-memory requirements.
- Production quality evaluation with delayed ground-truth labels.
- Serial multi-container inference pipelines.
- Infrastructure-as-code resource references.
- GPU inference scaling and model-loading overhead.
- Agent tool interfaces, authentication, and authorization.
- CodeConnections, CodePipeline, and CodeBuild responsibilities.
- Customized model versioning, evaluation, promotion, and rollback.
- Distributed tracing and agent cost per completed task.
- Incremental embedding updates.
- CloudTrail versus Config.
- Indirect prompt injection and least-privilege tool access.

Two incorrect answers:

- Evaluate a distilled student model on a separate held-out dataset, not only on its training examples.
- Increasing batch size reduces optimizer updates per epoch; the number of examples processed per epoch stays unchanged.

**Assessment**

Deployment, operations, and security remain consistent strengths. The clearest remaining gaps are ML methodology: training mechanics, algorithm selection, resampling, and evaluation.

These are self-created diagnostic quizzes, not official practice exams. I treat the results as evidence of progress, not a guarantee of passing.

**AWS Support | Voucher Issue Still Unresolved**

AWS has not yet responded to my support ticket about redeeming the voucher for the MLA-C02 beta exam (ME1-C02).

- I already paid for the voucher at the beginning of this roadmap.
- No other Associate-level exam is planned after MLA-C02, so using it for another certification is not a practical fallback.
- The voucher expires on December 31, 2026.
- Paying for the beta separately would leave the original voucher unused and potentially turn that purchase into a financial loss.

A concrete resolution from AWS is therefore essential. The issue is not just booking convenience—it is being able to use an already-paid voucher before it expires.

**Next Steps**

1. Consolidate the five mistakes from today's quizzes in the error log.
2. Reinforce ML fundamentals with new scenarios rather than memorized answers.
3. Follow up with AWS on the unresolved voucher ticket.
4. Complete the exam booking once the voucher issue is resolved.

**Takeaway**

Today's two quizzes broadened the assessment and produced an 87.5% combined score. The remaining learning work is focused, while the unresolved voucher issue remains the administrative blocker.

---

## October 13, 2026

**AWS MLA-C02 | Exam Booking Blocked by Voucher Redemption**

Today I tried to book the MLA-C02 beta exam (ME1-C02) with my exam voucher. Pearson VUE could not redeem the voucher for the beta, so I opened a support ticket with AWS Certification.

**Booking Status**

- AWS support is expected to reply within 24 hours.
- If there is no solution, I will pay the beta exam fee directly. The beta costs less than the standard exam.
- The exam is a single attempt, so I will not book a date until the payment path is clear.

```text
Voucher redemption via Pearson VUE → failed
        ↓
AWS Certification support ticket opened
        ↓
reply expected within 24 hours
        ↓
fallback: pay the beta fee directly
        ↓
book the exam date only after the payment path is clear
```

**Study Plan While Waiting**

- Keep doing relaxed MLA-C02 practice questions to reinforce topics.
- Continue working through the remaining missed-question backlog in the app.
- Re-read the error log, especially:
  - The precision/recall threshold rule.
  - Clarify vs. Model Monitor.
  - Comprehend vs. Macie.
  - Inference deployment options.

**Current Status**

- Diagnostic quizzes: 15/20, 18/20, and 20/20 (53/60 total).
- Readiness: I feel exam-ready; only the booking step is open.

**Takeaway**

Beta exams add administrative friction, and voucher issues are not something I can fix with more studying. The right response is to escalate through the correct channel (AWS support), keep a fallback (paying the fee), and use the waiting time to keep knowledge fresh without cramming.

---

## October 12, 2026

**AWS MLA-C02 | Third Diagnostic Quiz — GenAI, RAG, and Agents**

Today I completed a third 20-question diagnostic quiz focused on exam-guide skills that were not covered in the first two quizzes, with an emphasis on generative AI, RAG, and agents.

**Quiz Result**

```text
20 / 20 correct — 100%
```

| Quiz | Focus | Result |
|---|---|---:|
| Quiz 1 | All domains, baseline | 15 / 20 (75%) |
| Quiz 2 | Remaining standard skills | 18 / 20 (90%) |
| Quiz 3 | GenAI, RAG, and agents | 20 / 20 (100%) |
| **Total** | | **53 / 60 (88.3%)** |

The topics covered included:

- Embedding consistency in RAG.
- Text preprocessing.
- Training-data integrity.
- Bias across multimodal data.
- Foundation Model selection.
- Reranking and hybrid retrieval.
- MLflow on SageMaker AI.
- Human evaluation in Amazon Bedrock.
- Knowledge Base refresh cycles.
- Agent sessions and versioning.
- Prompt Management.
- Prompt testing in CI/CD.
- Bedrock observability and agent tracing.
- Token-cost control.
- Container vulnerability scanning.
- Least-privilege IAM with `iam:PassRole`.

**Assessment**

- The earlier weaknesses in model tuning, evaluation metrics, and service boundaries are closed in these quizzes.
- I wrote the quizzes with distinct answer options, so real exam questions with closer distractors may be harder.
- A small number of exam-guide skills remain untested, mostly in areas covered by my DEA-C01 and SAA-C03 background.

The results are encouraging, but I am treating them as diagnostic evidence rather than a guarantee of beta-exam performance.

**Exam Booking**

- I plan to book the MLA-C02 beta exam (ME1-C02) tomorrow.
- Booking requires a call to Pearson VUE because the voucher cannot yet be redeemed online for the beta.
- The beta is a single attempt: **85 questions in 170 minutes**.

**Takeaway**

Three diagnostic quizzes moved my score from **75% to 100%** and closed the GenAI, RAG, and agent gaps I had identified. I feel exam-ready; the remaining steps are administrative—voucher redemption and booking—plus a final review of my error log.

---

## October 11, 2026

**AWS MLA-C02 | Second Diagnostic Quiz — Remaining Exam Guide Topics**

Today I completed a second 20-question diagnostic quiz built from the official MLA-C02 exam guide. It covered skills that were not tested in the first quiz.

**Quiz Result**

```text
18 / 20 correct — 90%
```

| Domain | Quiz 2 | Quiz 1 |
|---|---:|---:|
| Domain 1 — Data Preparation for ML and AI | 5 / 6 | 4 / 6 |
| Domain 2 — ML Model and Foundation Model Development | 5 / 5 | 2 / 5 |
| Domain 3 — Deployment and Orchestration | 5 / 5 | 5 / 5 |
| Domain 4 — Operating, Monitoring, and Securing | 3 / 4 | 4 / 4 |
| **Total** | **18 / 20 (90%)** | **15 / 20 (75%)** |

The improvement in Domain 2 — from 2/5 to 5/5 — follows the targeted review of hyperparameter tuning, overfitting, evaluation metrics, and explainability.

The quizzes used different questions and small samples, so I treat the result as a good signal rather than proof of readiness.

**Gaps Identified**

### Human Labeling

- **SageMaker Ground Truth** organizes human labeling workflows for training data.
- **Amazon Rekognition** analyzes image and video content using pre-built models and does not manage labeling jobs.

### AWS Inference and Training Silicon

- **AWS Inferentia2 (Inf2)** is designed for cost-efficient deep learning inference.
- **AWS Trainium (Trn1)** is designed for deep learning training.

```text
Inferentia (Inf2) → inference
Trainium (Trn1)   → training
```

**Decision Rules Added to the Error Log**

- Human labeling workflow for training data → **SageMaker Ground Truth**.
- Pre-built content analysis → **Rekognition** for image/video or **Comprehend** for text.
- Cost-efficient deep learning inference on AWS silicon → **Inferentia (Inf2)**.
- Deep learning training on AWS silicon → **Trainium (Trn1)**.

**Coverage So Far**

Both quizzes together cover roughly one third of the skills in the exam guide.

Still untested:

- Foundation Model selection and RAG architecture patterns.
- Embedding models and multimodal data preparation.
- Agent infrastructure, agent state, and agent deployment pipelines.
- Prompt Management and prompt testing.
- CloudWatch generative AI observability and agent monitoring.
- Token cost management and CI/CD security.

**Next Steps**

1. Take a third quiz tomorrow focused on the untested GenAI, RAG, and agent skills.
2. Book the MLA-C02 beta exam (ME1-C02) after reviewing the result of that quiz.
3. Finish the remaining missed-question review backlog from the app.

**Takeaway**

Two diagnostic quizzes show a strong base in data, deployment, and security. The booking decision depends on the third quiz, because the beta is a single attempt and the untested GenAI and agent topics are the largest remaining risk.

---

## October 10, 2026

**AWS MLA-C02 | Official Exam Guide Review & Knowledge Assessment**

Today I reviewed the complete official MLA-C02 exam guide and used it to create a realistic 20-question diagnostic quiz across all four exam domains.

**Quiz Result**

```text
15 / 20 correct — 75%
```

| Domain | Result | Assessment |
|---|---:|---|
| Domain 1 — Data Preparation for ML and AI | 4 / 6 | Solid data and cloud foundation |
| Domain 2 — ML Model and Foundation Model Development | 2 / 5 | Main learning gap: ML evaluation, tuning, and GenAI-specific concepts |
| Domain 3 — Deployment and Orchestration | 5 / 5 | Strong |
| Domain 4 — Operating, Monitoring, and Securing | 4 / 4 | Strong |

My previous AWS certifications, especially DEA-C01 and SAA-C03, clearly transfer well to:

- Data ingestion.
- Storage.
- Deployment.
- Orchestration.
- Networking.
- IAM.
- Monitoring.
- Cost optimization.

The remaining work is concentrated in ML-specific decision-making and newer GenAI topics.

**Gaps Identified**

- SageMaker Clarify for pre-training bias analysis versus Model Monitor for production monitoring.
- Amazon Comprehend PII detection and redaction versus Amazon Macie for sensitive-data discovery in S3.
- SageMaker Automatic Model Tuning: Bayesian optimization and early stopping for expensive training jobs.
- NLP evaluation metrics: ROUGE for recall-oriented summarization overlap and BERTScore for semantic similarity.
- SageMaker Asynchronous Inference for large payloads and long-running inference with delayed results.
- Precision/recall threshold selection based on business costs and manual-review capacity.

**Decision Rules Added to the Error Log**

- Training-data bias before model training → **SageMaker Clarify**.
- Production drift or baseline deviation → **SageMaker Model Monitor**.
- Text PII redaction before NLP or fine-tuning → **Amazon Comprehend**.
- Sensitive-data discovery in S3 → **Amazon Macie**.
- Expensive hyperparameter tuning → **Bayesian optimization plus automatic early stopping**.
- Summarization evaluation → **ROUGE for recall-oriented overlap; BERTScore for semantic similarity**.
- Large payload, long inference, delayed response → **SageMaker Asynchronous Inference**.
- Costly false negatives → **prioritize recall and choose the classification threshold using precision-recall trade-offs and operational capacity**.

**Next Steps**

1. Finish the remaining missed-question review backlog.
2. Prioritize Domain 2: traditional ML evaluation, tuning, Foundation Model selection, RAG, and GenAI evaluation.
3. Review inference deployment patterns: real-time, serverless, asynchronous, batch, production variants, and shadow variants.
4. Complete a second MLA-C02 diagnostic after the targeted review.
5. Book the ME1-C02 beta exam once the remaining gaps are stable.

**Takeaway**

The exam guide confirmed that my data engineering, infrastructure, deployment, and security foundation is strong. The highest-value work now is not broad AWS revision; it is closing the specific ML, evaluation, RAG, and Foundation Model gaps that DEA-C01 and SAA-C03 did not cover.

---

## October 9, 2026

**AWS MLA-C02 | Missed Questions Review — Round 2**

Today I re-answered 26 more of my previously missed questions.

**Round 2 Result**

- **21/26 correct** — 80.8%.
- **5 questions** were still incorrect.
- Across both review sessions, I have answered 48 questions and got **40 correct** — 83.3%.

```text
Round 1: 22 questions — 19 correct
Round 2: 26 questions — 21 correct
Combined: 48 questions — 40 correct (83.3%)
Remaining missed-question backlog: 40
```

The repeated errors point to three areas: precision/recall threshold selection, choosing a model for a binary target, and AWS Glue `FillMissingValues`.

**Decision Rules Added to My Error Log**

- **Threshold selection:** When false negatives are costly, prioritize recall. Choose the threshold by comparing precision, recall, and the review team's capacity.
- **Binary target:** For a labeled binary target that needs an interpretable baseline, use a classification model and inspect its coefficients and validation metrics.
- **Glue `FillMissingValues`:** The transform creates a new column by default, such as `income_filled`, while retaining the original column.

**Next Steps**

1. Continue reviewing the remaining missed questions.
2. Revisit the precision/recall threshold questions, which I have missed more than once.
3. Verify service-specific details against AWS documentation before booking the MLA-C02 exam.

**Takeaway**

Repeated mistakes expose the concepts that need deeper review. The clearest pattern today was choosing evaluation thresholds based on business costs and operational capacity—not on a single metric in isolation.

---

## October 8, 2026

**AWS MLA-C02 | Missed Questions Review — Round 1**

Today I re-answered 22 of the 88 previously missed MLA-C02 questions and read the full explanation for every question.

**Round 1 Result**

- **19/22 correct**
- **86.36% accuracy**
- **3 questions still incorrect**
- Remaining missed-question backlog: **66**

```text
Previously missed: 88
Reviewed today:    22
Correct:           19
Still incorrect:    3
Remaining backlog: 66
Second-attempt accuracy: 86.36%
```

The result shows that reviewing the full explanation and actively re-answering the questions is already improving recall. The remaining errors are becoming more precise and topic-specific.

**Remaining Gaps Identified**

### Regression vs. Classification

- A continuous numeric target, such as travel time in minutes, requires **regression**.
- Binary classification predicts discrete class labels, such as on time or delayed.

```text
Continuous numerical value → Regression
Discrete class label       → Classification
```

### Precision and Recall Trade-Offs

When false negatives are costly and false positives are acceptable:

- Optimize for **recall**.
- Use precision-recall analysis to choose an appropriate decision threshold.

```text
Costly false negatives
        ↓
prioritize recall
        ↓
select threshold using precision-recall analysis
```

### AWS Glue FindMatches

Use AWS Glue FindMatches for entity resolution when records may represent the same real-world entity without sharing a unique identifier.

The workflow includes:

- Training with labeled examples.
- Applying the transformation to candidate records.
- Evaluating quality with labeled examples withheld from training.

This distinguishes FindMatches from simple exact-key deduplication.

**Additional Review Topics**

Today’s explanations also covered:

- SageMaker Model Cards vs. Data Cards.
- Glue ML Transform lifecycle and `Ready for use` status.
- Amazon Bedrock for managed foundation-model API access.
- SageMaker Production Variants for weighted traffic routing and rollback.
- SageMaker Autopilot default validation behavior.
- Logarithmic hyperparameter ranges.
- Foundation Model Evaluation with `fmeval`.
- Lambda container-image packaging limits.
- SageMaker Serverless Inference constraints.
- SageMaker Data Wrangler class-balancing operators.
- Fairness metric reference values.
- AWS Glue Data Catalog and Glue Schema Registry.

**Takeaway**

Revisiting missed questions produced an **86.36% second-attempt score**. The remaining errors are no longer broad gaps but precise distinctions between ML problem types, evaluation metrics, and AWS service capabilities.

I will continue reviewing the remaining 66 questions before booking the MLA-C02 exam.

---

## October 7, 2026

**AWS MLA-C02 | First Full Pass Complete ✓**

Today I answered the remaining questions. I have now seen all **321 questions** in the MLA-C02 prep app.

**Result of the First Pass**

- **88 questions** are currently marked as missed, about **27%** of the bank.
- That puts first-pass accuracy at roughly **73%** (233 of 321), counting each question once.
- Recent accuracy in the app was higher, at about 82%. This suggests the weak spots are concentrated in specific topics and not spread evenly.

```text
Questions in bank:        321
Questions currently missed: 88  (about 27%)
First-pass accuracy:      about 73%  (233 / 321)
Recent accuracy in app:   about 82%
```

**Next Steps**

1. Deep-review all 88 missed questions over the coming days.
2. For each one, write down why the correct answer is right and why each distractor is wrong.
3. Check the AWS documentation for every topic I got wrong.
4. Group the misses by exam domain and by service to find recurring gaps, especially around GenAI and Foundation Model topics.
5. Add a decision rule for each recurring mistake to the error log.
6. Re-run only the missed questions in the app until I answer them correctly without hesitation.
7. **Book the exam** (ME1-C02 beta) once the review is finished and the voucher redemption issue is confirmed fixed.

**Takeaway**

Seeing every question once only gives a baseline. The real learning happens in the review of the misses, so that is where the time goes now.

---

## October 6, 2026

**AWS MLA-C02 | Practice Questions & Reality Check**

Today I answered 50 more questions in the MLA-C02 prep app. Current accuracy: **82%**.

- If the app's question quality can be trusted, this score would already be a clear pass level.
- The "new questions only" mode is **still not implemented**. The developer has not yet announced a release.

**Repeated Questions: Upside and Downside**

- Possible upside: seeing the same questions repeatedly reinforces the correct answers through spaced repetition.
- Possible downside: repeated questions inflate the score, because some correct answers come from recognition rather than understanding.

**Reality Check**

- The app is a third-party question bank, not an official AWS source, so 82% is a signal and not a guarantee.
- Before booking, I want to validate the result against the official MLA-C02 exam guide and a second source of questions.
- I still plan to deep-review all incorrect answers, with a focus on GenAI and Foundation Model topics.

**Next Steps**

1. Finish the first pass through all 321 questions.
2. Deep-review every incorrect answer against the AWS documentation.
3. Check accuracy on unseen questions separately from repeated ones.
4. Decide on a booking date for the ME1-C02 beta once the voucher redemption issue is fixed.

**Takeaway**

A high practice score is encouraging, but it only counts if it holds up on questions I have not seen before and matches the official exam scope.

---

## October 5, 2026

**AWS MLA-C02 | Practice Questions & Developer Feedback**

Today I answered 40 more questions in the MLA-C02 prep app.

- Continued the full pass through the 321-question bank.
- Still tracking bank coverage and accuracy on unseen questions myself, so repeated questions do not inflate my readiness picture.

**Developer Feedback | "New Questions Only" Mode**

I sent a feature request to the app developer asking for a practice mode that serves only unseen questions.

- The developer accepted it into the backlog and asked whether it should be a toggle in settings.
- My suggestion: a dedicated practice mode for new questions only, placed above or below the review-questions button.
- **Status: not implemented yet.** The developer will notify me when it ships.

**Next Steps**

1. Finish the first pass through all 321 questions.
2. Collect every incorrect answer.
3. Deep-review each one against the AWS documentation.
4. Turn recurring mistakes into decision rules in the error log.

**Takeaway**

A small, concrete feature request got a quick response. Until the feature ships, I measure progress through coverage and unseen-question accuracy instead of the overall score.

---

## October 4, 2026

**AWS MLA-C02 | Practice Questions**

Answered 40 more questions in the MLA-C02 prep app.

- The app still has no option to serve only new, unseen questions.
- Mixing in repeated questions inflates the score, because some correct answers come from recognition rather than understanding.
- Next step: send the developer a feature request for a "new questions only" mode, plus a filter for unseen or previously missed questions.

**Study plan (unchanged)**

1. Finish the full pass through all 321 questions.
2. Collect every incorrect answer.
3. Deep-review each one against the AWS documentation.
4. Turn recurring mistakes into decision rules in the error log.

**Takeaway**

Practice tools shape how you measure progress. Without a "new questions only" mode, I need to track coverage and unseen-question accuracy myself.

---

## October 3, 2026

**AWS MLA-C02 | Practice Questions**

Answered 50 more questions in the MLA-C02 prep app. The accuracy score is still very high.

- The app has no option to exclude previously missed questions and serve only new ones.
- That is a small drawback for coverage, but it also works as a free spaced-repetition check on whether I really learned the missed topics.
- Workaround: track unseen questions via the bank coverage metric and review the open mistakes separately.

**Exam readiness**

- Practice results and prior AWS experience suggest I could sit the MLA-C02 exam soon.
- Before booking, I still want to finish the full 321-question pass and deep-review every incorrect answer.
- Remaining focus: the GenAI/Foundation Model topics that go beyond the older MLA-C01 scope.

**Takeaway**

High practice scores only mean something if the weak spots are closed. Repeated questions test recall; new questions test understanding.

---

## October 2, 2026

**AWS MLA-C02 | Extended Exam Simulation**

Completed an extended exam in the MLA-C02 prep app: 30 questions, 90-minute timer, **73.3% correct**.

- Existing AWS experience and earlier certifications already cover a good share of the material.
- The result still shows clear knowledge gaps that need targeted work.

**Study plan**

1. Work through all 321 questions in the app once.
2. Collect every incorrect answer across the full question bank.
3. Deep-review each incorrect question: understand why the right answer is correct and why the distractors are wrong, then check the AWS documentation.
4. Log the recurring decision rules and weak domains in the error log.

**Voucher update**

- Support confirmed that the voucher is valid for all Associate-level exams.
- The only open issue is that the ME1-C02 beta exam (MLA-C02 beta) currently has problems with voucher redemption.
- This should be fixed before I am exam-ready, so it is no longer a concern.

**Takeaway**

A practice score of 73.3% is a solid baseline but not yet exam-ready. The goal now is to turn every wrong answer into a reusable rule instead of just repeating questions.

---

## October 1, 2026

**AWS Certification | MLA-C01 → MLA-C02 Transition**

Today I continued the transition from AWS Certified Machine Learning Engineer – Associate MLA-C01 to the new MLA-C02 version.

Because MLA-C01 was deprecated in September 2026, my certification goal now officially targets MLA-C02.

**Exam-Version and Coupon Problem**

The transition also exposed an uncomfortable practical issue:

- The course or exam preparation material I already purchased still targets MLA-C01.
- There is currently no clear solution from Udemy or Pearson VUE for transferring or reusing the related coupon.
- An already-paid exam voucher or purchase may therefore become unusable.
- Until an official resolution exists, I have to assume that part of the previous investment may be lost.

This showed me that certification planning is not only about technical content. Exam-version changes can also affect:

- Purchased courses.
- Exam vouchers.
- Coupon validity.
- Exam-code expiration dates.
- Version-specific eligibility.

For future certifications, I should verify the exam-code validity period and whether a voucher is tied to a specific exam version before purchasing.

**MLA-C02 Preparation App**

I also started using the new MLA-C02 ML Engineer Prep App.

The app costs €2.99 per month and currently contains 321 questions.

Current progress:

```text
Questions answered: 45
Recent accuracy: 68%
Question pool seen: 14%
Readiness score: 56/100
```

Open mistakes currently reduce the readiness score by one point each.

The app is not a replacement for structured AWS learning material. It is a current and inexpensive tool for:

- Short practice sessions.
- Detecting knowledge gaps.
- Repeating recently missed questions.
- Building familiarity with the MLA-C02 question style.

**First Technical Review: Choosing the Model Type**

One question today tested the basic mapping between problem type and modeling approach:

| Problem | Appropriate approach |
|---|---|
| Continuous numerical target, such as travel time in minutes | Regression |
| Binary target, such as on time or delayed | Binary classification |
| No target variable and automatic group discovery | Clustering |
| Ordering candidates by relevance or priority | Ranking |

The question was straightforward, but useful because it reinforced the foundational connection between:

```text
business problem
        ↓
target-variable structure
        ↓
machine-learning problem type
        ↓
modeling approach
```

These basic classifications are important because selecting the wrong problem type can invalidate the entire downstream training and evaluation strategy.

**Roadmap Alignment**

My certification focus now shifts from an MLA-C01-oriented question pool to MLA-C02:

```text
MLA-C02
        ↓
traditional ML fundamentals
        ↓
SageMaker workloads
        ↓
data preparation and feature engineering
        ↓
model training and evaluation
        ↓
deployment and monitoring
        ↓
foundation models and generative AI
```

This aligns directly with the work already completed in the roadmap:

- FeatureForge covers data preparation, feature engineering, offline/online features, quality gates, freshness, and serving.
- The MLflow and Metaflow lab covers experiment tracking, model versioning, registry workflows, orchestration, and quality-based routing.
- MLA-C02 preparation will extend that foundation into AWS-native machine-learning services, SageMaker workflows, monitoring, deployment, and generative-AI concepts.

**What I Learned**

- A certification-version transition can affect both study materials and already-purchased exam products.
- Exam vouchers should be checked for expiration dates and version restrictions before purchase.
- A current practice app is useful for short diagnostic sessions, but it cannot replace structured foundational learning.
- Model selection starts with correctly identifying the business problem and target-variable structure.
- Regression, binary classification, clustering, and ranking represent different problem formulations and require different evaluation strategies.
- The MLA-C02 transition is not only a change in exam code; it is an opportunity to align certification preparation with the ML Platform skills already developed through FeatureForge, MLflow, and Metaflow.
- Staying current with the active exam version is part of certification engineering, not merely administrative work.

**Current MLA-C02 Progress**

```text
Questions answered: 45 / 321
Recent accuracy: 68%
Question pool coverage: 14%
Readiness score: 56 / 100
Status: foundation and diagnostic phase
```

The app is useful for measuring current performance, but the readiness score is not yet an exam-readiness signal. The next phase is to build a structured MLA-C02 foundation before increasing practice volume.

**Next Steps**

```text
1. Confirm whether the MLA-C01 purchase or coupon can be transferred or reused.
2. Continue using the MLA-C02 app for short diagnostic practice sessions.
3. Build a structured MLA-C02 domain map.
4. Review traditional ML fundamentals before deeper AWS service practice.
5. Connect each certification topic to FeatureForge, MLflow, and Metaflow examples.
6. Create an MLA-C02 error log for wrong answers and recurring decision rules.
```

**Result**

Started the transition from MLA-C01 to MLA-C02 after confirming that the active certification target has changed.

I also completed the first MLA-C02 app session with 45 questions answered, 68% recent accuracy, 14% question-pool coverage, and a readiness score of 56/100.

The most useful technical review today was the basic mapping between regression, binary classification, clustering, and ranking. More importantly, the MLA-C02 transition clarified that the next study phase should combine structured foundation learning with targeted question practice rather than relying on a question pool as the first exposure to every topic.

---

## September 30, 2026

**MLflow OSS, Month 6 Closure & MLA-C01 Baseline**

Today I reached an important milestone in three areas:

- The MLflow documentation issue I opened was merged upstream.
- Month 6 of my roadmap is officially complete.
- I started MLA-C01 preparation and adjusted the learning strategy based on the first diagnostic result.

**MLflow OSS — Documentation Issue Merged Upstream**

The MLflow documentation issue I opened was completed upstream today.

While validating the official Model Registry tutorial end to end, I found that the `RandomForestRegressor` example failed under the current default scikit-learn serialization behavior:

```text
mlflow.sklearn.log_model()
        ↓
default serialization_format="skops"
        ↓
RandomForest contains sklearn.tree._tree.Tree
        ↓
untrusted type error
        ↓
tutorial example does not complete
```

The issue was not caused by:

- The tracking server.
- The SQLite backend store.
- The Model Registry.
- The `models:/...` URI flow.

I tested those layers independently:

```text
Direct SQLite tracking
        ↓
HTTP Tracking Server
        ↓
SQLite backend store
        ↓
experiment and run logging
        ↓
RandomForest model logging
        ↓
model registration
        ↓
models:/... model URI loading
        ↓
successful inference
```

The required security-aware configuration was:

```python
skops_trusted_types=["sklearn.tree._tree.Tree"]
```

After verifying the behavior locally, inspecting MLflow source code and tests, reviewing documentation and Git history, and checking for duplicate issues, I opened:

```text
MLflow Issue #26256
[DOC-FIX] Update Model Registry RandomForest tutorial for skops default serialization
```

The issue was triaged by MLflow maintainer `harupy`.

GitHub Copilot created the linked documentation pull request:

```text
MLflow PR #26287
[DOC-FIX] Update Model Registry tutorial for skops serialization
```

The pull request implemented the minimal security-aware scope proposed in the issue:

- Add `skops_trusted_types` to the RandomForest tutorial example.
- Explain why `sklearn.tree._tree.Tree` must be explicitly trusted.
- Remind users to trust only reviewed types.
- Link to the Pickle-Free Model format documentation.

The pull request was merged into:

```text
mlflow/mlflow:master
```

Issue #26256 was then closed as completed.

This is my first merged upstream open-source contribution in the roadmap.

**The Contribution Process**

The contribution was small in code size, but complete in engineering process:

```text
Run official tutorial
        ↓
reproduce failure
        ↓
isolate the actual cause
        ↓
validate the full model lifecycle
        ↓
inspect source and tests
        ↓
check duplicates
        ↓
propose a narrow security-aware fix
        ↓
issue triaged
        ↓
upstream PR merged
```

The important part was not only identifying the missing parameter. I also had to prove that the rest of the lifecycle worked, confirm the behavior against the project source and tests, check that the issue was not already duplicated, and keep the proposed fix narrowly scoped.

**Month 6 — Officially Closed**

Month 6 is now fully complete:

```text
AWS SAA-C03
        ↓
passed

FeatureForge
        ↓
released as v0.1.0

MLflow + Metaflow lifecycle lab
        ↓
built, tested, documented, and published

MLflow open-source contribution
        ↓
issue #26256
        ↓
PR #26287 merged upstream
```

The important proof from Month 6 is not only that I used MLflow and Metaflow. It is that I can validate a full ML lifecycle and recognize failures at the boundaries between tracking, storage, serialization, registration, and inference.

```text
Training data
        ↓
candidate model
        ↓
tracked experiment
        ↓
artifacts and signature
        ↓
quality decision
        ↓
model registry
        ↓
registry URI
        ↓
inference
```

Month 6 now contains externally visible evidence across certification, feature infrastructure, ML lifecycle tooling, and open-source contribution.

**MLA-C01 — Baseline and Strategy Adjustment**

Started the AWS Certified Machine Learning Engineer – Associate preparation track with Tutorials Dojo.

First diagnostic result:

```text
20 questions
60% correct
```

This is a small baseline, not an exam-readiness result.

The first question set made one thing clear: working through practice questions without sufficient foundation is not the most efficient approach for MLA-C01. There are still broad conceptual gaps across:

- AWS ML services.
- ML development.
- Deployment.
- Workflow orchestration.
- Monitoring.
- Security.
- Maintenance.

For previous AWS certifications, practice-first learning worked because I already had enough foundation to interpret the feedback correctly. For MLA-C01, the learning sequence needs to be adjusted.

The new approach is:

```text
Structured Skill Builder-style foundation material
        ↓
close broad blind spots
        ↓
build a domain map
        ↓
active recall and targeted notes
        ↓
Tutorial Dojo review-mode practice
        ↓
analyze wrong answers and distractors
        ↓
AWS documentation and hands-on labs for specific gaps
        ↓
full practice exams
```

Tutorials Dojo remains an important resource, but it will serve primarily as the validation and decision-rule practice layer rather than the first exposure to every topic.

**MLA-C01 Exam Domains**

| Domain | Weight |
|---|---:|
| Data Preparation for Machine Learning | 28% |
| ML Model Development | 26% |
| Deployment and Orchestration of ML Workflows | 22% |
| ML Solution Monitoring, Maintenance, and Security | 24% |

These domains map directly to the ML Platform profile I am building:

```text
Data preparation
        ↓
feature and training-data systems

Model development
        ↓
experimentation, evaluation, artifacts, and quality gates

Deployment and orchestration
        ↓
registry, pipelines, promotion, endpoints, and workflows

Monitoring, maintenance, and security
        ↓
observability, drift, access control, reliable operations,
and safe model handling
```

**What I Learned**

- A merged upstream change can begin with a small, carefully reproduced user-path failure.
- The quality of an open-source contribution is not measured only by the number of changed lines.
- Secure serialization defaults can introduce explicit trust requirements that tutorials must document clearly.
- Tracking, artifact storage, model registry, and model loading are separate contracts that should be validated independently.
- A successful training run does not prove that registration and registry-URI inference will work.
- Practice questions are most valuable once there is enough foundation to understand the decision rules behind each answer.
- Learning strategies should adapt to the subject instead of being applied mechanically.
- A low initial diagnostic score is useful when it reveals that the method needs adjustment before more practice volume is added.
- Open-source participation requires technical reproduction, scope discipline, duplicate checks, and respect for existing contributor claims.
- External maintainer response time should not block progress on the broader roadmap.

**Roadmap Status**

```text
Project 1: FeatureForge                         COMPLETE / RELEASED (v0.1.0)
AWS SAA-C03                                      PASSED
MLflow Model Lifecycle Lab                       COMPLETE
Metaflow orchestration                           COMPLETE
MLflow OSS contribution                          MERGED — issue #26256, PR #26287
AWS MLA-C01                                      STARTED — diagnostic 60% (20 questions)
Kafka/Flink streaming project                    UPCOMING
```

**Result**

Completed the first merged upstream open-source contribution in the roadmap by fixing the MLflow Model Registry RandomForest tutorial for `skops` serialization.

Month 6 is now officially closed with:

- AWS SAA-C03 passed.
- FeatureForge released as v0.1.0.
- MLflow and Metaflow lifecycle lab completed.
- MLflow documentation PR merged upstream.
- Public portfolio and roadmap updated.

The first MLA-C01 diagnostic scored 60% on 20 questions. Rather than treating that result as an exam-readiness signal, I used it to adjust the preparation method toward structured foundation learning before intensive practice-question analysis.

---

## September 29, 2026

**MLflow OSS, Feast OSS & MLA-C01 | Tutorial Investigation and Open-Source Triage**

Today I combined three related activities: reproducing an MLflow documentation issue, triaging a Feast serving-correctness issue, and starting the AWS Certified Machine Learning Engineer – Associate preparation track.

**MLflow OSS — Model Registry Tutorial Investigation**

I reproduced a documentation issue in the MLflow Model Registry tutorial after the default scikit-learn serialization changed to `skops`.

The tutorial uses `RandomForestRegressor` with:

```python
mlflow.sklearn.log_model(...)
```

On MLflow 3.16.1, the default:

```text
serialization_format="skops"
```

caused the example to fail because the model includes:

```text
sklearn.tree._tree.Tree
```

The complete local lifecycle worked after explicitly trusting the reviewed tree type:

```python
mlflow.sklearn.log_model(
    sk_model=model,
    name="sklearn-model",
    input_example=X_train[:2],
    registered_model_name="docs-uri-repro-model",
    skops_trusted_types=["sklearn.tree._tree.Tree"],
)
```

Validated locally:

```text
HTTP Tracking Server
        ↓
SQLite backend store
        ↓
experiment and run logging
        ↓
model registration
        ↓
models:/... registry URI
        ↓
successful RandomForestRegressor load
```

Opened:

```text
MLflow #26256 — [DOC-FIX] Update Model Registry RandomForest tutorial for skops default serialization
```

Prepared a clean contribution branch:

```text
docs/fix-randomforest-skops-tutorial
```

The branch remains unchanged while waiting for MLflow maintainer triage before making or submitting the documentation change.

**Feast OSS — Issue Triage**

Reviewed Feast issue #6821:

```text
Feature view ttl is not applied on the standard online retrieval path
```

The issue is directly relevant to feature-serving correctness. Expired Feature View values can be returned as `PRESENT`, making stale values indistinguishable from fresh values during online retrieval.

The issue had:

- No formal assignee.
- No linked branch.
- No linked pull request.

However, another contributor had already posted a detailed implementation plan and explicitly stated that they wanted to work on it.

I did not claim or duplicate the work.

The key lesson was:

```text
No assignee does not always mean an issue is available.

Always check the full discussion for existing claims,
proposed fixes, and active contributor work before starting implementation.
```

This is part of responsible open-source participation: check the full context, avoid duplicated effort, and respect existing contributor ownership even when the issue metadata is incomplete.

**MLA-C01 — Preparation Started**

Purchased Tutorials Dojo MLA-C01 practice exams and started the AWS Certified Machine Learning Engineer – Associate preparation track.

The study process will follow the same evidence-based pattern that worked for SAA-C03:

```text
practice questions
        ↓
identify wrong decision rules
        ↓
analyze every answer option
        ↓
targeted documentation or hands-on review
        ↓
error log
        ↓
spaced repetition
```

The MLflow work today reinforced several MLA-C01-relevant ML Platform topics:

- Model packaging and serialization.
- Model Registry lifecycle.
- Tracking-server and metadata-backend separation.
- Model artifact retrieval through registry URIs.
- Security-aware model persistence.
- Version-to-run lineage.
- Explicit model-version loading.

**What I Learned**

- MLflow tracking clients can write directly to SQLite or communicate through an HTTP tracking server using the same backend store.
- A successful tracking run does not guarantee that model registration and registry-URI loading work; the complete lifecycle must be tested separately.
- Secure serialization defaults can make existing tutorial examples non-runnable when required trusted types are not documented.
- Open-source contribution requires reproduction, source inspection, duplicate checks, scope discipline, and respect for existing contributor claims.
- Issue metadata alone is not enough to determine whether work is available.
- External maintainer response time should not block roadmap execution.
- A documentation bug can expose a real operational gap when library defaults change but examples do not evolve with them.
- Model serialization is part of the ML platform contract because it affects portability, security, and reproducible loading.

**Next Steps**

```text
1. Check MLflow issue #26256 once daily for triage or maintainer feedback.
2. Keep the MLflow contribution branch unchanged until the requested approach is confirmed.
3. Scan Feast issues for a maximum of 20–25 minutes each morning.
4. Start MLA-C01 Tutorials Dojo review-mode diagnostics.
5. Create a domain-based MLA-C01 error log.
```

The MLflow branch remains a clean reproduction branch rather than an unreviewed contribution, and the Feast issue remains intentionally unclaimed until the existing contributor's work is clarified.

**Roadmap Status**

```text
Project 1: FeatureForge                         COMPLETE / RELEASED (v0.1.0)
AWS SAA-C03                                      PASSED
MLflow Model Lifecycle Lab                       COMPLETE
Metaflow orchestration                           COMPLETE
MLflow OSS contribution                          OPEN — issue #26256 under triage
Feast OSS contribution                           TRIAGE ONLY — issue #6821 already claimed
AWS MLA-C01                                      STARTED
Kafka/Flink streaming project                    UPCOMING
```

**Result**

Reproduced and isolated an MLflow documentation issue caused by the `skops` serialization default, validated the full Model Registry lifecycle with an explicit trusted type, and opened MLflow issue #26256 with a clean contribution branch prepared for maintainer feedback.

Also triaged Feast issue #6821 without duplicating an existing contributor's work and started the MLA-C01 preparation track with a structured practice-question and error-log workflow.

---

## September 28, 2026

**MLflow + Metaflow | Lifecycle Lab Officially Closed ✓**

Today I closed out the MLflow + Metaflow lifecycle lab properly instead of leaving it as “functionally done.”

The candidate pipeline, quality gate, and accepted/rejected routing already worked from yesterday. Closing the project required more than a working demo: tests, clean documentation, a green CI run, and a repository that communicates its own architecture without requiring verbal explanation.

**What I Actually Did**

Extracted the quality-gate decision from the Metaflow step into a pure function:

```python
def decide_quality_gate(roc_auc: float, threshold: float) -> str:
    if not 0.0 <= roc_auc <= 1.0:
        raise ValueError("roc_auc must be between 0.0 and 1.0")
    if not 0.0 <= threshold <= 1.0:
        raise ValueError("threshold must be between 0.0 and 1.0")
    return "accepted" if roc_auc >= threshold else "rejected"
```

The function now lives in:

```text
src/mlflow_lab/training.py
```

Before this change, the accept/reject logic was buried inside a Metaflow `@step`, which made it difficult to test in isolation.

Now it is:

- Deterministic.
- Dependency-free.
- Independently unit-testable.
- Explicit about invalid inputs.
- Reusable outside the orchestration layer.

The function has seven tests covering:

- Exact-threshold acceptance.
- Above-threshold acceptance.
- Below-threshold rejection.
- Four invalid-input cases that must fail closed with `ValueError`.

All seven tests passed locally, and the Metaflow graph validated successfully:

```bash
python flows/engagement_training_flow.py show
```

**Fixing a Real Linting Issue**

Ruff caught an unsorted import block in the `evaluate` step. The project-specific import appeared above a standard-library or third-party import.

This was a small issue, but it represented an important distinction:

```text
runs locally
    !=
passes CI on a clean checkout
```

I fixed the import order, reformatted the repository, and reran the complete validation:

```text
9 files already formatted
All checks passed!
7 passed in 1.23s
```

**GitHub Actions CI**

Added a minimal GitHub Actions workflow that:

- Checks out the repository.
- Sets up Python.
- Installs the project with development dependencies and Metaflow.
- Runs Ruff formatting validation.
- Runs Ruff linting.
- Runs pytest.
- Validates the Metaflow flow graph.

The clean GitHub runner completed successfully:

```text
build
succeeded in 59s
```

This was the real proof that the repository worked from a clean environment without relying on hidden local state.

**Documentation as a Deliverable**

Rewrote:

- `README.md`
- `ARCHITECTURE.md`

The documentation now reflects the implemented lifecycle:

```text
train
  ↓
evaluate
  ↓
quality gate
  ↓
accepted / rejected
  ↓
register or skip
  ↓
load
  ↓
infer
```

It documents:

- MLflow tracking-server setup.
- Registry versions `v1` through `v4`.
- The Metaflow DAG.
- The accepted/rejected contract.
- The quality-gate policy.
- The distinction between correctness and orchestration.
- Current limitations.
- Next steps toward broader ML platform workflows.

The architecture documentation now separates:

```text
correctness:
does the quality-gate policy behave correctly?

orchestration:
does Metaflow route the workflow correctly?
```

This distinction is directly connected to the correctness-versus-freshness separation established earlier in FeatureForge.

**Reflection: ML Lifecycle Tools vs. Data Infrastructure**

Working through the full lab gave me a clearer and more honest view of MLflow and Metaflow.

They are lighter-weight tools than I initially expected. Tracking a run, registering a model, and branching a workflow based on a metric threshold are important capabilities, but they are not the hardest part of ML Platform engineering.

The more difficult engineering weight sits underneath:

- Point-in-time correctness.
- Offline/online feature parity.
- Feature freshness.
- Idempotent backfills.
- Failure handling.
- Exactly-once processing.
- Watermarking.
- Dead-letter handling.
- Reliable data contracts.

The comparison is:

```text
MLflow and Metaflow
    → lifecycle tracking and orchestration layers

Feature Infrastructure
    → correctness, reliability, temporal semantics, and data movement foundation
```

This is not discouraging. It is a useful recalibration.

It clarifies where the real complexity of the roadmap lies and why the next major challenge is the Month 7 streaming pipeline project, not another tracking-tool exercise.

**Profile and Roadmap Updates**

Also updated my GitHub profile and roadmap:

- Added the MLflow Model Lifecycle Lab to the Projects section.
- Added it to the Portfolio table.
- Moved Current Status to Month 6 of 8.
- Removed Terraform and Kubernetes badges that I could not yet defend with a completed project.
- Softened the “full test coverage” claim into a statement I can substantiate.
- Wrote the Month 5 review covering FeatureForge v0.1.0 and the SAA-C03 certification.

This keeps the public profile aligned with demonstrated experience rather than future intentions.

**Commit History**

```text
feat: complete MLflow+Metaflow lifecycle with testable quality-gate policy
docs: finalize README and ARCHITECTURE for complete MLflow+Metaflow lifecycle
docs: update profile with FeatureForge and ML platform progress
docs: add Month 5 review for FeatureForge and SAA-C03
```

The commits separate implementation, project documentation, profile updates, and roadmap reflection.

**What I Understood**

- Closing a project means more than reaching a working demo. It requires tests, documentation, CI validation, traceability, and a repository that explains itself.
- Extracting policy logic from orchestration steps makes it easier to test, reuse, and reason about independently.
- Quality-gate functions should fail closed on invalid metric and threshold inputs.
- A clean CI runner exposes hidden local assumptions that may remain invisible during development.
- Correctness and orchestration are separate concerns and should be documented and tested separately.
- MLflow and Metaflow provide valuable lifecycle layers, but the deeper complexity of ML Platform engineering lies in data and feature infrastructure.
- Removing unsupported profile claims is part of engineering honesty.
- A public portfolio should reflect demonstrated capabilities, not tools that have only been planned.
- A project is complete when its core lifecycle is implemented, tested, documented, and reproducible from a clean environment.

**Relevance to the L5 Roadmap**

This project adds a new layer to the roadmap:

```text
FeatureForge:
data and feature infrastructure

MLflow:
experiment tracking, artifacts, and model registry

Metaflow:
workflow orchestration and conditional routing
```

Together, the projects now demonstrate:

- Reproducible data generation.
- Point-in-time-correct feature computation.
- Offline/online feature serving.
- Quality and freshness gates.
- Experiment tracking.
- Model versioning.
- Model lineage.
- Workflow orchestration.
- Testable policy decisions.
- CI-validated lifecycle execution.

**What Starts Next**

- Scope Month 7.
- Begin AWS MLA-C01 preparation.
- Start the streaming-pipeline project with Kafka and Flink.
- Find a genuine Feast or MLflow open-source issue rather than a cosmetic change.
- Build STAR stories from concrete roadmap events, starting with the discipline of closing a project properly.

The next serious complexity is expected in streaming infrastructure:

- Exactly-once semantics.
- Event-time processing.
- Watermarking.
- Late data.
- Dead-letter handling.
- Recovery under failure.

**Result**

Officially closed the MLflow + Metaflow lifecycle lab.

The core lifecycle is now implemented, tested, documented, and validated in CI on a clean checkout:

```text
train
  ↓
evaluate
  ↓
quality gate
  ↓
accepted / rejected
  ↓
register or skip
  ↓
load
  ↓
infer
```

The project is complete not because every possible extension was built, but because the core competency is now demonstrated with reproducible code, explicit contracts, tests, documentation, and CI evidence.

---

## September 27, 2026

**MLflow | Model Lifecycle Tracking & Registry — First Hands-On Project**

Today I moved from Feature Infrastructure into ML Lifecycle Infrastructure and built my first complete MLflow project: [mlflow-model-lifecycle-lab](https://github.com/oster-dev/mlflow-model-lifecycle-lab).

This is a reproducible local lab that proves the full lifecycle from a tracked training run to a versioned, registry-served model.

I intentionally kept this as a separate repository instead of extending FeatureForge. This keeps FeatureForge v0.1.0 as a clean, stable release while I build the next distinct competency: ML experiment tracking, model versioning, and registry-based serving.

**MLflow Server & Tracking**

Started a local MLflow Tracking Server with:

```bash
mlflow server \
  --backend-store-uri sqlite:///mlflow.db \
  --default-artifact-root ./mlartifacts
```

Important operational detail:

- `mlflow server` is a blocking foreground process.
- The server must remain running in one terminal.
- Training and inference commands run from a second terminal.
- Both scripts connect through `MLFLOW_TRACKING_URI`.

Confirmed through the [MLflow UI](http://127.0.0.1:8080) that the following are correctly recorded:

- Experiments.
- Runs.
- Parameters.
- Metrics.
- Tags.
- Model artifacts.
- Registry versions.

This made the operational boundary clear: the tracking server is a long-running service, not a command that starts and exits after training.

**Training, Logging & Run Comparison**

Built a small, reproducible training pipeline using scikit-learn's breast-cancer dataset.

The pipeline uses:

- A deterministic, stratified train/test split.
- Logged hyperparameters.
- Logged evaluation metrics.
- Custom run tags.
- Persisted model artifacts.

Logged parameters:

```text
C
max_iter
test_size
random_state
```

Logged metrics:

```text
accuracy
F1
ROC-AUC
```

Used:

```python
mlflow.log_params(...)
mlflow.log_metrics(...)
mlflow.set_tags(...)
```

Ran two candidate experiments with different `C` values and compared them side by side in the MLflow UI using:

- Run comparison.
- Parallel-coordinates visualization.
- Parameter and metric filtering.

The main lesson was that experiment tracking is not simply model storage. It captures the complete evidence trail:

```text
exact configuration
        +
resulting metrics
        +
tags and context
        +
stored artifacts
        =
reproducible experiment evidence
```

**Model Registry**

Registered a model for the first time using `registered_model_name` inside `mlflow.sklearn.log_model()`.

MLflow automatically created incrementing model versions:

```text
v1
v2
v3
```

Each registered version is connected to its exact source run:

```text
v1 → silent-whale-342
v2 → persistent-stork-75
v3 → unruly-snail-652
```

Verified the version-to-run lineage directly in the MLflow Models view.

Loaded a specific registered version for inference using:

```text
models:/engagement-classifier/3
```

Using an explicit version is more auditable than relying on an ambiguous `latest` reference.

**Debugging a Real Convergence Issue**

The first two Logistic Regression runs produced a genuine `ConvergenceWarning` from `lbfgs`.

This was not a toy tutorial error. It was a realistic signal that the optimization process was not operating on well-conditioned input features.

The root cause was:

```text
unscaled input features
```

not simply an insufficiently large `max_iter`.

I fixed the issue by building a single scikit-learn pipeline:

```text
StandardScaler
        ↓
LogisticRegression
```

The complete pipeline was logged as one MLflow model artifact.

This ensured that the exact scaling learned during training is automatically reapplied during inference.

**Model Results**

| Version | Pipeline | Accuracy | F1 | ROC-AUC | Observation |
|---|---|---:|---:|---:|---|
| v1 | Logistic Regression, `C=0.1` | 0.9474 | 0.9583 | 0.9937 | Convergence warning |
| v2 | Logistic Regression, `C=1.0` | 0.9561 | 0.9655 | 0.9954 | Convergence warning |
| v3 | `StandardScaler → LogisticRegression` | 0.9825 | 0.9861 | 0.9954 | Warning resolved |

Version 3 trained without warnings and achieved the best accuracy and F1 score.

The important point is that the improvement came from fixing the data-processing and optimization conditions, not from merely increasing iteration limits.

**Model Signatures & Input Examples**

Learned that MLflow model signatures document the expected input and output schema of a registered model.

Used:

```python
mlflow.models.infer_signature(...)
```

together with an `input_example`.

The registered model now carries an explicit, inspectable data contract describing:

- Expected input columns.
- Input data types.
- Output structure.
- Example inference data.

Bundling preprocessing and the estimator together prevents training-serving skew:

```text
training-time scaling
        =
inference-time scaling
```

There is no separate manual preprocessing step that could drift from the logic used during training.

**Engineering Hygiene**

- Kept `mlflow.db`, `mlruns/`, and `mlartifacts/` out of Git through `.gitignore`.
- Treated MLflow databases, runtime state, and artifacts as generated environment data rather than source code.
- Ran Ruff formatting, Ruff linting, and pytest before every commit.
- Added a deterministic-split test to prove that identical configuration produces identical train/test partitions.
- Wrote a complete `README.md`.
- Added `ARCHITECTURE.md` covering:
  - Setup.
  - Usage.
  - Design decisions.
  - Current limitations.
  - Next steps toward Metaflow orchestration.

A clean, documented lifecycle lab is more valuable for a portfolio than a more impressive but undocumented notebook.

**What I Understood**

- Experiment tracking and model registries are not bureaucratic overhead. They make a model's origin, configuration, evaluation results, and artifacts provable rather than anecdotal.
- A `ConvergenceWarning` is a diagnostic signal, not something to silence. The correct response is to identify and fix the underlying cause.
- Bundling preprocessing and the estimator into one pipeline artifact is a simple, high-leverage way to prevent training-serving skew.
- Explicit registry versions such as `models:/engagement-classifier/3` are more auditable than implicit aliases such as `latest`.
- A model version should remain connected to the exact run, parameters, metrics, and artifacts that produced it.
- Model signatures turn an implicit Python assumption into an inspectable input/output contract.
- MLflow requires operational thinking because the tracking server, artifact store, registry, and training scripts have different responsibilities.
- A small reproducible lifecycle lab can demonstrate more engineering maturity than a large notebook with unclear provenance.
- Deterministic data splitting is part of reproducibility and should be tested explicitly rather than assumed.

**Why This Matters for the L5 Roadmap**

This project marks the transition from Feature Infrastructure into ML Lifecycle Infrastructure.

FeatureForge established:

```text
data contracts
        ↓
feature computation
        ↓
offline/online serving
```

The MLflow lab adds:

```text
tracked experiments
        ↓
model artifacts
        ↓
registered versions
        ↓
lineage-aware inference
```

Together, these competencies form a stronger ML Platform story:

```text
reproducible data
        ↓
reproducible features
        ↓
tracked training runs
        ↓
versioned models
        ↓
auditable serving
```

**Roadmap Status**

```text
Project 1: FeatureForge                         COMPLETE / RELEASED (v0.1.0)
AWS SAA-C03                                      PASSED
MLflow Model Lifecycle Lab                       COMPLETE
Metaflow orchestration                           NEXT
Open Source contribution (Feast / MLflow)        UPCOMING
AWS MLA-C01                                      UPCOMING
```

**Next Step**

Tomorrow I will take the same training use case and rebuild it as an orchestrated Metaflow flow:

```text
start
  ↓
load_data
  ↓
train_candidate
  ↓
evaluate
  ↓
quality_gate
  ↓
accepted / rejected
  ↓
end
```

The goal is to place MLflow tracking and Metaflow orchestration side by side in the same repository as one coherent ML lifecycle story.

**Result**

Completed the first hands-on MLflow model-lifecycle project.

The repository now demonstrates:

- A local MLflow Tracking Server.
- Reproducible experiment tracking.
- Parameter and metric logging.
- Run comparison.
- Model Registry versioning.
- Version-to-run lineage.
- Explicit model-version inference.
- Model signatures and input examples.
- A real convergence-warning diagnosis.
- A persisted preprocessing-and-model pipeline.
- Deterministic test splits.
- Documentation and engineering hygiene.

---

## September 26, 2026

**FeatureForge | Project 1 — Officially Completed & Released ✓**

Today I completed and released the first major portfolio project in my L5 roadmap:
[FeatureForge v0.1.0](https://github.com/oster-dev/featureforge/releases/tag/v0.1.0) — a production-inspired feature platform for reproducible offline training data and low-latency online ML feature serving.

This was not just a final `git push`. I validated the complete local platform flow, created an annotated Git tag, published a GitHub Release, and updated my portfolio roadmap so that Project 1 is now clearly marked as completed and publicly reviewable.

**Release Validation**

- Confirmed a clean Git working tree and that `main` was up to date with `origin/main`
- Verified formatting with `ruff format --check .` — 59 files already formatted
- Verified linting with `ruff check .` — all checks passed
- Ran the full test suite with `pytest -v` — **146 passed** in 15.60 seconds
- Started and verified the Redis online-store container with `docker compose up -d`
- Applied Feast definitions successfully for both feature views:
  - `user_engagement_features`
  - `content_popularity_features`
- Ran the complete `make demo` workflow successfully
- Confirmed no whitespace or patch issues with `git diff --check`

**What the End-to-End Demo Proved**

- Generated a deterministic behavioral dataset with:
  - 500 users
  - 250 content items
  - 10,200 events
  - 1,000 labels
  - 200 duplicate events
  - 306 late events
- Backfilled six daily partitions into the canonical offline feature store for March 20–25, 2026
- Materialized the canonical offline features into Redis through Feast
- Passed the offline freshness SLO for both feature views with a maximum permitted lag of 24 hours
- Retrieved current user engagement features from the Feast online store for `user_000290`
- Produced a deterministic engagement score of `0.0801` and assigned the user to the `low_engagement` segment
- Ran online candidate ranking for nine content candidates and returned a deterministic top five list

**Release Engineering**

- Created an annotated Git tag:
  ```bash
  git tag -a v0.1.0 -m "FeatureForge v0.1.0: reproducible feature platform vertical slice"
  ```
- Pushed the tag to GitHub and verified that it resolves to commit `98384a0`
- Published the GitHub Release:
  [FeatureForge v0.1.0 — Reproducible Feature Platform Vertical Slice](https://github.com/oster-dev/featureforge/releases/tag/v0.1.0)
- Verified that GitHub labels the release as **Latest**, not as a draft or pre-release

**What FeatureForge Demonstrates**

- Deterministic synthetic behavioral-data generation, including duplicates and late arrivals
- Executable data contracts and data-quality validation for entities, events, and labels
- Point-in-time-correct user and content feature computation
- Partitioned, idempotent offline feature backfills with run manifests
- Pandas and Spark feature-computation parity coverage
- Feast feature definitions, historical retrieval, and Redis-backed online serving
- Full and incremental materialization flows with explicit manifests
- Freshness SLO checks and intentional failure simulations
- Deterministic engagement scoring and content candidate ranking
- Two CI layers: a fast baseline job and a Redis/Feast serving-integration job
- Reproducible local demo, architecture documentation, ADRs, runbooks, reviewer evidence, and an AWS production profile

**Portfolio & Roadmap Update**

- Updated the main portfolio README table
- Changed Project 1 from `🚧 In Progress` to `✅ Complete — v0.1.0`
- Added direct links to the FeatureForge repository and its public release page
- Project 1 is now a stable, versioned portfolio artifact rather than an open implementation task

>**What I understood**

>- A project is not truly portfolio-ready when the code merely works on my machine. It needs a reproducible validation path, documented operational assumptions, visible CI evidence, and a stable versioned release.
>- An annotated Git tag creates an immutable reference to a specific code snapshot; a GitHub Release turns that snapshot into a public, reviewer-friendly product milestone.
>- End-to-end validation matters because it tests the interfaces between components: source data, offline features, Feast definitions, Redis materialization, freshness checks, online lookup, and ranking.
>- The difference between "implemented" and "released" is important engineering work: clean scope, verification, documentation, traceability, and an explicit decision that the artifact is ready for others to evaluate.

Project 1 is officially done. Future FeatureForge work can be released as a deliberate follow-up version such as `v0.1.1` or `v0.2.0`; it is no longer unfinished roadmap scope.

---

## September 25, 2026

**FeatureForge | Days 14–15 — Reproducible CI Baseline and AWS Production Profile Complete ✓**

Today I completed two major FeatureForge milestones:

- A reproducible GitHub Actions CI baseline.
- A documented AWS production operating profile.

The local platform is now validated end to end, the clean CI environment validates the infrastructure-free baseline, and the project has a defensible path from local Parquet and Redis to S3 and DynamoDB without changing its core feature contracts.

**Day 14 — GitHub Actions CI Baseline**

Added a GitHub Actions workflow that runs on:

- Every push to `main`.
- Every pull request.

The workflow validates a clean Ubuntu runner with Python 3.13 instead of relying on my existing local `.venv`.

The CI baseline now performs:

- Fresh editable package installation from the `src/` layout.
- Package import verification:

  ```bash
  import featureforge
  ```

- Repository-wide formatting validation:

  ```bash
  ruff format --check .
  ```

- Ruff linting:

  ```bash
  ruff check .
  ```

- Automated test execution:

  ```bash
  pytest -v
  ```

During the implementation, I found and fixed:

- A clean-runner packaging issue in the setuptools `src/` package-discovery configuration.
- A failure-simulation dependency on locally existing canonical offline-store state.
- Missing-Feast-repository simulations that were not deterministic on clean GitHub Actions runners.

I also added ADR-004:

```text
ADR-004: GitHub Actions CI for Reproducible Validation
```

Updated:

- `README.md`
- `ARCHITECTURE.md`
- `CONTRIBUTING.md`

The documentation now explains CI behavior, local serving prerequisites, and the separation between baseline CI and infrastructure-enabled integration validation.

**CI Validation Result**

GitHub Actions baseline:

```text
141 passed, 5 skipped, 0 failed
```

Local full integration environment:

```text
146 passed, 0 skipped, 0 failed
```

The five skipped GitHub Actions tests are intentional online-serving integration tests. They require:

- Redis.
- Applied Feast definitions.
- Canonical offline feature snapshots.
- Materialized online feature values.

They run locally when the serving environment is prepared.

The relationship is now explicit:

```text
146 local full-integration tests
    =
141 clean CI baseline contracts
    +
5 Redis / Feast / materialization-dependent serving contracts
```

This keeps the baseline CI job fast and infrastructure-light while still documenting which contracts require a prepared serving environment.

**Day 15 — AWS Production Profile**

Added ADR-005:

```text
ADR-005: AWS S3 Offline-Store Production Profile
```

Also added:

```text
docs/aws-production-profile.md
```

This documents a production architecture profile without provisioning real AWS infrastructure.

The profile defines one environment-owned S3 bucket per environment:

```text
s3://featureforge-dev/
s3://featureforge-staging/
s3://featureforge-prod/
```

The canonical production offline-store URI is:

```text
s3://featureforge-<environment>/offline-store/
```

The local Hive-style partitioning remains unchanged:

```text
<feature_view>/observation_date=YYYY-MM-DD/features.parquet
```

This allows the local and AWS profiles to share the same feature semantics and storage contract.

**AWS Storage Profile**

Documented S3 locations for:

- Raw data.
- Validated source data.
- Canonical offline features.
- Backfill and materialization manifests.
- Historical training data.
- Model artifacts.

Defined:

- SSE-KMS encryption.
- One customer-managed KMS key per environment.
- S3 bucket versioning to protect against accidental overwrite or deletion.
- Lifecycle transitions based on access patterns and retention requirements rather than blanket deletion.
- Environment isolation through separate bucket ownership.

The architecture intentionally preserves idempotent backfill behavior while adding cloud-level durability, encryption, versioning, and lifecycle controls.

**Least-Privilege IAM Roles**

Defined three dedicated IAM roles:

```text
featureforge-backfill-writer
featureforge-materialization-writer
featureforge-serving-reader
```

Each role has a separate responsibility:

- The backfill writer produces and updates canonical offline feature data.
- The materialization writer reads the validated offline store and promotes values through Feast.
- The serving reader accesses only the data required for online serving.

This makes access boundaries explicit rather than using one broad role for every workflow.

**Online Store Profile**

Documented DynamoDB as the managed AWS online-store profile while retaining Redis via Docker Compose for local development.

The profiles are complementary:

```text
Local development:
Redis via Docker Compose

AWS production profile:
DynamoDB as the managed online store
```

This avoids forcing local development to depend on AWS while still defining a credible production-serving architecture.

**Canonical Source Contract**

The most important invariant remains identical across local and AWS profiles:

```text
Backfill writer
    =
Correctness-gate input
    =
Freshness-check input
    =
Feast FileSource
    =
Materialization source
    =
Serving parity-test source
```

Only the resolved storage URI changes:

```text
Local:
output/offline_store/

AWS production profile:
s3://featureforge-<environment>/offline-store/
```

This prevents split-brain data ownership. FeatureForge must never validate one offline source while Feast reads or materializes another.

The cloud profile is therefore an evolution of the local architecture, not a separate system with different correctness rules.

**What I Validated**

```bash
ruff format --check .
ruff check .
pytest -v
git diff --check
```

Results:

```text
Local full integration environment:
146 passed, 0 skipped, 0 failed

GitHub Actions baseline:
141 passed, 5 skipped, 0 failed
```

The repository passed formatting, linting, test, and Git hygiene checks.

**Commits**

```text
4a6a558  test: make materialization failure simulations CI-safe
ee3022e  docs: add ADR-004 for GitHub Actions CI
7240c4a  docs: document CI validation and local serving prerequisites
8ddfbdf  docs: define AWS S3 and DynamoDB production profile
```

The changes are pushed and the repository is synchronized.

**What I Understood**

- A project can pass locally while failing in a clean CI environment. Reproducible CI exposes hidden packaging, dependency, and environment assumptions.
- A baseline CI job should remain fast and infrastructure-light while explicitly documenting tests that require Redis, Feast, and materialized feature values.
- Local and AWS profiles can share the same feature semantics, partitioning strategy, correctness gate, freshness contract, and canonical-source ownership model.
- Production architecture is not only about selecting AWS services. It also includes environment isolation, encryption, least-privilege IAM, lifecycle policy, versioning, lineage, resilience trade-offs, and explicit non-goals.
- Local Redis and a DynamoDB production profile are complementary rather than contradictory.
- A cloud migration is safer when the storage URI changes but the core feature contracts remain stable.
- Infrastructure should not be provisioned before cost boundaries, IAM policies, deployment requirements, and operational ownership are understood.
- CI should distinguish failures caused by code from tests that intentionally require external infrastructure.
- A documented production profile can demonstrate architectural judgment before real infrastructure is created.

**Relevance to the L5 Roadmap**

This work demonstrates the ability to:

- Build reproducible validation in a clean environment.
- Separate baseline CI from infrastructure-dependent integration validation.
- Design a local-to-cloud feature platform without changing core semantics.
- Define environment boundaries and storage ownership.
- Apply encryption, versioning, lifecycle, and least-privilege principles.
- Document production trade-offs through ADRs.
- Preserve a canonical source of truth across local and cloud profiles.
- Build a credible architecture story instead of simply listing AWS services.

FeatureForge now has a clean local-to-cloud architecture path:

```text
local Parquet + Redis
        ↓
reproducible CI baseline
        ↓
S3 canonical offline store
        ↓
Feast materialization
        ↓
DynamoDB online serving
```

**Next Focus**

- Add a separate infrastructure-enabled CI integration job with Redis, Feast, canonical snapshots, materialization, and online-serving validation.
- Extend materialization manifests with richer lineage and run metadata, including Git SHA and resolved input/output URIs.
- Add scheduled freshness checks, feature-view ownership, alerting, and SLO escalation.
- Add controlled failure simulations for Redis, Feast API, and object-storage failures.
- Convert the documented AWS profile into infrastructure as code only after cost boundaries, IAM policies, and deployment requirements are ready.

**Result**

Completed FeatureForge Days 14 and 15 with a reproducible GitHub Actions CI baseline and a documented AWS production profile.

The project now has:

- A clean CI environment validated with Python 3.13.
- 141 passing baseline tests and five intentionally skipped serving tests in GitHub Actions.
- 146 passing tests in the full local integration environment.
- An explicit separation between baseline and infrastructure-dependent validation.
- A documented S3 offline-store production profile.
- Environment-owned storage paths.
- SSE-KMS encryption and versioning requirements.
- Least-privilege IAM roles.
- DynamoDB as the AWS online-store profile.
- The same canonical offline-store contract across local and cloud architectures.

---

## September 24, 2026

**FeatureForge | Days 12.2–13 — Feature Freshness, Failure Handling & Operational Runbooks Complete ✓**

Today I completed the next reliability block of FeatureForge: feature freshness SLOs, controlled failure simulations, operational runbooks, and the architecture documentation explaining why these reliability decisions exist.

The core platform question expanded from:

```text
Are persisted feature values correct?
```

to:

```text
Are persisted feature values current enough
for the intended serving workflow?
```

A feature snapshot can be structurally valid, have the correct schema, and contain valid metrics while still being unsafe for current online serving if it is too old.

**Feature Freshness SLOs**

Implemented an offline freshness contract for the canonical feature store:

```text
output/offline_store/
├── user_engagement_features/
│   └── observation_date=YYYY-MM-DD/
└── content_popularity_features/
    └── observation_date=YYYY-MM-DD/
```

The freshness check uses the newest Hive-style `observation_date` partition per feature view.

I deliberately did not use filesystem modification time:

```text
file modification time
    !=
feature business time
```

A file can be copied, restored, or rewritten without its feature values becoming more current. The newest `observation_date` represents the business time through which a feature snapshot is valid.

The V1 freshness contract is:

```text
latest canonical observation partition
        must be within
configured maximum lag
        of
explicit timezone-aware UTC reference time
```

The local default maximum lag is 24 hours.

Added the CLI command:

```bash
featureforge check-freshness \
  --reference-time 2026-03-25T00:00:00+00:00 \
  --max-lag-hours 24
```

Also added:

```bash
make check-freshness
```

The command:

- Checks the canonical `output/offline_store/`.
- Evaluates each required feature view independently.
- Reports the newest partition and calculated lag.
- Returns a non-zero exit code when a required view is stale or missing.

Stable failed-check names include:

```text
user_engagement_features.freshness
content_popularity_features.freshness
```

**Correctness vs. Freshness**

The most important architecture decision today was keeping correctness and freshness separate.

```text
Correctness:
Are persisted feature values structurally and semantically valid?

Freshness:
Is the newest persisted feature snapshot recent enough
for the intended serving workflow?
```

The final contract is:

```text
Correctness gate:
mandatory before every Feast materialization

Freshness check:
explicit serving-safety and operational gate for current workflows
```

This avoids applying a wall-clock freshness requirement to every historical materialization.

A historical re-materialization can be legitimate when its feature data is correct for the requested historical interval, even if the newest canonical partition is not current enough for present-time serving.

Therefore:

- Correctness remains mandatory before every Feast write.
- Freshness is an explicit gate for current serving, demos, scheduled workflows, and operational checks.
- Historical reproducibility is preserved instead of being blocked by a global current-time requirement.

**Controlled Failure Simulations**

Added a dedicated failure-simulation package:

```text
tests/failure_simulations/
├── test_stale_features.py
├── test_failed_backfill.py
└── test_failed_materialization.py
```

The controlled scenarios cover:

- Stale offline partitions fail the freshness check.
- Fresh offline partitions pass the freshness check.
- A non-positive backfill window fails with a clear `ValueError`.
- A reversed backfill date range fails with a clear `ValueError`.
- An empty event stream remains valid and produces zero-count features.
- Full materialization with a missing Feast repository fails visibly.
- Incremental materialization with a missing Feast repository fails visibly.

The reliability principle is now tested explicitly:

```text
Failure injection
        ↓
visible error
        ↓
no misleading successful run
        ↓
clear exception, manifest, or exit code
        ↓
documented recovery and verification
```

Focused failure-simulation suite:

```text
7 passed
```

**Operational Runbooks**

Added version-controlled incident runbooks:

```text
docs/runbooks/
├── stale-features.md
├── failed-backfill.md
└── failed-materialization.md
```

Each runbook follows the same incident-response lifecycle:

```text
Symptom
→ Detection
→ Likely causes
→ Diagnosis
→ Recovery
→ Verification
→ Prevention
```

The stale-feature recovery chain is now explicit:

1. Run `make check-freshness`.
2. Identify the failed feature-view check.
3. Inspect the newest `observation_date` partition.
4. Inspect the relevant backfill manifest.
5. Verify source-data availability and the requested backfill range.
6. Repair or rerun the canonical backfill.
7. Rerun freshness validation.
8. Rerun materialization if current online values are required.
9. Verify online lookup or offline/online parity.

The runbooks turn recovery knowledge into a repeatable operational process instead of leaving it implicit.

**ADR-003 — Freshness SLOs and Fail-Safe Serving**

Added:

```text
docs/adr/ADR-003-freshness-slos-and-fail-safe-serving.md
```

The ADR documents the durable decisions to:

- Separate persisted-feature correctness from freshness.
- Use `observation_date` rather than filesystem modification time as the freshness signal.
- Use explicit timezone-aware UTC reference times.
- Fail with stable check names and non-zero process statuses.
- Keep historical materialization reproducible instead of globally requiring current wall-clock freshness.
- Treat failure simulations and runbooks as platform artifacts.

This reinforced that an ADR should capture the reasoning behind a durable architecture or reliability trade-off, not merely list implementation files.

**Documentation and Git History**

Updated:

- `README.md`
- `ARCHITECTURE.md`
- `CONTRIBUTING.md`

The documentation now describes:

- The freshness contract.
- Correctness versus freshness.
- `make check-freshness`.
- Controlled failure scenarios.
- Operational runbooks.
- ADR-003.
- Current test coverage.
- Future reliability work such as scheduling, alerting, escalation, external failure simulation, and CI.

Finished with four focused commits:

```text
f66de73  feat: implement offline feature freshness checks
1752253  feat: add failure simulations and operational runbooks
b061032  docs: add ADR for freshness SLOs and fail-safe serving
64c2171  docs: document freshness and failure handling
```

All changes were pushed to `main`, and the repository ended clean:

```text
nothing to commit, working tree clean
```

**What I Understood**

- Feature correctness and feature freshness are separate reliability dimensions and should not be collapsed into one vague validation step.
- Business-time partitions are a stronger freshness signal than filesystem timestamps for offline feature stores.
- Explicit UTC reference times make freshness checks deterministic and suitable for local automation, schedulers, and future CI.
- A non-zero exit code is part of an operational contract, not merely a CLI implementation detail.
- Historical reproducibility and current serving safety can coexist when correctness and freshness are deliberately separated.
- Failure simulation verifies not only that the system works when healthy, but also that it fails visibly and safely when assumptions break.
- Runbooks are engineering artifacts because they turn recovery knowledge into a version-controlled and repeatable process.
- ADRs should capture significant decisions, rejected alternatives, and consequences so future changes preserve the intended platform contracts.
- A platform is not reliable only because it produces correct output; it must also know when output is too old and provide a safe recovery path.

**Relevance to the L5 Roadmap**

This work goes beyond implementing feature computation. It demonstrates how a Data & Feature Infrastructure or ML Platform Engineer thinks about the complete path from offline data to online serving:

```text
feature data
        ↓
correctness
        ↓
freshness
        ↓
materialization
        ↓
serving
        ↓
visible failure handling and recovery
```

The goal is not simply to make a feature pipeline run. The goal is to ensure that:

- Invalid data cannot silently reach consumers.
- Stale data is identified before it is used for current serving.
- Failures leave clear evidence.
- Exit codes allow automation to react safely.
- Recovery steps are known before an incident occurs.
- Architecture decisions remain visible and enforceable.

**What I Deliberately Did Not Add Yet**

- Freshness alerting and escalation.
- Automated incident response.
- Environment-owned S3 configuration.
- DynamoDB online-store deployment.
- Production lineage infrastructure.
- Kafka, Flink, Kubernetes, or Terraform-heavy infrastructure.
- External scheduling infrastructure.

These remain future milestones. The local V1 reliability contract is intentionally focused:

```text
canonical offline source
        ↓
correctness validation
        ↓
freshness validation when required
        ↓
Feast materialization
        ↓
Redis serving
        ↓
visible failure and documented recovery
```

**Result**

Completed FeatureForge Days 12.2 and 13 by implementing offline feature freshness checks, controlled failure simulations, operational runbooks, and ADR-003 for freshness SLOs and fail-safe serving.

FeatureForge now distinguishes between valid feature data and sufficiently current feature data, uses business-time partitions instead of filesystem timestamps, returns stable failure signals, and documents recovery procedures for stale features, failed backfills, and failed materialization.

---

## September 23, 2026

**FeatureForge | Days 11–12.1 — Pre-Materialization Quality Gate & Canonical Offline Store Contract**

Today I completed two closely related reliability milestones for FeatureForge:

- **Day 11:** Pre-materialization quality validation for persisted offline features.
- **Day 12.1:** A documented and enforced canonical offline-store contract.

Together, these changes ensure that the data validated before materialization is exactly the data Feast reads and promotes into Redis.

**Canonical Serving Flow**

The local offline-to-online path is now:

```text
Backfill
        ↓
output/offline_store/
        ↓
Persisted offline feature validation
        ↓
Feast FileSources
        ↓
Feast Materialization
        ↓
Redis Online Store
        ↓
Online Lookup, Ranking, and Parity Checks
```

The canonical local offline store is:

```text
output/offline_store/
```

Its Hive-partitioned structure is:

```text
output/offline_store/
├── user_engagement_features/
│   └── observation_date=YYYY-MM-DD/
│       └── features.parquet
├── content_popularity_features/
│   └── observation_date=YYYY-MM-DD/
│       └── features.parquet
└── manifests/
    └── backfill-YYYY-MM-DD-to-YYYY-MM-DD.json
```

The core invariant is:

```text
Backfill output
    =
Quality-gate input
    =
Feast FileSource input
    =
Materialization source
    =
Serving-parity source
```

**Day 11 — Pre-Materialization Quality Gate**

The new quality gate validates persisted offline feature partitions before Feast is allowed to materialize values into Redis.

Successful path:

```text
Canonical offline feature store
        ↓
Persisted offline feature validation
        ↓
passed
        ↓
Feast materialization
        ↓
Redis online store
```

Failure path:

```text
Canonical offline feature store
        ↓
Persisted offline feature validation
        ↓
failed checks
        ↓
materialization blocked
        ↓
blocked JSON manifest
        ↓
no Feast write
        ↓
no known-invalid values promoted to Redis
```

This protects the online store from persisted feature data containing:

- Negative values where metrics must be non-negative.
- Non-numeric values in numeric columns.
- Invalid observation-time types.
- Malformed or incomplete partitions.
- Serialization or schema problems after computation.
- Other defects that are not visible in the original in-memory computation.

The central design principle is:

> A feature platform must validate the persisted source that will actually be served, not only the in-memory result that produced it.

**Day 11 Evidence**

The implementation introduced:

- Offline feature-store validation before full materialization.
- Offline feature-store validation before incremental materialization.
- `MaterializationBlockedError` when checks fail.
- Blocked JSON manifests containing failed checks and the quality-report payload.
- Completed JSON manifests after successful Feast materialization.
- Unit coverage for full and incremental success and failure behavior.

Commit:

```text
029aec3 Day 11: Pre-materialization quality gate
```

**Day 12.1 — Canonical Offline Store Contract**

After completing the quality gate, I documented and enforced one canonical offline-store contract for the local FeatureForge platform.

The contract intentionally prevents the materialization workflow from accepting an independent source path. Feast must read the same location that the quality gate validates.

**ADR-001 — Offline/Online Feature-Store Split**

Commit:

```text
5ad96e9 docs: add ADR for offline-online feature store split
```

The responsibilities are now explicit:

```text
Offline store:
partitioned Parquet datasets for backfills, validation,
historical retrieval, training data, and materialization

Feast:
feature definitions, point-in-time historical retrieval,
and materialization boundary

Online store:
Redis for low-latency feature serving
```

The offline and online stores serve different purposes:

- Offline Parquet supports reproducibility, backfills, validation, historical retrieval, and training.
- Feast defines feature semantics and connects historical retrieval with materialization.
- Redis serves current feature values for low-latency online inference.

**ADR-002 — Canonical Offline Store Contract**

Commit:

```text
eb01fcc docs: define canonical offline store contract
```

The canonical local path is:

```text
output/offline_store/
```

This establishes one explicit source of truth for all local components.

**Split-Brain Failure Mode**

During a read-only audit, I found that the architecture was documented but not fully enforced in code.

```text
Feast FileSources read:
output/offline_store/

Materialization quality gate accepted:
--offline-store-dir <arbitrary path>
```

This allowed a potential split-brain condition:

```text
Quality gate validates path A
        while
Feast materializes path B
```

A successful validation would not prove that the data actually written to Redis was valid.

This was a real reliability risk, not merely a documentation inconsistency.

**Contract Enforcement**

I enforced the canonical path at the materialization boundary:

```python
_CANONICAL_OFFLINE_STORE_DIR = Path("output/offline_store")
```

I removed the independent `offline_store_dir` parameter from:

```python
materialize(...)
materialize_incremental(...)
```

I also removed `--offline-store-dir` from:

```bash
featureforge materialize
featureforge materialize-incremental
```

The generic offline feature-validation library remains path-configurable for isolated tests and reusable library workflows.

The production-like materialization boundary is intentionally not path-configurable because it must validate exactly the location that Feast reads.

Commit:

```text
54297bf fix: enforce canonical offline store for materialization
```

**Testing Strategy**

Updated materialization unit tests to mock the validator at the orchestration boundary.

The tests now verify:

- Valid persisted-feature reports allow full materialization.
- Valid persisted-feature reports allow incremental materialization.
- Invalid reports block full materialization.
- Invalid reports block incremental materialization.
- Blocked manifests are written on failure.
- Completed manifests are written after successful materialization.
- Feast is not called when validation fails.
- Explicit UTC timestamp contracts remain enforced.

The testing split is now:

```text
Unit tests:
materialization orchestration, quality-gate decisions,
manifests, and Feast boundary

Integration tests:
real canonical Parquet source → Feast → Redis → online parity
```

This keeps unit tests focused and fast while using integration tests to prove the real multi-component path.

**Documentation Updated**

Updated:

- `README.md`
- `ARCHITECTURE.md`
- `CONTRIBUTING.md`

The documentation now explains:

- The canonical `output/offline_store/` contract.
- Offline and online feature-store responsibilities.
- Persisted-feature validation before materialization.
- Blocked and completed materialization manifests.
- Offline/online serving parity.
- Why materialization cannot accept an independent source-path option.
- Future migration to one environment-owned S3 URI.

The future production-oriented contract will conceptually look like:

```text
s3://featureforge-<environment>/offline-store/
```

That single environment-owned URI should be shared by the backfill writer, quality gate, Feast sources, manifests, lineage metadata, freshness checks, and parity checks.

**Validation Results**

Formatting:

```text
ruff format --check .
47 files already formatted
```

Linting:

```text
ruff check .
All checks passed!
```

Unit tests:

```text
pytest tests/unit/ -v
122 passed
```

Integration tests:

```text
pytest tests/integration/ -v
7 passed
```

Total verified tests:

```text
129 passed
```

**Commits Published**

```text
8082bb9 fix: align E2E serving flow with canonical offline store
029aec3 Day 11: Pre-materialization quality gate
5ad96e9 docs: add ADR for offline-online feature store split
eb01fcc docs: define canonical offline store contract
54297bf fix: enforce canonical offline store for materialization
0b5a880 docs: document canonical offline store quality gate
979b979 style: format materialization modules
```

All commits are pushed to `main`. Local and remote branches are synchronized, and the working tree is clean.

**What I Understood**

- A quality gate only has value if it validates the exact dataset consumed downstream.
- A configurable path can become a serious reliability risk when it breaks ownership between validation and materialization.
- “One source of truth” must be enforced technically through APIs and configuration boundaries, not only described in documentation.
- Data-platform reliability includes identifying and preventing split-brain source-of-truth failures.
- Unit tests should isolate orchestration and external boundaries, while integration tests should prove the real component path.
- ADRs are most valuable when code, tests, documentation, and operations enforce the decisions they describe.
- A materialization API that removes ambiguous source-path options can prevent an entire class of operational mistakes.
- Manifests provide evidence of both successful and blocked promotion attempts.

**Relevance to the L5 Roadmap**

This work directly supports my Data & Feature Infrastructure / ML Platform Engineer roadmap by demonstrating:

- A trustworthy offline-to-online feature-serving path.
- Clear ownership boundaries between Parquet, Feast, and Redis.
- Pre-materialization quality gates that protect online serving.
- Detection and elimination of split-brain data-contract risks.
- Architecture enforcement through API design.
- ADRs for durable technical decisions.
- Operational evidence through manifests, idempotency, parity tests, unit tests, and integration tests.
- A public GitHub history that demonstrates system-design thinking, not only feature implementation.

**What I Deliberately Did Not Add Yet**

- Freshness SLO enforcement.
- Alerting and automated incident response.
- Environment-owned S3 configuration.
- DynamoDB online-store deployment.
- Production lineage infrastructure.
- Kafka, Flink, Kubernetes, or Terraform-heavy infrastructure.

These remain future milestones. The local V1 contract is intentionally simple:

```text
one canonical offline source
        ↓
validated before materialization
        ↓
consumed by Feast
        ↓
parity-checked against Redis
```

**Result**

Completed FeatureForge Days 11 and 12.1 by adding a persisted offline-feature quality gate and enforcing one canonical offline-store contract.

The platform now validates the exact Parquet data that Feast reads, blocks full and incremental materialization when persisted features fail validation, writes blocked or completed manifests, and verifies the canonical Parquet → Feast → Redis path through integration tests.

---

## September 22, 2026

**FeatureForge | Day 10 — End-to-End Online Serving with Feast, Redis, and Make Demo Complete ✓**

Today I completed the online serving and orchestration layer of FeatureForge: Full and Incremental Feast materialization into Redis, online feature lookup, deterministic content ranking, and a one-command end-to-end demo. The repository now demonstrates a complete vertical slice from synthetic data to real-time feature serving.

**What I Built**

- Feast materialization commands:
  - `featureforge materialize` — full materialization with explicit UTC interval.
  - `featureforge materialize-incremental` — incremental materialization using Feast's stored watermark.
- Redis online store:
  - Docker Compose service `featureforge-redis`.
  - Feast online store configured for Redis.
- Online feature lookup:
  - `feature_repo/online_lookup_demo.py` — retrieves current user engagement features.
  - Graceful handling of missing entities.
- Deterministic ranking:
  - `feature_repo/personalization_demo.py` — ranks candidate content by combined user and content scores.
  - Transparent scoring formula and stable tie-breaker.
- End-to-end orchestration:
  - `scripts/run_end_to_end.py` — generate → backfill → materialize → lookup → ranking.
  - Configurable `USER_ID`, `TOP_K`, `OUTPUT_DIR`, and `SKIP_INCREMENTAL`.
- Makefile targets:
  - `make demo` — one-command platform demo.
  - `make e2e`, `make e2e-no-skip`, `make e2e-clean` — CI-style runs.
- Updated:
  - `README.md`
  - `ARCHITECTURE.md`
  - `CONTRIBUTING.md`

The repository now documents and demonstrates the complete path from synthetic event generation through offline features, Feast materialization, Redis serving, online lookup, and deterministic ranking.

**Key Results**

| Metric | Value |
|---|---:|
| Source events | 10,200 |
| Backfill partitions | 6 observation dates |
| Feature views materialized | 2 (user, content) |
| Online store | Redis via Docker Compose |
| Demo user | `user_000290` |
| Engagement score | 0.2303 |
| Engagement segment | `low_engagement` |
| Ranked candidates | 9 |
| Requested top-k | 5 |
| Top result | `content_000216` (score 0.2034) |
| Test suite | 121 tests passing |
| Ruff | All checks passed, 43 files formatted |

The demo executes the full pipeline in under a minute and produces deterministic, interpretable results.

**The Main Breakthrough**

The previous days established offline feature correctness, Feast historical retrieval, and ML training. Today closed the loop by adding online serving with explicit time contracts and reproducible orchestration.

The key insight was treating materialization and serving as first-class platform features, not as an afterthought:

```text
offline feature partitions
        ↓
Feast full or incremental materialization
        ↓
Redis online store
        ↓
online feature lookup
        ↓
deterministic ranking decision
```

Wrapping Feast materialization behind explicit CLI commands gives me:

- clear UTC start and end boundaries
- deterministic manifest paths
- easier failure simulation and auditability
- a foundation for future quality gates and freshness checks

**Explicit Time Contracts**

Full materialization requires timezone-aware UTC datetimes:

```text
start_time < end_time
both timezone-aware (UTC)
```

Incremental materialization uses Feast's stored watermark:

```text
start_time = Feast materialization watermark
end_time = explicit UTC datetime
```

Every successful run writes a JSON manifest under:

```text
output/materialization_manifests/materialize-<start>-to-<end>.json
output/materialization_manifests/materialize-incremental-to-<end>.json
```

Manifests record:

- run type
- start and completion timestamps
- status
- mode (`full` or `incremental`)
- Feast repository path
- time range or incremental end time
- manifest output directory

**Online Lookup and Ranking**

Online lookup retrieves current feature values through Feast feature services:

```text
user_engagement_service → UserEngagementOnlineFeatures
content_popularity_service → ContentPopularityOnlineFeatures
```

Missing entities return `None` instead of raising opaque errors.

Ranking combines user and content scores:

```text
ranking_score =
    0.45 × user_engagement_score +
    0.55 × content_popularity_score
```

Candidates are sorted by:

1. descending overall score
2. ascending `content_id` as a stable tie-breaker

This is intentionally simple and transparent. It demonstrates how a consumer uses online feature values; it is not intended as a production recommendation model.

**Before vs. After**

| Aspect | Before (Day 9) | After (Day 10) |
|---|---|---|
| Materialization | Not implemented | Full and incremental with explicit UTC contracts |
| Online store | Redis configured but unused | Actively serving materialized features |
| Online lookup | Not implemented | `online_lookup_demo.py` with typed features |
| Ranking | Not implemented | Deterministic scoring with stable tie-breaker |
| Orchestration | Manual multi-step flow | `make demo` one-command end-to-end demo |
| Documentation | Offline and ML focus | Complete serving and orchestration workflows |

The improvement was not achieved by adding complexity. It came from making the serving path explicit, testable, and reproducible.

**Technical Decisions**

1. **Explicit UTC intervals for full materialization** — Require timezone-aware `start_time` and `end_time` instead of relying on Feast defaults. This makes audits and tests easier.
2. **Incremental materialization using Feast watermark** — Leverage Feast's stored state for incremental runs while still recording explicit end times and manifests.
3. **Redis as local online store** — Use Redis through Docker Compose for reproducible local serving; document DynamoDB as the AWS production profile.
4. **Feature services for online lookup** — Use Feast feature services to expose curated feature sets instead of requiring clients to repeat feature-view and field selection.
5. **Transparent ranking formula** — Use a simple weighted sum of user and content scores with a stable tie-breaker. This keeps the demo interpretable.
6. **End-to-end orchestration script** — Centralize generate → backfill → materialize → lookup → ranking in one script for reproducible demos and CI runs.
7. **Makefile as developer interface** — Provide `make demo`, `make e2e`, and related targets to reduce cognitive load for running the platform.

**Key Learnings**

- Materialization needs explicit time contracts. Feast's defaults are convenient, but explicit UTC intervals and deterministic manifests make the platform more auditable and testable.
- Online serving exposes upstream mistakes. Wrong feature names, missing entities, or non-deterministic ranking become immediately visible in the demo.
- One-command demos are a force multiplier. `docker compose up -d && make demo` turns a multi-step pipeline into something anyone can understand in 30 seconds.
- Documentation is a feature. Clear README, architecture, and contributing docs tell a significantly better story than a half-dozen half-finished features.
- Stable tie-breakers matter. Sorting by score alone produces non-deterministic output when scores tie; adding `content_id` as a secondary key makes the ranking reproducible.
- Graceful missing-entity handling improves debuggability. Returning `None` with a clear log is better than opaque Feast errors for missing keys.
- Incremental materialization is only as good as its watermark. Explicit end times and manifests make it easier to reason about what was materialized and when.
- Redis is a good local fit. It runs reproducibly through Docker Compose and supports low-latency key-value access for online features.
- The serving layer is where platform reliability becomes visible. Incorrect feature values, stale materialization, or missing entities are immediately obvious in the demo output.

**Commands**

```bash
# Start Redis
docker compose up -d

# Run the full end-to-end demo
make demo

# Customize the demo
make demo USER_ID=user_000290 TOP_K=5
make demo OUTPUT_DIR=output_demo

# Run full materialization explicitly
featureforge materialize \
  --repo feature_repo \
  --start-time 2026-03-20T00:00:00+00:00 \
  --end-time 2026-03-25T00:00:00+00:00 \
  --manifest-output output

# Run incremental materialization
featureforge materialize-incremental \
  --repo feature_repo \
  --end-time 2026-03-25T00:00:00+00:00 \
  --manifest-output output

# Run online lookup for a specific user
python feature_repo/online_lookup_demo.py --user-id user_000290

# Run personalization ranking
python feature_repo/personalization_demo.py \
  --user-id user_000290 \
  --top-k 5

# Validate the repository
pytest -v && ruff check . && ruff format --check .
```

**Files Changed**

- `src/featureforge/materialize.py` — Full and incremental Feast materialization.
- `src/featureforge/serving.py` — Online feature lookup and deterministic ranking.
- `scripts/run_end_to_end.py` — End-to-end orchestration script.
- `feature_repo/online_lookup_demo.py` — Online feature lookup demo.
- `feature_repo/personalization_demo.py` — Personalization ranking demo.
- `feature_repo/feature_services.py` — Feature service definitions.
- `Makefile` — `demo`, `e2e`, `e2e-no-skip`, `e2e-clean` targets.
- `tests/unit/test_materialize.py` — Materialization timestamp and manifest tests.
- `tests/unit/test_serving.py` — Online lookup and ranking tests.
- `README.md`, `ARCHITECTURE.md`, `CONTRIBUTING.md` — Complete documentation update.

**Quality Gate**

```text
121 tests passing
43 files already formatted
All checks passed
Documentation commit pushed to main
828 insertions
1,464 deletions (net documentation cleanup)
```

The full workflow now passes validation from synthetic data generation through offline backfill, Feast materialization, Redis serving, online lookup, ranking, and documentation.

**Roadmap Alignment**

FeatureForge now demonstrates end-to-end ownership of:

- Behavioral synthetic-data generation.
- Event-time-aware feature computation.
- Point-in-time-correct Feast retrieval.
- Time-based model evaluation.
- Reproducible preprocessing and model persistence.
- Training-data diagnostics.
- Data and feature quality validation.
- Feast full and incremental materialization.
- Redis online serving and feature lookup.
- Deterministic content ranking.
- End-to-end orchestration and one-command demo.
- Documentation and operational workflows.

The project has moved from an ML-ready feature platform to a complete end-to-end feature infrastructure demonstration with online serving.

**Result**

Completed FeatureForge Day 10 with end-to-end online serving: Full and incremental Feast materialization into Redis, online feature lookup, deterministic content ranking, and a one-command platform demo.

The final demo executed successfully with:

- 10,200 source events
- 6 backfill partitions
- 2 feature views materialized
- Online lookup for `user_000290`
- Engagement score 0.2303, segment `low_engagement`
- 9 candidates ranked, top-5 returned
- Top result `content_000216` with score 0.2034

The most important improvement came from making the serving path explicit, testable, and reproducible, with clear time contracts and deterministic behavior.

---

# September 21, 2026

**FeatureForge | Day 9 — ML-Ready Behavioral Training Pipeline Complete ✓**

Today I completed the end-to-end ML training pipeline with behavioral synthetic data, Feast historical retrieval, and time-based model evaluation. The key breakthrough was fixing the synthetic data generator to create realistic behavioral differences between users, which gave the model genuine predictive signal.

**What I Built**

- Enhanced synthetic data generation:
  - `behavioral` mode with persistent per-user `activity_weight`
  - Event counts from `Poisson(activity_weight * base_rate)`
  - Realistic engagement heterogeneity without label leakage
- Feast integration:
  - `entities.py` — `user` and `content` entities
  - `sources.py` — `FileSource` pointing to `output/offline_store`
  - `feature_views.py` — 7-day lookback feature views
  - `feature_services.py` — curated feature services
  - `historical_retrieval_demo.py` — point-in-time training dataset generation
- ML training pipeline:
  - `scripts/train_baseline.py` — sklearn Pipeline with time-based splits
  - `scripts/diagnose_baseline.py` — diagnostic analysis and drift detection
  - Persisted `baseline_logreg_pipeline.joblib` + `baseline_logreg_metrics.json`
- Comprehensive documentation:
  - Updated `README.md` with ML pipeline and Feast workflows
  - Updated `ARCHITECTURE.md` with complete Day-9 additions
  - Updated `CONTRIBUTING.md` with ML and Feast contribution guidelines

**Key Results**

| Metric | Value |
|---|---|
| Input labels | 1,000 |
| Retrieved rows | 893 |
| Retrieval rate | 89.3% |
| Test AUC | 0.6973 |
| Precision@25 | 0.84 |
| Recall@25 | 0.3134 |
| Test positive rate | 50.0% |

**Key Learnings**

- **Behavioral realism creates predictive signal** — Independent random events per user produce no signal. Persistent per-user activity weights create genuine engagement differences that historical features can predict.
- **Point-in-time correctness is non-negotiable** — Every stage enforces explicit event-time boundaries: feature window `(observation_time - window_days, observation_time]`, label window `(observation_time, observation_time + label_horizon]`.
- **Timezone bugs are silent killers** — The PySpark parity layer caught a real one-hour offset from passing Python `datetime` directly into Spark `TimestampType`. Fix: encode as UTC epoch microseconds (plain integers) before entering Spark.
- **Simple models on correct data beat complex models on leaked data** — Logistic Regression with 0.70 AUC from correct data is more valuable than any model with inflated metrics from leakage.
- **Feast historical retrieval enforces point-in-time joins** — Latest feature value where `timestamp <= event_timestamp`, preventing future-data leakage automatically.
- **Time-based splits test true generalization** — Chronological train/val/test with no shuffling reveals temporal drift and future generalization gaps.

**Before vs After**

| Aspect | Before (Day 8) | After (Day 9) |
|---|---|---|
| Event generation | `independent` mode | `behavioral` mode |
| User differences | None (i.i.d.) | Persistent `activity_weight` |
| Test AUC | ~0.45 (inverted) | ~0.70 (genuine signal) |
| Feast integration | Sources + views only | Historical retrieval + training |
| ML pipeline | Not implemented | sklearn Pipeline + diagnostics |
| Documentation | Basic | Complete (README, ARCHITECTURE, CONTRIBUTING) |

**Technical Decisions**

1. **Behavioral mode over independent** — Fixed per-user `activity_weight` sampled once, used for all event sampling. Creates realistic heterogeneity without label leakage.
2. **Feast FileSource over partitioned Parquet** — Simple, correct, production-pattern. `partition_by_timestamp=True` enables partition pruning.
3. **Historical retrieval before training** — Point-in-time joins at retrieval time, not training time. Feast handles the complexity.
4. **Time-based splits** — Chronological train (70%), validation (15%), test (15%). No shuffling. Tests true out-of-time generalization.
5. **Pipeline persistence** — StandardScaler + LogisticRegression as one `joblib` artifact. Prevents training-serving skew.
6. **Deterministic missing-value handling** — `days_since_last_activity` filled with 999.0 for users with no events. Reproducible preprocessing.
7. **Removed constant features** — `window_days` (always 7) has no predictive signal. Excluded from training.

**Commands**

```bash
# Generate source data (behavioral mode)
featureforge generate --config configs/synthetic_data.yaml --output output/source_data

# Run backfill
featureforge backfill --input output/source_data --output output/offline_store \
  --start-date 2026-03-10 --end-date 2026-03-12 --window-days 7

# Historical retrieval
python feature_repo/historical_retrieval_demo.py

# Train model
python scripts/train_baseline.py

# Diagnostics
python scripts/diagnose_baseline.py

# Validate
pytest -v && ruff check . && ruff format --check .
```

**Files Changed**

- `feature_repo/entities.py` — Feast entities
- `feature_repo/sources.py` — FileSource definitions
- `feature_repo/feature_views.py` — Feature view definitions
- `feature_repo/feature_services.py` — Feature service definitions
- `feature_repo/historical_retrieval_demo.py` — Historical retrieval demo
- `scripts/train_baseline.py` — ML training pipeline
- `scripts/diagnose_baseline.py` — Diagnostic analysis
- `configs/synthetic_data.yaml` — Behavioral mode configuration
- `src/featureforge/synthetic_data.py` — Behavioral event generation
- `src/featureforge/config.py` — Event generation mode config
- `tests/unit/test_synthetic_data.py` — Behavioral mode tests
- `README.md`, `ARCHITECTURE.md`, `CONTRIBUTING.md` — Complete documentation update

**Stats**

- 98 tests passing
- 35 files already formatted
- All checks passed
- 5 commits pushed to main
- 3 documentation files updated (1,170 insertions, 35 deletions)

**Day 9 complete.** The feature platform now has a complete ML training pipeline with genuine predictive signal (test AUC 0.70), point-in-time correctness enforced at every stage, production-pattern Feast integration, and comprehensive documentation.

---

## September 20, 2026

**FeatureForge | Day 8 — Feast Historical Feature Retrieval complete ✓**

Implemented Feast integration for point-in-time correct historical feature retrieval, connecting Spark-generated Parquet feature snapshots with observation data through a production-grade feature store configuration.

**What I built**
- Feast configuration in `feature_repo/`:
  - `feature_store.yaml` — SQLite-based offline and online store for local development
  - `sources.py` — `FileSource` with `partition_by_timestamp=True` for efficient Spark Parquet backfills
  - `entities.py` — `user_id` and `content_id` as Feast entities
  - `feature_views.py` — `user_features` and `content_features` with `timestamp_col` and `created_timestamp_col`
  - `feature_services.py` — `personalization_service` for curated feature selection
- Historical retrieval demo in `historical_retrieval_demo.py`:
  - Observation data with `event_timestamp` (user interactions) and `label_timestamp` (target labels)
  - `get_historical_features()` with point-in-time join semantics
  - Output: `historical_features.parquet` with leakage-free training data
- CLI integration in `src/featureforge/cli.py`:
  - `featureforge retrieve` command with `--observations` flag
  - Automatic output to `data/historical_features.parquet`
- `.gitignore` updates:
  - `feature_repo/data/` — excludes local Feast SQLite databases (`registry.db`, `online_store.db`)
  - `feature_repo/__pycache__/` — excludes Python bytecode

**Key learnings**
- Feast performs **point-in-time joins** by matching `event_timestamp` to the latest feature with `timestamp <= event_timestamp` — prevents future-data leakage
- `timestamp_col` = feature event time (when the feature value became valid), `created_timestamp_col` = write time (when Feast recorded it) — both required for correctness
- `partition_by_timestamp=True` on `FileSource` enables efficient incremental backfills by pruning irrelevant Parquet partitions
- Observation data can carry multiple timestamp columns (`event_timestamp`, `label_timestamp`) — Feast uses only `event_timestamp` for the join, labels pass through unchanged
- Spark-generated Parquet files work seamlessly as Feast offline sources when schema matches (entity keys, feature columns, `timestamp`, `created_timestamp`)

**Commit**
- `fc3a446` — "feat: add Feast historical feature retrieval" (8 files, +178/-1)
- Successfully pushed to `origin/main`

**What's next (Day 9)**
- Training dataset generation from `historical_features.parquet`
- First model training run with correct point-in-time features
- Feature validation tests (null checks, distribution drift)
- CI/CD pipeline for feature backfills + Feast apply

---

## September 19, 2026

**FeatureForge | Day 7 — Spark-Native Parquet Backfills Complete ✓**

Today I completed and validated the Spark-native Parquet backfill path with full engine parity against the Pandas reference implementation.

**What I Built**

- Added two Spark feature-computation paths in `spark_features.py`:
  - `compute_*_features_spark()` for in-memory `SyntheticDataset` parity tests.
  - `compute_*_features_from_parquet()` for the production disk-based path.
- Used UTC epoch microseconds with Spark `LongType` to avoid JVM timezone conversion bugs.
- Added deterministic Parquet writing in `storage.py` with `coerce_timestamps="us"` for Spark 4.x compatibility.
- Added engine selection through `engine: Literal["pandas", "spark"]` in `backfill.py`.
- Added parity tests verifying that Spark features from Parquet match the Pandas reference for users and content.
- Added validation for non-positive `window_days`.
- Extended run manifests with Git SHA, engine, input/output paths, record counts, duration, and status.

**Key Learnings**

- Spark `TimestampType` can be shifted by the JVM's default timezone during Python ↔ Spark conversion, even when `spark.sql.session.timeZone` is set to UTC.
- UTC epoch integers have no timezone ambiguity and are safer at runtime boundaries.
- Both engines use identical window semantics:

  ```text
  (observation_time - window_days, observation_time]
  ```

- Parquet timestamps must be coerced to microseconds with `coerce_timestamps="us"` for Spark 4.x compatibility.
- Entity IDs must be read separately from Parquet so users or content items with zero events still appear in Spark output, matching the Pandas reference exactly.
- Full engine parity includes values, schema, null handling, timestamps, zero-activity entities, and audit metadata.

**Commit:**

```text
d1394cf feat: add Spark-native Parquet backfills
```

Successfully pushed to `origin/main`.

**Next Step — Day 8**

- Add Feast entities, sources, and feature views.
- Add Redis materialization through Docker Compose.
- Implement historical retrieval and point-in-time-correctness tests.
- Add a `make demo` command for a one-command end-to-end workflow.

---

## September 18, 2026

**FeatureForge | Day 6 — PySpark Parity Layer for Point-in-Time Features**

Today I added a second execution engine for both FeatureForge feature views: a PySpark implementation that is validated against the existing Pandas reference logic.

The focus was not simply to "use Spark." The goal was to preserve the exact feature semantics across execution engines and prove that the distributed implementation produces the same results as the trusted local reference implementation.

**Day 6 Goal**

The goal for Day 6 was to introduce PySpark transformations without changing the established feature contract:

```
Pandas reference implementation
        ↓
PySpark implementation
        ↓
parity tests
        ↓
same point-in-time feature semantics
```

This creates a correctness baseline before moving toward larger-scale batch processing.

**PySpark Feature Implementations**

Added `src/featureforge/spark_features.py` with two Spark-based feature functions:

```
compute_user_engagement_features_spark(...)
compute_content_popularity_features_spark(...)
```

Both implementations preserve the same semantics as the Pandas reference in `features.py`:

- Exact temporal window:

  ```
  observation_time - window_days < event_time <= observation_time
  ```

- Exclusion of events at or after `observation_time`.
- No future-data leakage.
- Identical typed event-count logic:
  - `search_count`
  - `play_count`
  - `watch_count`
- Identical `days_since_last_activity` calculation.
- Identical `days_since_last_view` calculation.
- Same zero-feature branch for users or content items with no activity in the selected window.
- Identical rejection of non-positive `window_days`.

The goal was semantic parity, not merely similar output columns.

**Parity Testing**

Added `tests/unit/test_spark_features.py` with nine parity tests covering:

- Empty datasets.
- Exact observation-time boundaries.
- Events one second after the observation timestamp.
- Events exactly at the lower window boundary.
- Typed event aggregation across multiple users and content items.
- Floating-point equality for `average_watch_seconds`.
- Randomized datasets with 200–300 events.
- Zero-feature output for entities without activity.
- Identical rejection of non-positive `window_days`.

The tests compare the Pandas and PySpark results rather than validating Spark in isolation.

This matters because a Spark implementation can pass internal tests while still disagreeing with the reference implementation on temporal boundaries, null handling, aggregation behavior, or floating-point results.

**The Timezone Bug**

The first Spark implementation exposed a real timezone bug.

I initially passed Python `datetime` objects with `tzinfo=UTC` directly into Spark `TimestampType` columns. Four of the nine parity tests failed with an exactly one-hour offset in:

- `days_since_last_activity`
- `days_since_last_view`

The failure was subtle because the resulting values still looked plausible.

The observed difference was:

```
-0.041666666666666664 days
```

That value is exactly negative one hour, not negative one minute.

**Debugging the Offset**

I first tried setting the Spark SQL session timezone to UTC:

```
spark.sql.session.timeZone = "UTC"
```

The problem persisted.

The error showed that the issue was not simply the configured Spark SQL timezone. Spark's `TimestampType` conversion crosses the Python-to-JVM boundary through Py4J and Arrow. During that round trip, naive datetime values can be interpreted using the host machine's local timezone.

The host timezone was:

```
Europe/Bucharest
```

That local timezone silently shifted values by the local UTC offset during the Python → JVM → Python conversion.

The important lesson was that timezone-aware Python objects are not enough to guarantee safe behavior at a cross-runtime boundary.

**Structural Fix: UTC Epoch Microseconds**

I removed direct Python `datetime` values from the Spark boundary.

Before creating Spark DataFrames, event timestamps are converted to UTC epoch microseconds and stored as `LongType` integers:

```
def _to_epoch_micros(value: datetime) -> int:
    if value.tzinfo is None:
        raise ValueError("event_time must be timezone-aware")

    return int(value.astimezone(UTC).timestamp() * 1_000_000)
```

After collecting Spark results, the integer representation is converted back into a timezone-aware UTC datetime:

```
def _from_epoch_micros(value: int) -> datetime:
    return datetime.fromtimestamp(value / 1_000_000, tz=UTC)
```

The resulting boundary model is:

```
Python datetime
        ↓
UTC normalization
        ↓
epoch microseconds as LongType
        ↓
Spark filtering and aggregation
        ↓
epoch microseconds
        ↓
timezone-aware UTC datetime
```

This makes `_filter_window` compare plain integer values instead of timezone-sensitive Spark timestamps.

**Why This Fix Is Correct**

Encoding timestamps as UTC epoch integers is the correct structural solution for this boundary because:

- An integer has no timezone to reinterpret.
- The representation is explicit.
- Python and JVM runtimes exchange the same value.
- Local machine timezone settings cannot silently shift the timestamp.
- Window comparisons become deterministic.
- The conversion logic can be tested independently.
- The approach works consistently across local development and CI environments.

This was not a test workaround. It removed the ambiguity at the system boundary.

**What I Understood**

- Parity tests are not merely a confirmation exercise; they can expose real semantic bugs between two execution engines.
- Timezone bugs are especially dangerous in feature pipelines because they may produce plausible values instead of obvious failures.
- A one-hour recency shift can pass Pydantic validation while still corrupting training or serving features.
- Setting a framework timezone configuration is not always sufficient when values cross language-runtime boundaries.
- At Python/JVM boundaries, time should be normalized explicitly and encoded in a timezone-independent representation.
- UTC epoch microseconds provide an unambiguous interchange format for timestamp values.
- A reference Pandas implementation is valuable because it gives the PySpark implementation something concrete to match.
- Distributed processing should preserve existing feature semantics before it introduces scale.
- Structural fixes are preferable to configuration-based workarounds when the problem is caused by ambiguous data representation.

**Git Commit History**

Today's implementation was split into focused commits:

```
d6d4ec3  feat: add PySpark parity layer for point-in-time features
a1f61b9  docs: document PySpark parity layer and timezone fix
```

Both commits were pushed successfully, and `main` is synchronized with `origin/main`.

The commit structure keeps the implementation and its architectural explanation separate while preserving a clear history of the change.

**Quality Gate**

The final validation passed:

```
ruff format --check .
ruff check .
pytest -v
```

```
27 files already formatted
All checks passed!
89 passed in 8.17s
```

The complete test suite now validates both the Pandas reference implementation and the PySpark parity layer, including the timezone-sensitive cases that initially exposed the bug.

**What This Proved Today**

Parity testing caught a real, silent bug that would have produced incorrectly computed recency features in production.

The bug did not crash the pipeline. It produced a one-hour shift in values such as:

```
days_since_last_view
days_since_last_activity
```

The values still satisfied the Pydantic constraints and could have passed superficial inspection. Only comparison against the reference implementation exposed the semantic mismatch.

This is exactly the type of bug a feature platform must detect before its outputs feed model training or online inference.

**What I Deliberately Did Not Do**

I did not use a partial fix such as:

```
"Just set spark.sql.session.timeZone to UTC and hope."
```

I also did not weaken the parity tests or introduce special cases for the failing examples.

Instead, I removed the ambiguity at the Python/JVM boundary by using UTC epoch microseconds. This took more effort than changing a configuration property, but it produced a structurally correct implementation that is easier to reason about and safer across environments.

That distinction matters more than simply being able to say that PySpark was installed and used.

**Roadmap Alignment**

FeatureForge now has two independently executable feature engines:

```
Pandas reference logic
        ↓
trusted semantic baseline

PySpark implementation
        ↓
scalable execution path

parity tests
        ↓
semantic equivalence
```

This directly supports the L5 Data & Feature Infrastructure roadmap by demonstrating:

- Batch feature computation.
- Point-in-time correctness.
- Cross-engine semantic parity.
- Timezone-safe data processing.
- Test-driven distributed transformation design.
- Production-oriented debugging.
- Explicit runtime-boundary handling.

The next step is to build on this parity layer for larger-scale backfills and future Feast integration.

**Result**

Completed FeatureForge Day 6 by adding PySpark implementations for user engagement and content popularity features, backed by parity tests against the Pandas reference logic.

The parity suite caught a real one-hour timezone bug caused by direct Python `datetime` values crossing the Python/JVM boundary through Spark `TimestampType`. I fixed the issue structurally by converting timestamps to UTC epoch microseconds before Spark processing and restoring timezone-aware UTC datetimes after collection.

With 89 tests passing and all Ruff checks clean, FeatureForge now has a validated PySpark execution path that preserves the same point-in-time feature semantics as the Pandas implementation.

---

## September 17, 2026

**FeatureForge | Days 4–5 — Content Popularity Features & Idempotent Partitioned Backfills**

Today I completed two closely related FeatureForge milestones in one implementation session: content-level popularity features and date-range backfills. Both were implemented, tested, documented, and shipped incrementally.

FeatureForge now has a real offline feature-pipeline shape:

```
deterministic source data
        ↓
point-in-time feature computation
        ↓
partitioned Parquet feature store
        ↓
idempotent date-range backfill
        ↓
auditable run manifest
```

This is a significant step beyond in-memory feature computation. The project now resembles the structure expected from Spark batch jobs and Feast offline stores, while still keeping the reference implementation small and fully testable.

**Project Context**

FeatureForge is Project 1 of my Data & Feature Infrastructure / ML Platform Engineer L5 roadmap.

The platform is being built to support:

- Reproducible offline training data.
- Low-latency online ML feature serving.
- Point-in-time-correct historical retrieval.
- Idempotent backfills.
- Partitioned offline feature storage.
- Auditability through machine-readable run manifests.

**Day 4 — Content Popularity Features**

### Feature Contracts

Defined `ContentPopularityFeatures` and `ContentFeatureBatch` as Pydantic contracts, mirroring the existing user-engagement feature contracts.

The content feature contract provides a typed boundary for all content-level aggregates and keeps the same point-in-time fields and window semantics as the user-level features.

This symmetry is intentional:

```
UserEngagementFeatures
ContentPopularityFeatures
        ↓
same observation-time model
same lookback-window model
same validation principles
```

Using the same temporal model for both feature groups reduces the chance that user and content features silently use different definitions of "historical."

### Aggregation Logic

Implemented aggregation per `content_id` across:

- View count.
- Unique viewer count.
- Total watch time.
- Average watch time.
- Event-type counts.
- Recency based on the most recent eligible event.

The aggregation uses the same strict point-in-time boundary as the user-level feature computation:

```
observation_time - window_days < event_time <= observation_time
```

Any event at or after the observation timestamp is excluded. This prevents future information from entering the content features.

### Zero-Filling Inactive Content

Content items with no events in the selected window receive zero-valued features instead of being dropped.

This guarantees:

```
one feature record per content item
```

That behavior is important for downstream training and serving because consumers can distinguish between:

- A content item with zero activity.
- A missing content item caused by an incomplete aggregation.

### Content Feature Tests

Added unit tests covering:

- Events before the lookback window.
- Events at or after the observation timestamp.
- Event-type counts.
- Unique viewer counts.
- Average watch duration.
- Recency based on the most recent event.
- Rejection of non-positive window sizes.
- Zero-filled content items without activity.

The content feature implementation now follows the same tested temporal model as the user-level feature pipeline.

**Day 5 — Idempotent Partitioned Feature Backfills**

### Backfill Module

Built `src/featureforge/backfill.py` to compute both feature groups across a date range instead of a single observation timestamp.

The backfill layer iterates over an inclusive date range, computes features at UTC midnight for each observation date, and writes deterministic partitions for both feature views.

### CLI Command

Added the following CLI command:

```
featureforge backfill \
  --input <source-data> \
  --output <offline-store> \
  --start-date YYYY-MM-DD \
  --end-date YYYY-MM-DD \
  --window-days N
```

This makes historical feature generation repeatable and suitable for future orchestration.

### Offline Store Layout

Designed a stable, partitioned offline-store layout:

```
<output>/
├── user_engagement_features/
│   └── observation_date=YYYY-MM-DD/
│       └── features.parquet
├── content_popularity_features/
│   └── observation_date=YYYY-MM-DD/
│       └── features.parquet
└── manifests/
    └── backfill-<start>-to-<end>.json
```

The partition key makes the observation date explicit in the storage path and keeps user and content feature views separate.

### Idempotent Overwrites

Made backfills idempotent.

Rerunning the same date range:

- Writes to the same partition paths.
- Overwrites the existing partition deterministically.
- Does not append duplicate files.
- Does not create additional output partitions.
- Produces identical feature results for the same source data and configuration.

A real local run confirmed the behavior:

```
Three-day backfill:
- Exactly seven files produced.
- Repeating the identical backfill still produced exactly seven files.
```

The seven files consist of:

- Three user-feature partitions.
- Three content-feature partitions.
- One backfill manifest.

This is an important operational property because backfills are routinely retried after failures or rerun after code and configuration review.

### Backfill Manifest

Added a JSON run manifest capturing:

- Start date.
- End date.
- Window size.
- Run status.
- Output paths.
- Entity counts per partition.
- Feature views included in the run.

The manifest creates an auditable record of the backfill and makes it possible to understand which partitions were produced, with which parameters, and with what output counts.

**Testing and Quality Coverage**

Added tests for:

- Inclusive date ranges.
- Reversed date-range rejection.
- UTC-midnight observation timestamps.
- Correct user-feature partition writes.
- Correct content-feature partition writes.
- Idempotent overwrites.
- Rejection of non-positive window sizes.
- Backfill manifest correctness.
- Run metadata and every partition being recorded.
- CLI argument handling.
- Full CLI execution against real generated Parquet input.

The integration test `test_cli_backfill.py` exercises the complete backfill command end to end.

The test suite now validates not only individual feature calculations, but also the storage layout, rerun behavior, metadata, and command-line workflow.

**Git Workflow Discipline**

I kept the implementation incremental and reviewable:

```
39fafe3  feat: add point-in-time content popularity features
a6b7e01  feat: add idempotent partitioned feature backfills
d1369be  docs: document feature backfills and offline feature store
```

I also followed several Git hygiene practices:

- Staged files explicitly by path instead of using `git add .`.
- Ran `git diff --cached --check` before committing.
- Kept documentation changes in their own commit.
- Separated feature logic, backfill logic, and documentation in the commit history.
- Verified formatting, linting, and tests before closing the work.

The resulting history reads clearly:

```
feature logic
    ↓
backfill logic
    ↓
documentation
```

That structure makes the changes easier to review and the project history easier to understand.

**Quality Gate**

The final validation passed:

```
25 files already formatted
All checks passed!
80 passed in 2.70s
```

The repository is now cleanly formatted, linted, and tested across the complete Day 4 and Day 5 implementation.

**What I Understood**

- Content-level features should use the same temporal boundary model as user-level features; otherwise, different feature groups can describe different versions of history.
- Zero-filling entities with no activity is often more useful than dropping them because it preserves one output record per known entity.
- Backfills must be idempotent because reruns are a normal operational behavior, not an exceptional event.
- A stable partition path is part of the offline-store contract, not merely a filesystem detail.
- Overwriting deterministic partitions is safer than appending results when the same backfill may be retried.
- Run manifests make backfills auditable by recording parameters, status, output paths, and counts.
- Explicit counters and metadata are more valuable than a single success flag when diagnosing pipeline behavior.
- Staging Git changes by path helps prevent unrelated files from entering a commit.
- `git diff --cached --check` is a small but effective pre-commit guard against whitespace and patch-quality issues.
- Documentation should describe the implemented system, while feature and backfill code should remain separate and independently reviewable.
- Building a tested Pandas reference implementation before introducing Spark creates a correctness oracle for later parity tests.

**What This Pushes the Project Toward**

FeatureForge is no longer just in-memory feature computation on synthetic data.

It now has a real offline pipeline shape:

```
deterministic source data
        ↓
point-in-time user features
        ↓
point-in-time content features
        ↓
partitioned Parquet feature store
        ↓
idempotent date-range backfill
        ↓
auditable backfill manifest
```

That is the same general shape that scalable Spark batch jobs and Feast offline stores expect, which is why establishing this local reference implementation comes before introducing Spark.

**What I Deliberately Did Not Do Yet**

I deliberately did not add:

- Spark.
- Feast.
- Redis online materialization.
- Airflow or another orchestrator.
- Kafka or Flink.
- Kubernetes or cloud deployment.

Those components come later, after the local reference implementation is fully proven correct through tests.

The next step is not another feature group. It is a PySpark transformation layer with parity tests against today's Pandas-based reference logic.

**Day 4 and Day 5 Deliverables**

| Area | Deliverable |
|---|---|
| Content features | `ContentPopularityFeatures` and `ContentFeatureBatch` |
| Content aggregation | Views, unique viewers, watch time, averages, event counts, and recency |
| Backfill implementation | `src/featureforge/backfill.py` |
| CLI | `featureforge backfill` |
| Offline store | Date-partitioned user and content feature Parquet datasets |
| Idempotency | Deterministic partition overwrites without duplicate files |
| Manifest | Backfill metadata, status, paths, and entity counts |
| Tests | Unit and end-to-end CLI coverage |
| Documentation | Offline feature-store and backfill workflow |
| Quality gate | 80 tests passed, Ruff checks clean |

**Roadmap Alignment**

FeatureForge is progressing toward the L5 roadmap requirement of building trusted, versioned, point-in-time-correct features.

The project now demonstrates ownership of:

- Event-time-aware batch computation.
- User-level feature aggregation.
- Content-level feature aggregation.
- Partitioned offline storage.
- Idempotent historical backfills.
- Run-level auditability.
- Deterministic outputs.
- Testable feature contracts.
- Clear operational boundaries.

The next major engineering step is to translate the validated Pandas reference logic into PySpark while preserving exact semantic parity.

**Result**

Completed FeatureForge Days 4 and 5 in one focused session by adding point-in-time-correct content popularity features and idempotent partitioned backfills.

The project now computes both user and content feature groups, preserves one output record per entity, writes stable date-partitioned Parquet datasets, supports deterministic date-range backfills, and records every backfill run in a JSON manifest.

With 80 tests passing and all Ruff checks clean, the local offline feature-store reference implementation is ready for the next phase: PySpark transformations with parity tests against the Pandas implementation.

---

## September 16, 2026

**FeatureForge | Day 3 — Feature Engineering Pipeline**

Today I built the first feature-computation layer for FeatureForge: user-level engagement features derived from behavioral events.

FeatureForge is Project 1 of my Data & Feature Infrastructure / ML Platform Engineer L5 roadmap. The project is designed to provide reproducible offline training data, low-latency online ML feature serving, point-in-time-correct historical retrieval, and auditability through machine-readable run manifests.

**Day 3 Goal**

The goal for Day 3 was to calculate user-level engagement features from event history while making the temporal boundaries explicit and testable.

The implementation deliberately starts with one focused aggregation function, one typed feature contract, nine dedicated tests, and a CLI workflow. This establishes the correct semantics before scaling the computation with PySpark or integrating Feast.

**What I Built**

### 1. Feature Contracts

Defined `UserEngagementFeatures` in `feature_schema.py` with explicit point-in-time semantics:

```
class UserEngagementFeatures(BaseModel):
    user_id: str
    observation_time: datetime
    window_days: int

    event_count: int
    unique_content_count: int
    total_watch_seconds: int
    search_count: int
    play_count: int
    watch_count: int
    days_since_last_activity: float | None
```

Key design decisions:

- `observation_time` is the reference timestamp for feature computation.
- `window_days` defines the lookback-window size, such as seven days.
- `days_since_last_activity` is nullable for users with no activity in the selected window.

The feature model also includes cross-field validation to ensure that typed event counts cannot exceed the total event count.

This makes feature assumptions executable and prevents invalid feature records from silently entering downstream workflows.

### 2. Point-in-Time-Correct Aggregation

Implemented `compute_user_engagement_features()` in `features.py`:

```
def compute_user_engagement_features(
    dataset: SyntheticDataset,
    observation_time: datetime,
    window_days: int,
) -> UserFeatureBatch:
    """Compute point-in-time-correct user engagement features.

    Only events with event_time in (observation_time - window_days, observation_time]
    are included. This strictly excludes any event at or after observation_time,
    preventing future-data leakage.
    """
```

The feature window is defined as:

```
observation_time - window_days < event_time <= observation_time
```

The critical boundary decisions are:

- Use `> window_start`, not `>=`.
- Use `<= observation_time` as the upper bound.
- Exclude all events after the observation timestamp.
- Preserve the same semantics for every backfill and future computation.

This prevents future-data leakage, creates unambiguous window boundaries, and enables reproducible historical feature generation.

The implementation also handles:

- Empty event DataFrames.
- Users with no activity in the selected window.
- Zero-valued aggregate features for inactive users.
- `days_since_last_activity=None` when recency is not applicable.
- Proper Pandas-to-Pydantic type conversion.

### 3. Feature Test Coverage

Created `tests/unit/test_features.py` with nine tests:

| Test | Purpose |
|---|---|
| `test_excludes_events_at_or_after_observation_time` | Future events must never appear in features |
| `test_excludes_events_before_window_start` | Events older than the lookback window must not contribute |
| `test_user_with_no_events_gets_zeroed_features` | Empty DataFrames are handled correctly |
| `test_counts_typed_events_correctly` | Search, play, and watch events are classified separately |
| `test_computes_unique_content_count` | Repeated interactions count once for uniqueness |
| `test_sums_watch_seconds_within_window` | Watch time includes only in-window values |
| `test_days_since_last_activity_is_computed_from_most_recent_event` | Recency uses the most recent eligible event |
| `test_rejects_non_positive_window_days` | The lookback window must be strictly positive |
| `test_produces_one_feature_record_per_user` | Every user receives exactly one output record |

All tests pass deterministically.

The test suite is especially important here because temporal-boundary errors often produce plausible-looking numbers. Without explicit tests, future leakage can remain invisible.

### 4. Storage Extension

Added `read_synthetic_dataset()` to `storage.py` so generated Parquet data can be loaded back into Pydantic models:

```
def read_synthetic_dataset(input_dir: Path) -> SyntheticDataset:
    """Read a synthetic dataset from Parquet files."""
    users_df = pd.read_parquet(input_dir / "users.parquet")
    content_df = pd.read_parquet(input_dir / "content.parquet")
    events_df = pd.read_parquet(input_dir / "events.parquet")
    labels_df = pd.read_parquet(input_dir / "labels.parquet")

    users = [User(**row) for row in users_df.to_dict("records")]
    # ... etc
```

This creates a clean boundary between persisted offline data and feature computation:

```
Parquet files
      ↓
read_synthetic_dataset()
      ↓
SyntheticDataset
      ↓
feature computation
```

The feature pipeline no longer depends only on in-memory data generated during the same process. It can read and process persisted datasets as a separate workflow.

### 5. CLI Integration

Added the `compute-features` subcommand:

```
featureforge compute-features \
  --input output/day2_e2e \
  --output output/features_test \
  --observation-time 2026-03-31T23:59:59+00:00 \
  --window-days 7
```

The command reads the generated dataset, computes user-level engagement features, writes the result to Parquet, and prints an operational summary:

```
✓ Computed features for 500 users
Observation time: 2026-03-31 23:59:59+00:00
Window: 7 days
Output: output/features_test/user_engagement_features.parquet
```

This makes feature computation reproducible from the command line instead of requiring temporary scripts or manual notebook execution.

**Feature Output Validation**

Computed features for 500 users with a seven-day lookback window.

| Metric | Value |
|---|---|
| Shape | `(500, 10)` |
| Columns | `user_id`, `observation_time`, `window_days`, `event_count`, `unique_content_count`, `total_watch_seconds`, `search_count`, `play_count`, `watch_count`, `days_since_last_activity` |
| Null values | 121 in `days_since_last_activity` |
| Mean event count | 1.55 per user |
| Maximum event count | 6 events by one user |

The 121 null `days_since_last_activity` values are correct. They represent users with no activity during the selected lookback window, for whom recency is not applicable rather than missing due to a pipeline error.

**What I Understood**

- Point-in-time correctness is a design choice, not an automatic library feature. The implementation must explicitly define whether the window uses `>` or `>=` at the lower boundary and `<=` or `<` at the upper boundary.
- The wrong temporal boundary can silently leak future data into training features while still producing plausible-looking output.
- Empty Pandas DataFrames break assumptions about available columns. The implementation must check `.empty` before filtering or accessing columns.
- Nullable features can be intentional. `days_since_last_activity=None` means that recency is not applicable for a user without activity in the selected window.
- Feature contracts enable early validation. Pydantic cross-field validators can catch impossible records, such as typed event counts exceeding the total event count.
- Reading persisted Parquet data back into typed models creates a more realistic pipeline boundary than passing in-memory objects directly between stages.
- Minimal scope is a feature. One aggregation function, one contract, and nine focused tests are enough for Day 3; complexity can be added after the core semantics are proven.
- Correctness should be established in Pandas before translating the logic to PySpark for larger-scale backfills.

**Repository Status**

Current commit history:

```
git log --oneline -5
```

```
28bc60b feat: add user engagement feature computation
55c716d docs: add quality validation and run manifest documentation
24e781e feat: add run manifest generation
cf39a9a feat: add synthetic dataset quality validation
c76cf34 style: apply ruff formatting
```

All tests pass:

```
pytest -v
# 61 passed
```

Ruff validation also passes:

```
ruff check src tests
# All checks passed!
```

The repository now contains the deterministic data foundation, quality and manifest layers, persisted-dataset loading, the first point-in-time-correct feature computation, feature tests, and the `compute-features` CLI workflow.

**Day 3 Deliverables**

| File or directory | Purpose |
|---|---|
| `src/featureforge/feature_schema.py` | Pydantic contracts for feature records |
| `src/featureforge/features.py` | Point-in-time-correct user engagement aggregation |
| `src/featureforge/storage.py` | `read_synthetic_dataset()` for Parquet input |
| `src/featureforge/cli.py` | `compute-features` subcommand |
| `tests/unit/test_features.py` | Nine tests for feature correctness |
| `output/features_test/user_engagement_features.parquet` | Validated user-feature output |

**What This Enables Next**

### Day 4 — Content Popularity Features

The next feature layer will add `compute_content_popularity_features()` with aggregation per `content_id`.

Planned features include:

- View count.
- Unique viewers.
- Average watch duration.
- Trend score.

This will follow the same temporal-window logic and validation approach as the user-level features.

### Day 5 — Backfills

The following stage will introduce:

- Parameterized `--start-date` and `--end-date` options.
- Historical feature computation.
- Idempotency tests.
- Run manifests for backfill auditability.

### Phase 1 Completion

The broader Phase 1 target remains:

- PySpark transformations for scalable backfills.
- Partitioned Parquet feature datasets.
- Feast integration for feature definitions and historical retrieval.

**Roadmap Alignment**

FeatureForge Phase 1 requires:

> Calculate initial user engagement features and write partitioned Parquet by event date and feature view.

Day 3 completes the first half of this requirement. The Pandas implementation establishes the correct aggregation semantics and temporal boundaries, which can later be translated to PySpark for scale.

**Result**

Completed FeatureForge Day 3 by building the first point-in-time-correct feature-engineering layer. The project can now read persisted synthetic data, compute user-level engagement features for a defined observation timestamp and lookback window, validate the resulting feature records, and write the output as Parquet through the CLI.

The first feature computation is intentionally small but production-relevant: it establishes temporal correctness, typed contracts, edge-case behavior, test coverage, and a clean interface for future content features, backfills, PySpark transformations, and Feast integration.

---

## September 15, 2026

**FeatureForge | Day 2 — Quality Validation & Run Manifest**

Today I built the quality-validation and auditability layer on top of FeatureForge's deterministic synthetic-data foundation from Day 1.

FeatureForge is Project 1 of my Data & Feature Infrastructure / ML Platform Engineer L5 roadmap. The project is designed to provide reproducible offline training data, low-latency online ML feature serving, point-in-time-correct historical retrieval, and machine-readable auditability through generation manifests.

**Day 2 Goal**

The goal for Day 2 was to make generated data observable and auditable rather than merely reproducible.

The pipeline now does more than create Parquet files. It can validate the generated dataset, explain detected failures through dedicated counters, record the exact configuration and output paths, and preserve the complete state of a generation run in a machine-readable manifest.

**What I Built**

### 1. Quality Validation Layer

Implemented `DatasetQualityReport` in `quality.py` with ten independent quality dimensions:

| Dimension | What It Checks |
|---|---|
| Referential integrity | All user and content references exist |
| Temporal validity | `ingested_at >= event_time` for all events |
| Event semantics | Search events have no content reference |
| Watch semantics | Play/watch events have positive duration |
| Late-event semantics | Late events have positive delay |
| Label validity | Label windows end after observation time |
| Volume validation | Event and label counts match expected values |

Each violation increments a dedicated counter instead of failing silently.

The central insight was that quality validation is not only about rejecting data. It is about making failures visible, explainable, and actionable.

### 2. Quality Test Coverage

Created `tests/unit/test_quality.py` with 11 deterministic unit tests:

- One test verifies that a correctly generated dataset passes all checks.
- Ten tests intentionally create invalid dataset copies.
- Each invalid dataset targets one specific failure mode.
- Every test verifies that exactly the expected quality counter increments.

The complete quality test file passes:

```
pytest tests/unit/test_quality.py -v
# 11 passed
```

This test structure gives each validation rule a clear contract and prevents future changes from silently weakening a quality check.

### 3. Generation Run Manifest

Implemented `GenerationRunManifest` in `manifest.py` to capture the complete state of every generation run.

Example manifest structure:

```
{
  "generated_at": "2026-09-15T09:13:06.952601+00:00",
  "config": {
    "..."
  },
  "row_counts": {
    "users": 500,
    "content": 250,
    "events": 10200,
    "labels": 1000
  },
  "quality_report": {
    "passed": true,
    "unknown_event_user_reference_count": 0,
    "invalid_event_time_order_count": 0,
    "duplicate_count_matches_expected": true
  },
  "output_paths": {
    "users": "output/users.parquet",
    "content": "output/content.parquet",
    "events": "output/events.parquet",
    "labels": "output/labels.parquet"
  }
}
```

The manifest enables:

- Reproducible backfills by capturing the exact configuration.
- Auditability by storing quality results and output paths.
- Debugging by linking generated artifacts to their generation run.
- Downstream automation through a machine-readable contract.

A generated dataset is now accompanied by the metadata needed to understand how it was produced and whether it passed the expected quality checks.

### 4. CLI Integration

Extended `featureforge generate` so the end-to-end workflow now:

1. Generates the synthetic dataset.
2. Runs quality validation.
3. Persists the Parquet files.
4. Writes `run_manifest.json`.
5. Prints a summary table.

Example output:

```
           FeatureForge dataset generated            
┏━━━━━━━━━┳━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃ Table   ┃  Rows ┃ Path                            ┃
┡━━━━━━━━━╇━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┩
│ users   │   500 │ output/day2_e2e/users.parquet   │
│ content │   250 │ output/day2_e2e/content.parquet │
│ events  │ 10200 │ output/day2_e2e/events.parquet  │
│ labels  │  1000 │ output/day2_e2e/labels.parquet  │
└─────────┴───────┴─────────────────────────────────┘
Duplicate events: 200
Late events: 306
Run manifest: output/day2_e2e/run_manifest.json
```

The CLI now represents a complete quality-aware data-generation workflow rather than a simple file-writing command.

**Technical Decisions**

### Why Counters Instead of Boolean Flags?

Separate counters per failure mode provide much more diagnostic value than a simple `passed: false`.

In production, I want to answer questions such as:

- How many events failed each validation?
- Is the problem systemic or limited to a small edge case?
- Which data-quality rule should be fixed first?
- Can valid records be processed while invalid records are quarantined?

A boolean can tell me that something is wrong. Counters help explain what is wrong and how large the problem is.

### Why JSON Manifests?

JSON is a good fit for generation manifests because it is:

- Human-readable for debugging.
- Machine-parseable for CI/CD and monitoring.
- Git-diffable for audit trails.
- Language-agnostic for downstream consumers.

The manifest is both an operational artifact and a stable interface between the generation pipeline and future consumers.

### Why Not Fail on the First Error?

The validator collects all errors in one pass instead of stopping at the first violation.

This approach:

- Reduces repeated validation runtime.
- Provides a complete picture of dataset health.
- Makes debugging more efficient.
- Enables prioritization, such as fixing referential-integrity failures before investigating volume mismatches.

The purpose of the quality layer is not only to block bad data. It is also to provide enough information to diagnose and improve the system.

**What I Understood**

- Quality gates are a platform feature, not an afterthought.
- Explainable error counts are more useful than a simple boolean pass/fail result.
- Run manifests are essential for reproducible backfills, audits, debugging, and incident response.
- A generated dataset without its configuration, row counts, quality status, and output paths is difficult to reproduce and investigate.
- A portfolio project needs both working code and clear operational documentation.
- Day-by-day iteration creates visible progress while keeping each change focused and verifiable.
- Validation should produce information that can be consumed by both engineers and automation.
- Quality checks become more valuable when they are independently tested against intentionally invalid data.

**Repository Status**

Current commit history:

```
git log --oneline -7
```

```
55c716d docs: add quality validation and run manifest documentation
24e781e feat: add run manifest generation
cf39a9a feat: add synthetic dataset quality validation
c76cf34 style: apply ruff formatting
9909876 docs: document synthetic data generation workflow
8b493cd feat: add dataset generation CLI
e91d967 feat: add parquet dataset persistence
```

All tests pass:

```
pytest -v
# 52 passed
```

Ruff validation also passes:

```
ruff check src tests
# All checks passed!
```

The repository now includes the Day 1 foundation, the Day 2 quality layer, run-manifest generation, CLI integration, documentation, and an end-to-end validated output directory.

**Day 2 Deliverables**

| File or directory | Purpose |
|---|---|
| `src/featureforge/quality.py` | Quality validation with explainable counters |
| `src/featureforge/manifest.py` | Run auditability through configuration, counts, quality, and paths |
| `tests/unit/test_quality.py` | 11 tests covering valid and invalid datasets |
| `README.md` | Updated quality-validation and manifest documentation |
| `output/day2_e2e/` | Validated end-to-end run with Parquet files and manifest |

**What This Enables Next**

### Day 3 — Feature Engineering Pipeline

The next implementation phase is the first feature-computation layer:

- `features.py` — User-level aggregation with Pandas.
- `feature_schema.py` — Pydantic models for feature contracts.
- `test_features.py` — Tests for feature logic and temporal behavior.
- CLI command: `featureforge compute-features`.

The quality and manifest layers now provide the trust boundary around this next stage. Feature computation can consume validated, documented, and traceable input datasets instead of operating on anonymous Parquet files.

**Roadmap Alignment**

FeatureForge now proves end-to-end ownership of:

- Feature data and event-time batch computation.
- Offline/online feature consistency.
- Point-in-time correctness.
- Reproducible backfills.
- Quality gates and freshness monitoring.
- Observability, testing, CI, and documentation.
- Defensible architecture trade-offs.

Day 2 completes the foundation for trusted, versioned, point-in-time-correct features.

**Result**

Completed FeatureForge Day 2 by adding dataset-quality validation, explainable violation counters, generation-run manifests, CLI integration, and end-to-end auditability.

The pipeline now generates data, validates it, persists it, records its metadata, and exposes the complete result through a reproducible command-line workflow. With 52 tests passing and Ruff checks clean, FeatureForge is ready to move from trusted data generation into the first user-level feature-engineering pipeline.

---

## September 14, 2026

**FeatureForge | Day 1 — Deterministic Synthetic Data Foundation Completed ✓**

Today I built the first complete, reproducible data-generation foundation for FeatureForge.

The goal was not to create random demo data. The goal was to build a production-inspired synthetic-data system that models the problems a future feature platform must handle: data contracts, event time versus ingestion time, duplicate deliveries, late-arriving events, ML labels, typed offline storage, and a reproducible command-line workflow.

I started at approximately 09:00 and finished the implementation and documentation work around 18:25.

By the end of the day, FeatureForge could generate a complete synthetic dataset from YAML configuration with one command:

```
featureforge generate \
  --config configs/synthetic_data.yaml \
  --output data/generated
```

The command loads and validates configuration, generates deterministic data, injects controlled data-quality scenarios, creates observation labels, writes four Parquet tables, and prints an operational summary.

Example production-sized output:

```
users=500
content=250
events=10200
labels=1000

Duplicate events: 200
Late events: 306
```

**Architecture | Layered Synthetic-Data Pipeline**

I structured the implementation into clear layers instead of placing all logic inside one script:

```
config.py
    → YAML loading and configuration validation

models.py
    → Pydantic data contracts

synthetic_data.py
    → deterministic entity generation and event transformations

storage.py
    → Parquet persistence

cli.py
    → command-line orchestration
```

The complete data flow is now:

```
YAML configuration
        ↓
Pydantic config validation
        ↓
deterministic user generation
        ↓
deterministic content generation
        ↓
deterministic base-event generation
        ↓
duplicate-event injection
        ↓
late-event injection
        ↓
observation-label generation
        ↓
SyntheticDataset orchestration
        ↓
Parquet persistence
        ↓
featureforge generate CLI
```

This separation matters because generation, storage, and CLI concerns can now evolve independently. Future PySpark transformations, Feast feature definitions, historical retrieval, materialization, and online serving can use the generated Parquet datasets without changing the data-generation contract.

**Python | Executable Data Contracts with Pydantic**

I defined typed Pydantic models for the main datasets:

- `User`
- `Content`
- `Event`
- `ObservationLabel`
- `SyntheticDataset`
- `SyntheticDataConfig`

The models make important data assumptions executable instead of leaving them as comments or implicit conventions.

Examples of enforced rules:

- IDs must not be empty.
- Content duration must be positive.
- Watch duration cannot be negative.
- `label_window_end` must be after `observation_time`.
- `ingested_at` cannot be before `event_time`.
- An event marked as late must have `ingested_at > event_time`.
- Event rates must be between `0.0` and `1.0`.
- `end_time` must be after `start_time`.
- Late events require a positive `max_late_arrival_hours`.

One important configuration rule I added was:

```
late_event_rate > 0
    → max_late_arrival_hours must be > 0
```

This is a cross-field validation rule. It prevents an invalid configuration where late events are requested but no positive arrival delay is permitted.

The key learning was that validation belongs as early as possible in the system. A configuration contradiction should fail while the config is loaded, not later inside a generator after other work has already started.

**Synthetic Data | Deterministic Generation**

I implemented deterministic generation for users, content, and behavioral events.

The generator uses NumPy's `default_rng()` with a configured base seed. Each pipeline stage receives its own derived seed:

```
users        → seed
content      → seed + 1
base events  → seed + 2
duplicates   → seed + 3
late events  → seed + 4
labels       → seed + 5
```

This design keeps the entire dataset reproducible while isolating random streams between stages.

For the same configuration and seed, FeatureForge produces the same:

- Users.
- Content items.
- Base events.
- Duplicate deliveries.
- Late-event selection and delays.
- Observation labels.
- Parquet output structure.

This is important for debugging, regression tests, reproducible local development, backfills, and later feature-store workflows.

**Synthetic Data | Users, Content, and Base Events**

I implemented deterministic reference-data generation.

Users contain:

- Stable user IDs such as `user_000001`.
- Signup timestamps.
- Country.
- Plan tier.
- Acquisition channel.

Content items contain:

- Stable content IDs such as `content_000001`.
- Title.
- Genre.
- Release timestamp.
- Duration in seconds.

Generated events always reference known user IDs. Non-search events reference known content IDs.

I also implemented deterministic base-event generation with stable identifiers:

```
event_00000001
event_00000002
...
```

Supported event types are:

- `impression`
- `click`
- `play`
- `watch`
- `like`
- `search`

I explicitly modeled behavioral semantics:

```
search event
    → content_id=None

play or watch event
    → watch_seconds > 0

impression, click, like, or search event
    → watch_seconds == 0
```

For normal base events, the system correctly uses:

```
event_time == ingested_at
is_duplicate == false
is_late == false
```

This is a practical example of referential integrity outside a relational database: generated data must still satisfy relationships between entities.

**Data Infrastructure | Duplicate-Event Injection**

I added controlled duplicate-event injection.

A duplicate is modeled as an additional delivery rather than replacing the original event. It receives a new delivery ID and keeps the original behavioral payload:

```
original:
event_id=event_00000042
is_duplicate=false

duplicate:
event_id=event_00000042_duplicate_01
is_duplicate=true
```

The duplicate preserves:

- User ID.
- Content ID.
- Event type.
- Event time.
- Ingestion time.
- Session ID.
- Device type.
- Watch duration.

The injection function does not mutate the original event list. It returns a new list, which makes the transformation easier to reason about and test.

With the production configuration:

```
10000 base events
+  200 duplicate deliveries
--------------------------
10200 event deliveries
```

This creates a useful future test case for deduplication logic in feature transformations and data-quality checks.

**Data Infrastructure | Late-Event Injection**

I implemented late-event injection to distinguish user behavior time from arrival time.

FeatureForge now models two different clocks:

| Field | Meaning |
|---|---|
| `event_time` | When the user action actually occurred |
| `ingested_at` | When the platform received or processed the event |

For a late event, the behavioral event does not change. Only the arrival time changes:

```
event_time    = when the user acted
ingested_at   = event_time + deterministic positive delay
is_late       = true
```

A functional inspection produced:

```
event_id=event_00000006
event_type=search
is_duplicate=False
is_late=True
event_time=2026-01-31T14:32:47+00:00
ingested_at=2026-02-01T12:16:52+00:00
delay=21:44:05
```

This was a useful real example because the event crossed a calendar boundary: it occurred on January 31 but arrived on February 1.

The important lesson is that grouping or calculating features by ingestion time alone can be incorrect. For behavioral and historical feature logic, event time and ingestion time have different responsibilities.

With the current configuration:

```
10200 event deliveries
× 3% late_event_rate
---------------------
306 late events
```

Late-event delays remain strictly positive and bounded by the configured maximum arrival delay.

**ML Data Foundations | Observation Labels**

I implemented observation labels for future user activity.

Each label answers:

> Did this user have at least one event during the configured future label window?

The label rule is:

```
observation_time < event_time <= label_window_end
```

The label window is calculated as:

```
label_window_end = observation_time + label_horizon_days
```

Labels deliberately use `event_time`, not `ingested_at`, because the training target should represent real user behavior rather than pipeline arrival time.

A functional inspection verified both positive and negative labels:

```
label_00000001
user_id=user_000003
matching_events=2
is_active_next_7d=True
```

```
label_00000002
user_id=user_000003
matching_events=0
is_active_next_7d=False
```

This matters because FeatureForge now has both sides of a future training dataset:

```
features at observation_time
        ↓
future activity label
```

The feature layer has not been implemented yet, but the label contract and temporal boundaries are already present.

**Software Design | Dataset Orchestration**

I added a single orchestration function:

```
generate_synthetic_dataset(config)
```

It combines the independent generation stages and returns a typed `SyntheticDataset` containing:

- Users.
- Content.
- Events.
- Labels.

This creates a clean boundary:

```
generator internals
        ↓
SyntheticDataset
        ↓
storage or future feature transformations
```

The storage layer does not need to know how events were generated, and the CLI does not need to know how data is written. This separation will make later PySpark and Feast integration easier.

**Storage | Parquet Persistence and Read-Back Validation**

I created `storage.py` and implemented Parquet persistence for the complete dataset.

FeatureForge now writes:

```
data/generated/
├── users.parquet
├── content.parquet
├── events.parquet
└── labels.parquet
```

I used:

```
Pydantic model
    → model_dump()
    → Pandas DataFrame
    → Parquet
```

The read-back check confirmed that important types survive persistence:

```
event_time      datetime64[ns, UTC]
ingested_at     datetime64[ns, UTC]
watch_seconds   int64
is_duplicate    bool
is_late         bool
```

The Event Parquet output correctly preserved:

```
duplicates=200
late_events=306
```

This was important because a data pipeline must preserve the expected schema and semantic columns after reading data back, not merely succeed at writing a file.

**CLI | Reproducible End-to-End Dataset Generation**

I implemented the FeatureForge CLI using Python's standard-library `argparse` and Rich for terminal output.

The CLI entry point is registered through `pyproject.toml`:

```
[project.scripts]
featureforge = "featureforge.cli:main"
```

The command is:

```
featureforge generate \
  --config configs/synthetic_data.yaml \
  --output data/generated
```

A successful production-sized run printed:

```
FeatureForge dataset generated

users      500  data/generated/users.parquet
content    250  data/generated/content.parquet
events   10200  data/generated/events.parquet
labels    1000  data/generated/labels.parquet

Duplicate events: 200
Late events: 306
```

This completed the first usable developer workflow for the repository: instead of long temporary `python -c` scripts, anyone can reproduce the dataset with one documented command.

**Testing | 41 Tests Passed**

I expanded the project test suite to 41 passing tests.

```
41 passed in 1.13s
```

The suite now covers:

- Configuration loading and invalid-config rejection.
- Cross-field late-event validation.
- Event-time and ingestion-time validation.
- Observation-window validation.
- Deterministic users, content, and base events.
- Event referential integrity and watch-duration semantics.
- Duplicate counts, determinism, payload preservation, and input immutability.
- Late-event counts, determinism, delay boundaries, payload preservation, and input immutability.
- Observation-label determinism, time windows, and correctness against matching events.
- Complete dataset orchestration.
- Parquet file creation, row-count read-back, and schema preservation.
- CLI argument parsing.
- CLI integration from YAML configuration to Parquet output.

I also used Ruff throughout the day for formatting, import sorting, and linting:

```
ruff format src tests
ruff check src tests
pytest -v
```

The practical lesson was that formatting, linting, unit tests, integration tests, and manual functional inspection each detect different classes of problems. Passing unit tests alone is not the same as proving that the CLI, filesystem output, and persisted Parquet data work together.

**Debugging | Configuration Contracts and Shell Quoting**

I encountered and resolved two useful issues.

First, a manual inspection command failed because the required config field `late_event_rate` was missing. I initially questioned whether the config model contained conflicting late-event names, but repository-wide search verified that the project consistently uses only:

```
late_event_rate
max_late_arrival_hours
```

The issue was in the temporary inspection command, not in the project contract.

This reinforced an important debugging habit:

```
Do not change production code based on an assumption.
Search the repository and verify the actual contract first.
```

Second, a Parquet read-back inspection failed because escaped quotes inside a shell-quoted Python command caused a syntax error.

I corrected the command by storing DataFrame values before interpolating them into f-strings:

```
duplicate_count = events["is_duplicate"].sum()
late_event_count = events["is_late"].sum()
```

This was a good reminder that shell quoting and Python quoting are separate layers of syntax and should be kept simple.

**Git and GitHub | Small, Focused, Verified Commits**

I continued using small, focused commits rather than one large Day 1 commit.

Today’s FeatureForge implementation history includes:

```
78e040b feat: add synthetic data contracts and configuration
6dc5e75 feat: add deterministic synthetic user and content generator
43e71ac feat: add deterministic base event generation
5c49c98 feat: add deterministic duplicate event injection
8d89079 feat: add deterministic late event injection
dae9295 feat: add deterministic observation label generation
81ba83f feat: add synthetic dataset orchestration
e91d967 feat: add parquet dataset persistence
8b493cd feat: add dataset generation CLI
```

Each functional step was tested, inspected, committed, and pushed separately.

At the end of the implementation phase, Git confirmed:

```
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

I also updated the repository documentation:

- `README.md`
- `ARCHITECTURE.md`
- `CONTRIBUTING.md`

The documentation now reflects the actual implemented system instead of only the future architecture. It explains setup, CLI usage, Parquet outputs, duplicate and late-event semantics, temporal correctness, testing, and future FeatureForge stages.

**What I Understood Today**

- Synthetic data becomes infrastructure work when it is deterministic, validated, realistic enough to model failure modes, and reproducible through an interface.
- `event_time` and `ingested_at` are fundamentally different timestamps with different uses.
- Late data is not simply bad data; it is a normal distributed-systems condition that must be modeled and handled explicitly.
- Duplicate delivery and late arrival are independent dimensions. A delivery can be normal, duplicated, late, or both duplicated and late.
- Cross-field configuration validation prevents impossible system states before data generation begins.
- Labels must use a clearly defined future window and event-time semantics to avoid ambiguity and later leakage.
- A successful Parquet write is not enough; read-back schema validation is necessary.
- Pure-ish transformations that return new collections and do not mutate input are easier to test, reason about, and compose.
- Unit tests, integration tests, linting, formatting, manual inspection, and clean Git commits all contribute different kinds of reliability.
- A CLI turns internal modules into a reproducible developer workflow.
- A data foundation is only trustworthy when its semantics are explicit enough for future feature computation and historical retrieval to depend on it.

**Why This Matters for the L5 Data / Feature Infrastructure Path**

Today’s work was not yet Feast, Spark, AWS, or real online feature serving. Those components come later.

However, this is the foundation those components require:

```
trusted inputs
        ↓
explicit data contracts
        ↓
reproducible event history
        ↓
time-aware labels
        ↓
typed offline datasets
        ↓
future point-in-time feature computation
        ↓
future Feast historical retrieval and materialization
        ↓
future online feature serving
```

A feature store cannot be trustworthy if its input data is ambiguous, non-deterministic, temporally incorrect, or difficult to reproduce.

FeatureForge now has a credible Day 1 data foundation: it produces a production-inspired event dataset with known data-quality scenarios and ML-oriented labels, backed by 41 tests and a reproducible CLI workflow.

**Next Steps**

- Finish the Day 1 documentation commit and confirm the repository is clean.
- Add dataset metadata or a generation manifest so each run records configuration, seed, counts, timestamps, and output paths.
- Add initial data-quality checks over generated Parquet datasets.
- Begin PySpark transformation foundations for event-time-aware feature computation.
- Implement point-in-time-safe feature calculations using the observation-label table.
- Add Feast entities, data sources, and the first user-engagement feature view.
- Later materialize features into Redis and compare offline versus online values.

**Result**

Completed Day 1 with a deterministic, tested, documented, CLI-driven synthetic-data pipeline that creates user, content, event, duplicate, late-event, and observation-label datasets as Parquet artifacts.

The first real FeatureForge building block is now in place: a reproducible event history with explicit temporal semantics and controlled data-quality scenarios that future PySpark, Feast, Redis, and AWS components can safely build upon.

---

## September 13, 2026

**FeatureForge | Final Day Before Project 1 Execution Begins**

Today marks the last day before real implementation starts on FeatureForge — Project 1 of my Data & Feature Infrastructure / ML Platform roadmap. No new code was written today. Instead, this was a deliberate day of validation, reflection, and mental alignment before Day 1 begins tomorrow.

**Where Things Stand**

- The Day 0 foundation is complete: reproducible Python environment, package structure, linting, tests, Docker-based local Redis online store, documentation, MIT license, and a public GitHub repository.
- The theory behind the project is solid: offline/online feature separation, point-in-time-correct historical retrieval, backfills, event-time vs. processing-time semantics, and data-quality/freshness validation.
- The plan is fully mapped: a deterministic synthetic event generator first, followed by batch feature computation, Feast integration, materialization into Redis, data-quality checks, and eventually the AWS production profile.
- Ran a full pre-flight validation to confirm the environment is ready:
  - `git status`
  - `make validate`
  - `make lint`
  - `make test`
  - `make docker-config`
  - Redis connectivity check via `redis-cli ping`

**What I Clarified Today**

FeatureForge sits at the start of a larger architecture story:

- **Project 1 — FeatureForge:** Reliable batch/offline and online feature infrastructure.
- **Project 2 — Streaming Pipeline:** Real-time event processing built on top of the feature foundation.
- **Project 3 — End-to-End ML Workflow:** Training, experiment tracking, deployment, and production ML workflows built on the earlier infrastructure.

This makes FeatureForge more than an isolated portfolio project. It establishes the feature-platform foundation that the later projects will extend.

**What I Understood**

- Reflection and validation days are still productive days when they result in a system that is fully understood and ready to build on — velocity without ownership is not real progress.
- The foundation stage of a project matters because it removes friction later: reproducibility, testing, and documentation set up now will make Day 1 onward faster and more reliable.
- Having both the theory and a validated, working local environment in place before writing feature logic reduces the risk of building on assumptions that do not actually hold.
- A pre-flight validation is an engineering checkpoint, not administrative overhead. It confirms that the repository, tooling, tests, configuration, and local infrastructure work together before new behavior is introduced.
- Project sequencing matters: a reliable feature foundation makes streaming and end-to-end ML workflows easier to reason about because later systems can build on explicit contracts instead of recreating the same infrastructure concerns.

**Where This Leaves Me**

The theory sits. The plan stands. The foundation is built and verified. What remains now is execution — and that begins tomorrow with Day 1: a deterministic synthetic behavioral-data generator producing users, content, timestamped events, duplicates, late-arriving events, and observation labels.

**Next Step**

- **Day 1:** Build the deterministic synthetic event generator for FeatureForge — the first real building block of Project 1.

**Result**

Completed the final pre-flight day before FeatureForge implementation begins. No new code was written, but the existing foundation was validated end to end and the role of FeatureForge within the larger three-project roadmap was clarified. The environment is ready, the scope is understood, and Day 1 can begin with implementation rather than setup or uncertainty.

---

## September 12, 2026

**FeatureForge | Planning & Rest Day — No New Code, Deliberate Pause**

Today and tomorrow are intentionally private days with no new FeatureForge feature work. Day 1 of the project — a deterministic synthetic behavioral-data generator with users, content, timestamped events, duplicates, late-arriving events, and observation labels — starts on Monday instead.

Rather than forcing artificial daily progress, I used today to make small, non-structural refinements to yesterday's Day 0 work: minor documentation wording, clarity fixes, and small corrections across `README.md`, `ARCHITECTURE.md`, and `CONTRIBUTING.md`. None of these changes were committed today. They will be bundled into a single, clearly labeled documentation commit on Monday, separate from the first real Day 1 feature commit.

**Light Stack Refresh (no code written)**

- Reviewed `numpy.random.default_rng()` and seeding strategies for reproducible synthetic data generation.
- Refreshed event-time vs. processing-time distinctions in `pandas.Timestamp` and timezone handling.
- Reviewed Pydantic model basics for validating structured event and user records.
- Refreshed Parquet fundamentals: how PyArrow and Pandas write Parquet, and how date-based partitioning works.

**What I Understood**

- A deliberate pause with small, honest cleanup is more valuable than an artificial commit just to keep a daily streak.
- Separating a small documentation commit from the first feature commit keeps Git history readable and honest, rather than mixing unrelated changes into one large commit.
- Reviewing reproducibility patterns like RNG seeding, event-time semantics, and Parquet partitioning now means Day 1 can start directly with implementation instead of re-learning fundamentals mid-task.

**Next Step**

- **Monday:** Commit the small Day 0 documentation refinements first, then start Day 1 — build the deterministic synthetic event generator for FeatureForge.

**Result**

Took a deliberate planning and rest day with no new feature code, using the time for light documentation refinement and a targeted stack refresh on reproducibility patterns, event-time semantics, and Parquet fundamentals. This keeps Git history clean and sets up Day 1 to begin directly with implementation on Monday, rather than mixing cleanup with the first real feature commit.

---

## September 11, 2026

**FeatureForge | Day 0 — Public Feature Platform Foundation**

Today I established and published the Day 0 foundation for `FeatureForge`, a production-inspired feature platform for reproducible offline training data and low-latency online ML feature serving.

**Project: [FeatureForge](https://github.com/oster-dev/featureforge)**

The goal was deliberately not to build feature logic yet. Instead, I created the engineering baseline required to build the system reliably over the coming weeks: a reproducible Python environment, package structure, quality checks, local online-store infrastructure, documentation, Git hygiene, and a public GitHub repository.

**Project Foundation**

- Created a production-oriented repository structure with `src/`, `tests/`, `docs/`, `data/`, `feature_repo/`, and `.github/`.
- Configured the project through `pyproject.toml` and installed the package in editable development mode with `pip install -e ".[dev]"`.
- Created the `featureforge` Python package under `src/featureforge/`.
- Added a minimal package smoke test under `tests/unit/test_package.py`.
- Added a `Makefile` so the most important development commands are repeatable instead of relying on undocumented manual steps.

**Quality and Reproducibility**

- Configured Ruff for linting and formatting checks.
- Configured pytest for automated tests.
- Verified the initial project baseline with:
  - `make validate`
  - `make lint`
  - `make test`
  - `make docker-config`
- Confirmed that the package imports successfully and that the first unit test passes.
- Used `.gitignore` to keep local and generated artifacts out of version control, including `.venv/`, `__pycache__/`, `.pytest_cache/`, `.ruff_cache/`, and `*.egg-info/`.

**Local Online Feature Store**

- Added Docker Compose configuration for a local Redis service.
- Started Redis through the project Makefile with `make docker-up`.
- Verified service connectivity using `docker exec featureforge-redis redis-cli ping`.
- Confirmed the expected `PONG` response, proving that the local online-store foundation is reachable.

**Documentation and Project Boundaries**

- Created a `README.md` with the project goal, architecture stack, local setup, validation commands, and Redis workflow.
- Added `ARCHITECTURE.md` to document the intended offline/online feature architecture and V1 boundaries.
- Added `CONTRIBUTING.md` to establish a consistent local development and contribution workflow.
- Added an MIT `LICENSE`.
- Defined the V1 scope clearly:
  - Event-time-aware batch features.
  - Offline/online separation.
  - Point-in-time-correct retrieval.
  - Reproducible backfills.
  - Online materialization.
  - Data-quality validation.
  - Freshness monitoring.
  - Automated testing.
  - Continuous integration.
  - Operations documentation.
- Explicitly excluded Kafka, Flink, Kubernetes, and complex model training from V1 to keep the project focused on the core feature-platform problem.

**Git and GitHub**

- Initialized the local repository with `git init` and standardized the primary branch as `main`.
- Configured my Git author identity with my GitHub email address before publishing.
- Created a clean initial commit:

  ```text
  chore: establish featureforge day zero foundation
  ```

- Connected the local repository to GitHub through `origin`.
- Pushed the `main` branch successfully and confirmed that it tracks `origin/main`.
- Verified the final local state with `git status`: working tree clean and branch up to date with GitHub.
- Published the project at [github.com/oster-dev/featureforge](https://github.com/oster-dev/featureforge).

**What I Understood**

- A production-minded data or ML platform project begins with reproducibility, testability, documentation, and operational tooling — not with a large amount of business logic.
- `pyproject.toml`, editable installs, a `src/` layout, unit tests, and a Makefile make local development repeatable and reduce hidden environment assumptions.
- A `.gitignore` is a reliability and security boundary: it prevents local environments, caches, generated artifacts, and potentially sensitive files from leaking into a public repository.
- Docker Compose makes local infrastructure dependencies explicit and reproducible; validating Redis with `PONG` is a small but meaningful end-to-end infrastructure check.
- Git and GitHub are not just file backup tools: clean commits, correct author identity, branch tracking, readable documentation, and a public repository are part of the engineering artifact itself.
- Limiting V1 scope is an engineering decision. A focused, working offline/online feature foundation is more valuable than an oversized project that claims Kafka, Flink, Spark, Feast, and Kubernetes before those pieces operate together.
- Day 0 infrastructure work is valuable because it establishes the feedback loop that makes future implementation safe: change code, run validation, detect regressions, and document the result.

**Next Step**

- **Day 1:** Build a deterministic synthetic behavioral-data generator with users, content, timestamped events, duplicates, late-arriving events, and observation labels.

**Result**

Established and published the complete Day 0 foundation for `FeatureForge`. The repository now has a reproducible Python environment, production-oriented package structure, automated quality checks, local Redis infrastructure, architecture and contribution documentation, Git hygiene, and a clean public GitHub baseline.

The project is ready to move from engineering foundation into its first real data-platform capability: deterministic synthetic behavioral data generation.

---

## September 10, 2026

**Data & Feature Infrastructure Roadmap | Post-Certification Reset — Defining Project 1: FeatureForge**

With SAA-C03 passed, today was about turning certification momentum into concrete engineering direction. This was a planning and architecture day rather than a hands-on coding day: reviewing the full 8-month L5 roadmap, quantifying the remaining Month 5/6 scope, and designing the exact project that will serve as the primary technical proof for Data & Feature Infrastructure / ML Platform work.

**What I Did**

- Reviewed the complete roadmap to Netflix L5 (Data & Feature Infrastructure / ML Platform) and confirmed that SAA-C03 closes out the certification portion of Month 5/6, with Project 1, MLflow, Metaflow, an open-source PR, and System Design practice still open.
- Ran a realistic time estimate for the remaining Month 5/6 workload: roughly 104 hours across project build, MLflow/Metaflow learning, the open-source contribution, and System Design practice — translating to an estimated 4–6 weeks depending on open-source review latency and normal debugging overhead.
- Assessed my current skill readiness against the project requirements: existing PySpark ETL experience, Scala reading fluency, Docker/Airflow setup experience, SQL Advanced, and the newly certified AWS architecture knowledge all directly support the next build phase.
- Defined and fully scoped **Project 1: FeatureForge** — a production-inspired feature platform for real-time personalization, replacing a vague "mini feature store" concept with a precisely bounded, interview-defensible system.
- Designed the complete six-phase build roadmap, repository structure, feature contracts, AWS production profile, and a four-week execution schedule at the standard 4h/day cadence.

**Project 1: FeatureForge**

**Core proof statement:**

> FeatureForge provides trusted, versioned, point-in-time-correct features for both offline model training and low-latency online inference.

**Stack:** Python, PySpark, Amazon S3 + Parquet (offline store), Feast (feature definitions, historical retrieval, materialization), Redis via Docker Compose (local online store), DynamoDB (documented AWS production profile), pytest, GitHub Actions, and a Makefile-driven developer experience.

**Explicit V1 boundaries:** No Kafka/Flink (reserved for the Month 7 Streaming Pipeline project), no Kubernetes, no Terraform-heavy infrastructure, no complex ML model as the centerpiece, and no cloud deployment before the local vertical slice is fully correct and tested.

**The Six Build Phases**

1. **Product framing and engineering foundation** — Repository, architecture documentation, and first ADR.
2. **Reproducible data generation and batch feature computation** — PySpark transformations with partitioned Parquet output.
3. **Feast integration and temporal correctness** — Point-in-time-correct historical retrieval protected by explicit future-leakage tests.
4. **Online serving** — Redis materialization, incremental updates, and a small ranking demo.
5. **Platform reliability** — Data-quality gates, feature-freshness SLOs, run manifests, failure simulations, and runbooks.
6. **AWS production profile and public release** — S3, IAM least privilege, a DynamoDB online-store alternative, portfolio release, technical article, and a genuine Feast/MLflow open-source contribution.

**Why This Matters**

The certification proved architectural knowledge; FeatureForge is designed to prove infrastructure ownership — the actual day-to-day work of a Data & Feature Infrastructure / ML Platform engineer. The scope was deliberately built to avoid two failure modes: building a shallow demo that only shows "Feast works," or overbuilding with every tool in the ecosystem at once and shipping nothing coherent.

Every phase maps to a real platform concern:

- Temporal correctness.
- Offline/online feature parity.
- Reproducible data processing.
- Reliability under failure.
- Feature freshness and operational SLOs.
- Least-privilege access.
- Clear operational documentation.
- Interview-defensible architecture decisions.

> **What I understood**
> - Passing SAA-C03 closes the certification milestone, but the next level of credibility requires demonstrating infrastructure ownership through a complete, production-inspired system.
> - A strong portfolio project needs a precise proof statement and explicit boundaries; otherwise, adding more tools can produce a broad but shallow demo.
> - Feature engineering infrastructure is not only about computing features. It must guarantee temporal correctness, prevent future leakage, maintain offline/online parity, support low-latency serving, and make failures observable and recoverable.
> - Building the local vertical slice before cloud deployment reduces complexity and makes correctness testable before introducing AWS infrastructure concerns.
> - A documented AWS production profile can demonstrate architectural judgment without forcing the first version of the project into premature cloud infrastructure work.

**Next Steps**

- **Day 1:** Repository setup, initial architecture documentation, first ADR, and baseline CI scaffolding.
- **Week 1 goal:** Raw synthetic data → PySpark transformations → partitioned Parquet → Feast historical retrieval, working end to end locally.
- **Following weeks:** Add future-leakage tests, online Redis serving, reliability controls, AWS production documentation, a technical article, and an open-source contribution.

The full four-week execution plan is now documented, moving from local vertical slice to correctness testing, reliability engineering, AWS production profiling, and finally a public release with an article and open-source PR.

**Result**

Completed the post-certification reset and fully defined **FeatureForge** as the primary technical proof project for the Data & Feature Infrastructure / ML Platform roadmap. The project now has a clear product statement, bounded V1 scope, concrete technology choices, six build phases, an AWS production profile, repository structure, feature contracts, and a four-week execution schedule.

---

## September 9, 2026

**SAA-C03 Certification | Day 41 · PASSED — AWS Certified Solutions Architect – Associate**

After 41 days of structured preparation, it's official: **AWS Certified Solutions Architect – Associate**, confirmed via a Credly badge issued by Amazon Web Services Training and Certification. The exam was completed in just 59 minutes against a 130-minute allowance, with a strong feeling walking out of the testing session.

**The Path to Certification**

This result is the outcome of a deliberately data-driven, iterative study process rather than a single cram session:

| Milestone | Date | Result |
|---|---|---:|
| Four-domain cheat sheet cycle completed | Aug 30 | Domain 1–4 quizzes: 73–100% |
| First full Tutorials Dojo mock exam | Aug 31 | 58% (38/65) |
| All 27 incorrect questions deep reviewed | Sep 1 | Complete |
| All 45 bookmarked questions deep reviewed | Sep 2 | Complete |
| Two full cheat sheet passes | Sep 3 | Cold read + active recall |
| Full four-domain quiz sweep | Sep 4 | 75/80 · 93.75% |
| Multiple-choice weak spot identified | Sep 5–6 | 42% surfaced, targeted directly |
| Multiple-choice questions deep reviewed; exam booked | Sep 7 | Booked for Sep 9, 11:30 Berlin |
| Final 40-question mixed quiz | Sep 8 | 37/40 · 92.5% |
| **Exam taken and passed** | **Sep 9** | **59 minutes, strong result** |

**What Made This Work**

The trajectory from a **58% first mock exam** to a passed certification nine days later reflects the strength of the underlying study system: cold reading followed immediately by active recall, systematic deep-review of every incorrect answer rather than just memorizing the correct one, targeted isolation of specific weak spots (the multiple-choice question format, and recurring mix-ups like Pilot Light vs. Warm Standby, sticky sessions vs. externalized session state, and S3 Object Lock Compliance vs. Governance mode), and disciplined repetition until those exact patterns stopped reappearing. Even the night before the exam, one last point of uncertainty around S3 Object Lock was resolved and confirmed — that attention to detail through the very end paid off.

**Relevance to the L5 Roadmap**

This certification is a concrete, externally validated milestone within the **Data & Feature Infrastructure ML Platform Engineer L5 roadmap**. The SAA-C03 knowledge base — secure, resilient, high-performing, and cost-optimized AWS architecture design — directly informs infrastructure decisions for ML platforms: storage selection (S3, EFS, FSx for Lustre), compute scaling patterns, and cost governance for data-intensive workloads.

**Next up:** back to the roadmap, building on this foundation.

> **What I understood**
> - Certification is the outcome of an iterative, evidence-based loop, not a single study session: mock exam → deep review of every miss → bookmark consolidation → cheat-sheet passes → format-specific gap closure → final validation quiz → exam.
> - The jump from 58% to a pass in nine days confirms that systematically reviewing *why* wrong answers were wrong, rather than memorizing correct letters, is what actually closes knowledge gaps for good.
> - Isolating and repeatedly testing specific recurring mix-ups (Pilot Light vs. Warm Standby, sticky sessions vs. externalized state, S3 Object Lock modes) until they stopped reappearing was more effective than generic repeated review.
> - This certification is a tangible checkpoint in the broader L5 roadmap, translating directly into infrastructure decision-making for ML platform storage, compute scaling, and cost governance.

**Result**

Passed the AWS Certified Solutions Architect – Associate exam on September 9, 2026, completing it in 59 minutes. This closes a 41-day structured preparation arc that started at 58% on the first mock exam and ended with a certification that now serves as a concrete milestone within the Data & Feature Infrastructure ML Platform Engineer L5 roadmap.

---

## September 8, 2026

**SAA-C03 Exam Prep | Day 40 · Final Day Before the Exam — 40-Question Mixed Quiz at 92.5%**

Today was my last full study day before the SAA-C03 exam tomorrow. I took a custom 40-question mixed quiz spanning all four domains, weighted proportionally to their actual exam weightings (12 questions Domain 1, 10 Domain 2, 10 Domain 3, 8 Domain 4), designed to simulate the real domain balance one final time before test day.

**Result**

**37/40 correct — 92.5%**, comfortably above the 720/1000 (~72%) passing threshold.

| Domain | Questions | Weighting basis |
|---|---:|---|
| Domain 1 — Secure Architectures | 12 | 30% of exam |
| Domain 2 — Resilient Architectures | 10 | 26% of exam |
| Domain 3 — High-Performing Architectures | 10 | 24% of exam |
| Domain 4 — Cost-Optimized Architectures | 8 | 20% of exam |

**The Three Misses**

- **KMS direct-encryption limit:** Mixed up the 4 KB KMS limit with the 400 KB DynamoDB max item size — a numeric-anchor mix-up rather than a conceptual gap.
- **Pilot Light vs. Warm Standby:** Selected Warm Standby for a scenario describing Pilot Light (core services running continuously, full capacity scaled up only during a disaster).
- **Sticky Sessions vs. externalized session state:** Chose sticky sessions for a scenario requiring horizontal scalability and fault tolerance, where session state needs to live in ElastiCache for Redis instead.

**The Important Pattern**

Two of the three mistakes today were **exact repeats** of errors from Friday's Domain 2 quiz: Pilot Light vs. Warm Standby, and Sticky Sessions vs. externalized state. Everything else in Domain 2 was correct both times. This isolates the very last remaining soft spot with precision — not a domain-wide weakness, but two specific, well-defined concept pairs that hadn't fully locked in yet, surfacing consistently under quiz conditions across four days.

Two final memory anchors going into tomorrow:

> **Pilot Light** = only the core runs continuously; full capacity scales up during a disaster. **Warm Standby** = a smaller but fully functional copy runs continuously, all the time.

> **Sticky sessions are never the right answer** for scalability or fault-tolerance questions — session state belongs in ElastiCache or DynamoDB.

**Where This Leaves Things**

This caps a remarkable six-week arc: a 58% first mock exam on August 31, a full four-domain quiz sweep averaging 93.75% on September 4, a multiple-choice weak spot surfaced and addressed on September 6–7, the exam booked for September 9 at 11:30 Berlin time, and now a final 92.5% mixed-domain check the day before.

The prep is complete. Tonight calls for rest rather than more review — the two repeated errors are now explicitly flagged and easy to recall under pressure if either concept appears tomorrow, and everything else across all four domains has consistently landed at 90%+ over the past four days.

> **What I understood**
> - A final 92.5% mixed-domain quiz, weighted to the real exam's domain distribution, is the strongest possible confidence signal going into tomorrow — especially after the 58% starting point just nine days earlier.
> - Two of the three misses today were exact repeats from Friday's Domain 2 quiz, which isolates the last soft spot to two specific concept pairs (Pilot Light vs. Warm Standby, Sticky Sessions vs. externalized state) rather than any broad gap.
> - Explicitly phrased memory anchors — "Pilot Light = core only, Warm Standby = smaller but fully functional" and "Sticky sessions are never the answer for scalability" — are the kind of crisp rules that stick under exam pressure.
> - The right move tonight is rest, not more cramming: the knowledge base is stable, the remaining edge cases are now clearly flagged, and the trajectory from 58% to 92.5% over six weeks shows the work is done.

**Result**

Finished the final study day with a 92.5% mixed-domain quiz (37/40), weighted to the real exam's domain balance. The three misses isolate to one numeric-anchor mix-up and two repeated Domain 2 concept pairs that are now explicitly flagged with simple memory rules. With the exam booked for tomorrow at 11:30 Berlin time and six weeks of structured prep complete, tonight is for rest, not review.

---

## September 7, 2026

**SAA-C03 Exam Prep | Day 39 · Multiple-Choice Deep Review Complete — Exam Booked for September 9!**

Huge milestone today: after deep reviewing yesterday's multiple-choice questions, i booked the SAA-C03 exam for **Wednesday, September 9, 2026 at 11:30 Berlin time**. This closes the "book within the next few days" plan from Friday's four-domain quiz sweep, and turns weeks of structured preparation into a concrete, two-days-away commitment.

**What I Did Today**

- Deep reviewed all of yesterday's multiple-choice (select-two/select-three) questions, which had scored only 42% (36 questions) — the weakest result of the entire preparation cycle.
- For each question, went back through every individual answer option rather than just the overall combination, applying the "treat each choice as its own true/false statement" method identified as the fix yesterday.
- Reconfirmed the underlying AWS behavior distinctions behind each miss, rather than memorizing the specific question wording, since the real exam will phrase things differently.
- **Booked the exam:** September 9, 2026, 11:30 Berlin time.

**Why This Sequencing Makes Sense**

Tackling the multiple-choice weak spot the day immediately before booking, rather than after, was the right call. It means the exam date wasn't set on hope — it was set right after directly confronting the one structural gap that showed up clearly in the data (42% on a dedicated multiple-choice session, against 90–100% on single-choice domain quizzes the day before). Booking now, with that specific gap addressed, is a much stronger decision point than booking a week ago would have been.

**Where Things Stand, Two Days Out**

| Preparation stage | Status |
|---|---|
| Full four-domain quiz sweep (20 Q each) | 93.75% average, all domains ≥90% |
| Tutorials Dojo mock exam, all 27 misses reviewed | Complete |
| All 45 bookmarked questions reviewed | Complete |
| Two full cheat-sheet passes (cold + active recall) | Complete |
| Multiple-choice weak spot identified and reviewed | Complete (today) |
| **Exam booked** | **Sep 9, 2026, 11:30 Berlin** |

> **What I understood**
> - Closing the multiple-choice gap immediately before booking, rather than booking speculatively, turns the exam date into a data-backed decision rather than a hopeful guess.
> - The fix from yesterday's diagnosis — evaluating each option as its own true/false statement instead of pattern-matching a whole combination — is the method actually applied today across all the missed multiple-choice questions.
> - Reconfirming the underlying AWS behavior distinction behind each miss, rather than the specific question wording, is what will transfer to the real exam's differently-phrased scenarios.
> - The full arc from a 58% mock exam on August 31 to a booked exam nine days later reflects a structured, evidence-based preparation cycle: domain review, mock exam analysis, bookmark consolidation, cheat-sheet passes, and format-specific gap closure, each stage validated before moving to the next.

**Result**

Completed a full deep review of yesterday's weakest-performing multiple-choice questions, applying the option-by-option true/false method to close the last identified gap. With that structural weak spot addressed and every other preparation stage already complete, the SAA-C03 exam is now booked for September 9, 2026 at 11:30 Berlin time.

---

## September 6, 2026

**SAA-C03 Exam Prep | Day 38 · Multiple-Choice Question Sweep — A Clear Weak Spot Surfaces**

Today I went through the Tutorials Dojo catalog and marked/answered all multiple-choice (select-two/select-three) questions I had previously struggled with. The result confirms what yesterday's plan anticipated: this question format is a genuine, isolated weak point rather than a minor inconvenience.

**Today's Numbers**

Today's session: **36 questions answered, 42% correct**. That's a sharp drop compared to the 90–100% domain-quiz results from Friday, and it lines up exactly with the hypothesis from yesterday — the issue isn't AWS knowledge, it's the multiple-choice format itself.

**Why This Matters**

Memorizing these specific 36 questions won't transfer directly to the real SAA-C03 exam, since the actual exam questions will be worded differently. But the underlying skill absolutely does transfer: multiple-choice questions require evaluating **each option independently** as true or false, rather than pattern-matching toward one "best" answer the way single-choice questions work. A single misjudged option — one correctly identified as wrong but for the wrong reason, or one incorrectly accepted — turns an otherwise strong answer into a miss.

This is a structurally different skill from what the last week of domain quizzes tested. Those were almost entirely single-answer format, which is why Domain 1–4 scores looked strong (90–100%) while this specific format is exposing a real gap. It's a good thing this surfaced now, with time to address it before booking, rather than during the actual exam.

**What This Confirms From Yesterday's Diagnosis**

Yesterday's plan was to isolate multiple-choice questions as their own category and deep review them individually — checking why each *individual* option is correct or incorrect, not just the final combination. Today's 42% result validates that this was the right call. The gap is real, measurable, and specific enough to close with focused practice rather than broad review.

**Recommended Focus Going Forward**

1. **Treat every option as its own true/false question.** Before comparing combinations, decide independently whether each of the 4–6 choices is correct.
2. **Watch for partial-credit traps.** A combination with one correct and one plausible-but-wrong answer is the most common way these questions get missed.
3. **Extract the underlying rule, not the answer set.** Since exact questions won't reappear, the value is in the AWS behavior distinctions being tested (e.g., which VPC facts are universally true vs. situational, or which scaling actions are valid vs. superficially reasonable).
4. **Re-test with a fresh batch** in a day or two to see whether this same review method produces the same kind of improvement seen in the single-choice domain quizzes (73% → 90%+ in under a week).

Given the strength everywhere else — the 93.75% four-domain average, the deep review of 27 mock exam misses, and the full 45-bookmark sweep — this multiple-choice gap is a well-defined, closeable problem rather than a sign of underlying weakness. It's a reasonable reason to spend one more focused day here before locking in the exam date, without derailing the "book within the next few days" plan.

> **What I understood**
> - A 42% score on 36 select-two/select-three questions, against a backdrop of 90–100% domain-quiz results days earlier, isolates a format-specific gap rather than a knowledge regression.
> - Multiple-choice questions demand independent true/false judgment on every option; a single misjudged option — wrong reasoning or wrongly accepted — turns a strong answer into a miss, which single-answer pattern matching never trains for.
> - The 30-day trend (climbing from low 60s to a 90%+ plateau) shows the underlying knowledge base is solid; today's dip is concentrated specifically in question format, not general regression.
> - The fix generalizes: extracting the AWS behavior rule behind each option, not memorizing the specific question, is what will transfer to the real exam's differently-worded scenarios.

**Result**

Confirmed a specific, closeable weak spot: select-two/select-three questions scored 42% (36 questions) versus 90–100% on single-answer domain quizzes just one day earlier. This validates yesterday's diagnosis and sets up one more focused day of option-by-option review before locking in the exam date.

---

## September 5, 2026

**SAA-C03 Exam Prep | Day 37 · 50 Difficult Questions Deep Reviewed — Targeting Multiple-Choice Gaps**

Today I deep reviewed **50 questions** from the Tutorials Dojo question catalog. Most were questions I had already seen before, but specifically ones I had previously struggled with, rather than a random or fresh sample. This continues the pattern from the last two days: consolidating known weak points rather than only accumulating new material.

**What I Did**

- Went through 50 previously-seen Tutorials Dojo questions that had proven difficult in earlier passes.
- For each one, re-confirmed the decisive requirement in the scenario and re-derived why the correct answer satisfies it better than the distractors, rather than just recognizing the right letter from memory.
- Identified that the recurring difficulty isn't tied to a specific domain or service, but specifically to **multiple-choice (select-two/select-three) questions**, which require eliminating combinations of answers rather than a single correct option.

**The Multiple-Choice Gap**

This is a useful and specific diagnosis. Multiple-choice questions in the Tutorials Dojo catalog are structurally harder than single-answer questions for a clear reason: instead of finding one correct answer among four distractors, you need to correctly classify *every* option as correct or incorrect independently, and a single misjudged option turns an otherwise-correct answer into a miss. This matches the pattern from Tuesday's mock-exam review, where several of the 27 missed questions (VPC subnet facts, EC2 scalability options) were "select two" format and involved partial correctness rather than a clean right/wrong split.

**Plan for Tomorrow**

1. Remove all current bookmarks in the Tutorials Dojo app to clear the slate.
2. Go through the entire question catalog specifically filtering for **multiple-choice (select-two/select-three) questions only**.
3. Bookmark and review each one individually, focusing on why each *individual* option is correct or incorrect, not just the final combination.
4. Build a mental checklist for select-two questions: treat each answer choice as its own true/false statement before comparing combinations, rather than pattern-matching the whole set at once.

**What This Means**

This is a precise, well-targeted adjustment rather than a setback. After four domain quizzes yesterday averaging 93.75% and a full sweep of all 45 bookmarked questions, the remaining friction isn't about AWS knowledge gaps across security, resilience, performance, or cost — it's about a specific question format that stresses a different skill: exhaustive option-by-option evaluation instead of single-answer pattern recognition.

Isolating multiple-choice questions as their own dedicated review category tomorrow is a smart way to close this gap directly rather than letting it dilute across mixed practice sessions. Given the strength of the underlying content knowledge and the consistently high domain-quiz scores this week, closing this one structural gap puts you in a strong position to book the exam within the next few days, as planned.

> **What I understood**
> - The recurring difficulty across 50 previously-seen hard questions isn't a content gap in any domain, but a structural weakness specific to select-two/select-three question format.
> - Multiple-choice questions demand independent true/false classification of every option, so a single misjudged option can turn an otherwise-correct answer into a full miss — a fundamentally different skill than single-answer pattern recognition.
> - This diagnosis connects directly back to Tuesday's mock-exam review, where several of the 27 missed questions (VPC subnet facts, EC2 scalability) were select-two format with partial correctness traps.
> - Isolating select-two/select-three questions as their own dedicated review category is a more effective fix than letting the gap dilute across mixed practice sessions.

**Result**

Completed a targeted deep review of 50 previously difficult Tutorials Dojo questions and isolated the root cause of remaining errors: not AWS knowledge gaps, but the structural demands of multiple-choice (select-two/select-three) questions. Tomorrow's plan resets all bookmarks and builds a dedicated review pass filtering specifically for this question format, closing the last identified gap before booking the exam.

---

## September 4, 2026

**SAA-C03 Exam Prep | Day 36 · Full Four-Domain Quiz Sweep — Strongest Results to Date**

Today I ran a complete cheat-sheet-based quiz cycle across all four SAA-C03 domains in a single session: 20 questions each for Domain 1, Domain 2, Domain 3, and Domain 4. This is the first time all four domains were tested back-to-back in one day, immediately following the two full cheat-sheet passes and the deep review of all 45 bookmarked Tutorials Dojo questions from earlier this week.

**What I Did**

- Completed a 20-question Domain 1 quiz (Design Secure Architectures) covering IAM, KMS, Security Groups vs. NACLs, Secrets Manager, SCPs, GuardDuty vs. Macie, WAF vs. Shield, VPC endpoints, and Cognito.
- Completed a 20-question Domain 2 quiz (Design Resilient Architectures) covering Multi-AZ vs. Read Replicas, SQS/SNS fan-out, Auto Scaling health checks, Route 53 failover, DR strategies, EventBridge DLQs, and session state externalization.
- Completed a 20-question Domain 3 quiz (Design High-Performing Architectures) covering EBS volume types, EFS/FSx for Lustre, compute selection, DynamoDB indexing and partition throughput, CloudFront vs. Global Accelerator, and streaming/analytics services.
- Completed a 20-question Domain 4 quiz (Design Cost-Optimized Architectures) covering S3 storage classes and lifecycle rules, EC2 purchasing models, Aurora Serverless, DynamoDB on-demand capacity, VPC endpoints, Direct Connect, NAT Gateway design, and cost visibility tools.

**Results**

| Domain | Score | Percentage |
|---|---:|---:|
| Domain 1 — Design Secure Architectures | 18/20 | 90.0% |
| Domain 2 — Design Resilient Architectures | 18/20 | 90.0% |
| Domain 3 — Design High-Performing Architectures | 19/20 | 95.0% |
| Domain 4 — Design Cost-Optimized Architectures | 20/20 | 100.0% |
| **Total** | **75/80** | **93.75%** |

**Progress Since the First Domain-Specific Quizzes**

| Domain | First quiz (late August) | Today | Improvement |
|---|---:|---:|---:|
| Domain 1 — Secure | 11/15 · 73.3% | 18/20 · 90.0% | +16.7 pts |
| Domain 2 — Resilient | 12/15 · 80.0% | 18/20 · 90.0% | +10.0 pts |
| Domain 3 — High-Performing | 12/15 · 80.0% | 19/20 · 95.0% | +15.0 pts |
| Domain 4 — Cost-Optimized | 15/15 · 100.0% | 20/20 · 100.0% | Stable |
| **Combined average** | **50/60 · 83.3%** | **75/80 · 93.75%** | **+10.45 pts** |

**The Four Missed Questions**

The four mistakes were narrow and specific rather than reflecting broad gaps:

- **Domain 1:** Confused passive default encryption with active enforcement — only a deny-based bucket policy truly blocks unencrypted uploads, and CloudTrail logs API activity but does not evaluate resource compliance the way AWS Config does.
- **Domain 2:** Mixed up pilot light with backup-and-restore DR tiers, and chose sticky sessions instead of externalizing session state to ElastiCache for a horizontally scaling, fault-tolerant design.
- **Domain 3:** Missed that a single DynamoDB partition has its own throughput ceiling independent of the table's total provisioned capacity — the classic hot-partition-key trap.
- **Domain 4:** None — a clean 20/20 sweep.

**What This Means**

This is the strongest single-day result of the entire preparation cycle, and it directly reflects the value of the last several days of consolidation work: two full cold-and-active-recall passes through the cheat sheet, the complete deep review of all 27 Tutorials Dojo mock exam misses, and the full sweep of all 45 bookmarked questions. Rather than testing isolated facts, today's quizzes tested whether that consolidated knowledge could be applied consistently across all four domains without a drop-off in any one area.

The remaining four errors all share the same underlying pattern: choosing a plausible but subtly incorrect AWS service or behavior when two options are conceptually adjacent — passive vs. active enforcement, one DR tier vs. another, session affinity vs. externalized state, and table-level vs. partition-level capacity. This is a narrower and more addressable gap than the domain-level weaknesses that showed up in the original Tutorials Dojo mock exam (58% overall, with Security at 50% and Resilience at 53%).

**Where This Leaves the Prep**

With a 93.75% average across a full four-domain sweep and no domain scoring below 90%, the cheat-sheet-based knowledge base is now in a strong, stable state across the board. The logical next step is a fresh, unseen, full-length mixed practice exam to confirm this consolidation transfers to exam-style question density and cross-domain scenario complexity, rather than the domain-isolated quiz format used today. A strong result there would provide clear, evidence-based confidence to move forward with booking the exam.

> **What I understood**
> - Testing all four domains back-to-back in one session is a stronger consolidation check than isolated domain quizzes, since it exposes whether knowledge holds up under sustained, cross-domain cognitive load.
> - The four remaining errors are all narrow boundary cases between conceptually adjacent AWS behaviors, not broad domain weaknesses — exactly the kind of gap that targeted review can close efficiently.
> - The jump from 83.3% to 93.75% average across domains directly reflects the compounding effect of the week's deep reviews, bookmark sweeps, and full cheat-sheet passes.
> - The next meaningful milestone is a fresh, full-length mixed practice exam to confirm that this domain-level strength transfers to exam-style density and cross-domain scenario complexity.

**Result**

Completed the strongest single-day quiz session of the entire SAA-C03 preparation cycle: 75/80 correct (93.75%) across all four domains, with no domain below 90%. The remaining four errors are narrow, addressable boundary cases rather than systemic gaps, setting up a clear path toward a final mixed mock exam and, pending strong results, booking the real exam.

---

## September 3, 2026

**SAA-C03 Exam Prep | Day 35 · Full Cheat Sheet Review — Cold Pass + Active Recall**

Today I ran the complete SAA-C03 cheat sheet through two full passes: one cold read-through and one active-recall pass. This marks a shift from domain-by-domain or topic-specific review into full-document consolidation, which is the natural next step now that all four domains and all 45 bookmarked questions have already been deep reviewed.

**What I Did**

- **Cold pass:** Read through the entire cheat sheet start to finish without pausing to test recall, refreshing every section: domain weights, IAM/security decision rules, resilience patterns, high-performing architecture selection logic, cost-optimization rules, the 10 production decision rules, and all numeric anchors.
- **Active recall pass:** Went through the cheat sheet a second time, this time covering each section's content and reconstructing the key facts, numeric anchors, and decision rules from memory before checking against the source material.

**Why This Approach Works at This Stage**

A cold pass followed immediately by active recall serves a different purpose than the earlier day-by-day domain reviews. Early in preparation, the goal was learning and reinforcing individual concepts in isolation. At this stage, with quizzes, mock exams, and 45 bookmarked questions already processed, the goal shifts to consolidating the entire knowledge base into one coherent, retrievable structure. Reading cold first re-establishes the full picture, and testing recall immediately after exposes any details that have quietly decayed since the material was last actively used, rather than passively recognized.

This is also a natural checkpoint before the final push: once the full cheat sheet holds up under active recall, the remaining work becomes about breadth and edge cases via fresh Tutorials Dojo questions rather than reinforcing already-known material.

> **What I understood**
> - Consolidating the full cheat sheet in one pass is a fundamentally different exercise than domain-by-domain review, since it tests whether the entire knowledge base holds together as one retrievable structure rather than isolated pockets.
> - A cold read followed immediately by active recall exposes quiet knowledge decay that passive recognition alone would hide.
> - Reaching this consolidation stage after a full domain-quiz cycle, a fully reviewed mock exam, and all 45 bookmarked questions means the remaining gaps are narrow and well-defined, not open-ended.
> - The path to booking the real exam is now evidence-based: once full-cheat-sheet quizzes and fresh mixed questions land consistently above the 720/1000 threshold, there's a clear basis for setting the date.

**The Plan From Here**

1. **Tomorrow:** Build quizzes derived from the complete cheat sheet and work through the entire document in quiz form. This is a stronger test than passive recall, since multiple-choice framing forces distinguishing between plausible AWS service pairs rather than only recalling a fact when prompted directly.
2. **Following days:** Answer additional Tutorials Dojo questions to keep surfacing new gaps outside the cheat sheet's existing coverage, particularly scenario-level nuance that a static reference document cannot fully capture.
3. **Then:** Book the exam.

**Result**

Completed a full cold pass plus active-recall pass over the entire SAA-C03 cheat sheet, consolidating everything learned across all four domains into one coherent, retrievable structure. Given the trajectory so far, the remaining work is narrow and well-defined rather than open-ended, with a clear, evidence-based path toward setting the exam date.

---

## September 2, 2026

**SAA-C03 Exam Prep | Day 34 · All 45 Bookmarked Questions Deep Reviewed — Approaching Exam-Ready**

Today I completed a full deep review of **all 45 questions** I had bookmarked in the Tutorials Dojo SAA-C03 app since I started using it. Rather than reviewing only the most recent mock exam misses, this session consolidated every flagged question across the entire study period into one comprehensive pass.

**What I Did**

- Went through all 45 bookmarked questions individually.
- For each question, re-read the scenario, identified the decisive qualifier, and confirmed *why* the correct answer satisfies every stated constraint better than the distractors.
- Cross-referenced each question against the cheat sheet to confirm the underlying rule was already documented, or added it if missing.
- Grouped questions by recurring theme rather than treating them as isolated facts, since bookmarked items tend to cluster around the same handful of tricky service-pair distinctions.

**Why This Matters**

Bookmarked questions accumulate over weeks of practice and usually represent the material that resisted simple review the first time. Consolidating all 45 into a single deep-review session is different from reviewing a single mock exam's misses: it surfaces the recurring weak spots that kept reappearing across different practice sets, which is a stronger signal of true knowledge gaps than any one exam session alone.

This type of review also tests durability. A concept that only felt solid right after the original mock exam explanation, but still needed a bookmark days or weeks later, is exactly the kind of gap that a single pass of active recall does not fully close. Working through all 45 today forces a final confirmation that those concepts are now stable.

> **What I understood**
> - Bookmarked questions accumulated across weeks are a stronger weak-spot signal than any single mock exam, because they represent material that resisted review more than once.
> - Grouping bookmarks by recurring theme rather than reviewing them as isolated facts reveals the same handful of service-pair distinctions surfacing repeatedly.
> - A concept still needing a bookmark days or weeks after its original explanation is a durability gap, not just a one-time mistake, and needs a different kind of review to close.
> - Cross-referencing every bookmarked question against the cheat sheet keeps the cheat sheet itself complete and prevents the same gap from resurfacing unaddressed.

**Result**

All 45 bookmarked questions accumulated since starting Tutorials Dojo have now been deep reviewed, cross-referenced against the cheat sheet, and grouped by recurring theme. This consolidation pass moves the preparation closer to exam-ready by confirming that previously unstable concepts now hold up under a final, deliberate review rather than only immediately after their original explanation.

---

## September 1, 2026

**SAA-C03 Exam Prep | Day 33 · Full Deep Review of the Tutorials Dojo Mock Exam**

Today I completed the full deep review of **all 27 incorrect questions** from yesterday's Tutorials Dojo SAA-C03 practice exam. The objective was not to memorize the answer letter, but to identify the decisive requirement in each scenario, understand why the selected option was wrong, and convert every miss into a reusable architecture rule.

Yesterday's initial result was **38/65 correct (58%)**. Today's work turned those 27 incorrect answers into a structured list of service boundaries, selection patterns, and common exam traps.

**Review Method**

For every missed question, I applied the same process:

1. Re-read the scenario and identify the qualifying words: *least operational overhead*, *most cost-effective*, *real-time*, *high availability*, *dedicated connection*, *cross-account*, or *survive an AZ failure*.
2. Compare the selected answer with the correct one.
3. Identify the exact AWS capability boundary that disqualifies the wrong option.
4. Map the lesson back to the cheat sheet.
5. Formulate a short active-recall rule for future mixed questions.

**Questions Reviewed**

| # | Scenario / concept | Correct answer | Key rule learned |
|---:|---|---|---|
| 1 | Provisioning multiple AWS accounts with standardized security and network baselines | **AWS Control Tower Landing Zone with guardrails** | Use Control Tower for governed multi-account environments, account provisioning, standardized baselines, and preventive/detective guardrails. |
| 2 | Managed SFTP uploads, encryption at rest, high availability, deletion after one month | **AWS Transfer Family for SFTP + encrypted S3 bucket + S3 lifecycle expiration rule** | Use Transfer Family for managed SFTP and S3 lifecycle rules for timed object deletion. EFS lifecycle management does not delete files after a retention period. |
| 3 | Central data-lake access across multiple accounts with role-based permissions | **AWS Lake Formation** | Lake Formation centralizes data-lake governance, catalog permissions, and fine-grained cross-account data access. |
| 4 | Correct properties of VPC subnets | **One subnet maps to one AZ; new subnets use the VPC main route table by default** | A subnet cannot span multiple AZs. Private-subnet internet access requires a NAT route, not an Elastic IP directly attached to the private instance. |
| 5 | Make an EC2-hosted web application scalable and elastic | **Multiple EC2 instances behind an ELB; multiple EC2 instances with Route 53 weighted routing** | Add redundancy and traffic distribution. An S3 "cache" is not a valid scaling layer for an EC2 application. |
| 6 | Third-party service must call Lambda through an HTTP POST webhook | **Lambda Function URL** | For the least operational overhead, use a Function URL as the public HTTPS endpoint for a Lambda webhook. |
| 7 | Monitor AWS Organizations OU hierarchy changes and enable stakeholder alerts | **AWS Control Tower with account drift notifications** | Control Tower provides governed multi-account management and drift detection; AWS Config aggregation alone does not fulfill the complete governance workflow. |
| 8 | Global user-facing real-time data processing with low latency near users | **CloudFront + Lambda@Edge + Kinesis + S3** | Lambda@Edge runs request logic close to users; Kinesis handles streaming data; S3 stores durable results. Athena queries existing S3 data and is not a streaming processor. |
| 9 | Lambda/API Gateway application throttles while writing processed requests to Aurora | **Decouple two Lambda functions with Amazon SQS** | SQS buffers bursts and lets processing scale independently. SNS is for fan-out, not the primary work-queue solution for smoothing load. |
| 10 | Windows EC2 application has slow startup after being stopped overnight | **Migrate to an EC2 configuration that supports hibernation** | EC2 hibernation preserves RAM state for fast resume, but it requires a compatible instance and must be enabled at launch rather than retrofitted freely. |
| 11 | EBS snapshot runs during a production incident | **The EBS volume remains usable during the snapshot** | EBS snapshots are point-in-time backups; the source volume can continue serving reads and writes while the snapshot progresses. |
| 12 | Site-to-Site VPN between an on-premises SAP HANA environment and a VPC | **A static, internet-routable public IP for the customer gateway external interface** | The on-premises customer gateway needs a static public IP. NAT instances and Elastic IPs on a virtual private gateway are not the required external component. |
| 13 | Six EC2 instances must remain available after losing one of three AZs | **Three instances in each of three AZs** | For AZ-failure tolerance, calculate capacity remaining after removing one AZ. Three instances per AZ gives nine total; losing one AZ leaves the required six. |
| 14 | Serverless API that receives small JSON payloads and writes results to Aurora | **Amazon API Gateway + AWS Lambda** | For request-driven API processing with low operational overhead, API Gateway and Lambda are the direct managed combination. |
| 15 | Private, dedicated hybrid connection with high bandwidth and predictable performance | **AWS Direct Connect** | Choose Direct Connect when the question emphasizes dedicated connectivity, high bandwidth, and more consistent performance than internet-based solutions. |
| 16 | Difference between a reusable work queue and notification fan-out | **Amazon SQS for decoupled processing** | Use SQS to retain and buffer work for consumers; use SNS when one event needs delivery to multiple independent subscribers. |
| 17 | Control Tower vs. AWS Config | **Control Tower for account governance; Config for resource-compliance evaluation** | Account factory, landing zones, guardrails, and governed provisioning point to Control Tower. Resource configuration history and compliance rules point to AWS Config. |
| 18 | Lambda Function URL vs. API Gateway | **Function URL when direct webhook access and least overhead are required** | API Gateway offers richer API-management features; Function URLs are simpler for a direct Lambda HTTP endpoint. |
| 19 | Kinesis vs. Athena | **Kinesis for real-time streams; Athena for ad-hoc SQL over stored S3 data** | "Streaming," "continuous ingestion," and near-real-time processing indicate Kinesis. "Query data in S3 using SQL" indicates Athena. |
| 20 | S3 vs. EFS for time-based file deletion | **S3 lifecycle expiration rule** | S3 lifecycle policies can expire objects. EFS lifecycle policies transition inactive files to IA storage; they do not serve as an object-expiration mechanism. |
| 21 | Dedicated connectivity vs. Transit Gateway | **Direct Connect establishes the dedicated network link** | Transit Gateway centrally connects VPCs and on-premises networks but does not replace the dedicated physical connectivity provided by Direct Connect. |
| 22 | Private subnet outbound internet access | **NAT Gateway/NAT instance route through a public subnet** | A private instance does not become internet-capable simply by receiving an Elastic IP; it needs an appropriate route via NAT and an Internet Gateway path. |
| 23 | Multi-AZ capacity planning | **Distribute capacity so the required minimum survives loss of the largest failure domain** | Always test the proposed design by removing one AZ and checking whether the remaining capacity satisfies the requirement. |
| 24 | S3 object storage for managed SFTP workflows | **S3 + Transfer Family** | Managed file transfer, durable storage, encryption, and lifecycle expiration make S3 with Transfer Family the minimal-operations solution. |
| 25 | Global low-latency processing vs. geographic routing | **Lambda@Edge for edge request logic; Route 53 policy only for DNS routing** | Route 53 directs DNS requests but does not process application logic close to end users. |
| 26 | Read scaling vs. asynchronous workflow scaling | **Queues for burst absorption and asynchronous processing** | Increasing Lambda concurrency treats the symptom; decoupling through SQS protects downstream systems and improves resilience under traffic spikes. |
| 27 | Managed service selection under "least operational overhead" | **Prefer the fully managed service that directly satisfies every stated constraint** | The exam frequently tests whether a simpler managed service removes unnecessary EC2, custom scripts, cron jobs, or self-managed infrastructure. |

**Core Patterns Reinforced**

The full review exposed several repeated decision boundaries that now deserve immediate recall:

- **Control Tower** manages and governs AWS accounts; **AWS Config** records and evaluates resource configuration compliance.
- **Lake Formation** manages data-lake permissions; **Kinesis** ingests/processes streams; **Athena** queries stored data using SQL.
- **S3 lifecycle** expires objects; **EFS lifecycle** transitions files between storage classes.
- **Lambda Function URLs** provide simple direct webhooks; **API Gateway** is used where API-management features are required.
- **SQS** absorbs and buffers work; **SNS** distributes events to multiple subscribers.
- **CloudFront/Lambda@Edge** reduces latency and executes edge logic; **Route 53** resolves and routes DNS, but does not run code.
- **Direct Connect** is the dedicated, high-bandwidth hybrid link; **Site-to-Site VPN** uses encrypted tunnels over the public internet.
- For availability questions, validate the design **after removing one AZ**, not only against its normal total capacity.

**What This Means**

All **27 incorrect questions** from the 58% Tutorials Dojo mock exam have now been deep reviewed. The review was especially valuable because the misses were not random: they clustered around service-pair distinctions, managed-service selection, VPC and hybrid-network fundamentals, account governance, and queue-based decoupling.

The next practice exam should therefore be treated as a transfer test. The goal is to confirm that the new decision rules hold under unseen, mixed scenarios—particularly in the previously weaker Security and Resilience domains.

> **What I understood**
> - The most important part of reviewing a wrong answer is finding the single qualifier that invalidates the selected distractor, not memorizing the correct answer letter.
> - The missed questions clustered around a small set of recurring service boundaries: Control Tower vs. Config, SQS vs. SNS, Kinesis vs. Athena, Direct Connect vs. Transit Gateway, and Function URL vs. API Gateway.
> - "Least operational overhead" is a decisive exam qualifier that regularly points toward the fully managed service directly matching the requirements.
> - Availability scenarios should always be tested after removing the largest failure domain, such as one Availability Zone, not only against normal operating capacity.
> - The next mock exam is the real transfer test: applying these decision rules under fresh wording, mixed domains, time pressure, and technically plausible distractors.

**Outcome**

All **27 incorrect questions** from the 58% Tutorials Dojo mock exam have been deep reviewed and converted into reusable architecture rules. The next step is a fresh, mixed practice exam to validate whether these rules now transfer under unseen scenario-based conditions.

---

## August 31, 2026

**SAA-C03 Exam Prep | Day 32 · Cheat Sheet Complete — Full Mock Exam & Deep-Review Plan**

Today I finished the remaining sections of the self-created SAA-C03 cheat sheet, including the production decision rules, numeric anchors, and final exam-day checklist. I then used a full Tutorials Dojo practice exam to test whether the structured recall work transfers to deeper, mixed exam scenarios.

**What I Covered**

- Completed the final cheat-sheet sections:
  - Infrastructure as Code: CloudFormation vs. Elastic Beanstalk, Change Sets, Stack Policies, and avoiding configuration drift through IaC.
  - The 10 production architecture decision rules, including Multi-AZ vs. Read Replicas, IAM roles vs. static keys, Gateway Endpoints vs. NAT, blue/green deployment, externalized session state, SNS-to-SQS fan-out, DR selection, S3 encryption enforcement, and right-sizing before cost commitments.
  - All high-value numerical anchors: Lambda's 15-minute limit, gp3 baseline, io2 Block Express IOPS, S3 storage durations, SQS/Kinesis retention, RDS failover timing, Route 53 failover timing, KMS 4 KB limit, NAT pricing, and more.
  - Final exam-day method: read the qualifier first, eliminate impossible answers, prefer the simplest managed solution, and never leave a question unanswered.

**Tutorials Dojo Practice Exam**

| Metric | Result |
|---|---:|
| Overall score | **58%** |
| Correct | 38 |
| Incorrect | 27 |
| Passing benchmark | 70% |
| Result | Not passed |

**Domain Performance**

| Domain | Score | Current signal |
|---|---:|---|
| Design High-Performing Architectures | **67%** | Closest to the pass benchmark |
| Design Cost-Optimized Architectures | **69%** | Nearly at the benchmark |
| Design Resilient Architectures | **53%** | Material review needed |
| Design Secure Architectures | **50%** | Primary review priority |

**What This Means**

The 58% result is frustrating, but it is useful rather than discouraging. Tutorials Dojo questions are intentionally deeper and more scenario-specific than the targeted cheat-sheet quizzes: several AWS services can appear plausible, while the correct answer depends on a small constraint, exact service limitation, or the wording of the qualifier.

There is also an important difference between knowing an isolated decision rule and applying it under a 65-question mixed exam with unfamiliar wording. The targeted quizzes measured recall within one domain; this mock exam measures transfer, endurance, elimination under ambiguity, and the ability to spot hidden constraints across domains.

The positive signal is that Cost-Optimized Architectures reached 69% and High-Performing Architectures reached 67%, validating the work on Domain 3 and Domain 4. The key gap is now clear: Security and Resilience need a deeper scenario-level review, not a broad rewatch of all course material.

> **What I understood**
> - Domain-isolated recall and full mixed-exam transfer are two different skills; scoring well on single-domain quizzes doesn't guarantee the same result under cross-domain ambiguity.
> - Cost-Optimized (69%) and High-Performing (67%) both validated the recent active-recall work, confirming the method holds up outside the cheat sheet's own questions.
> - Security (50%) and Resilience (53%) are now the clear, evidence-based priorities, not a vague sense of "needing more review."
> - The fix from here is a scenario-level deep review of missed questions, not another broad rewatch of course material.

**Deep Review Plan for Tomorrow**

1. Review every incorrect answer in detail rather than only memorizing the correct option.
2. Write down the decisive keyword or requirement that eliminated the selected distractor.
3. Categorize missed questions by service pair or architecture decision:
   - IAM roles, SCPs, KMS, Secrets Manager, S3 controls, Security Groups vs. NACLs, WAF/Shield/Network Firewall, and GuardDuty/Macie/CloudTrail.
   - Multi-AZ vs. Read Replicas, ALB/NLB/GWLB, Auto Scaling policy selection, Route 53 routing policies, DR tiers, SQS/SNS/Kinesis.
4. Revisit only the matching cheat-sheet rule after reading the Tutorials Dojo explanation.
5. Turn recurring mistakes into short active-recall prompts before the next mixed practice exam.

**Result**

The cheat sheet is now fully covered end-to-end, and the first post-review Tutorials Dojo mock scored **58%**. The score exposes a specific next step rather than an unclear problem: a focused Deep Review Session tomorrow, prioritizing **Secure Architectures (50%)** and **Resilient Architectures (53%)**, then re-validating progress with fresh mixed questions.

---

## August 30, 2026

**SAA-C03 Exam Prep | Day 31 · Domain 3 & 4 Active Recall — Completing the Four-Domain Review Cycle**

Today I completed the final two domains of the cheat-sheet review cycle: **Domain 3 — Design High-Performing Architectures** and **Domain 4 — Design Cost-Optimized Architectures**. I used the same learning pattern that worked for Domains 1 and 2, and that had a major impact during DEA-C01 preparation: repeated review followed by deliberate spoken retrieval.

**What I Did**

- Reviewed the Domain 3 and Domain 4 sections of the self-created SAA-C03 cheat sheet **three times each**.
- Used the first two passes to refresh the content, keyword mappings, numeric anchors, service-selection rules, and documented exam traps.
- During the third pass, covered the explanations and answers and recalled the concepts and decisions out loud before checking them.
- Completed one 15-question quiz for each domain.
- Finished the complete four-domain targeted-recall cycle across Secure, Resilient, High-Performing, and Cost-Optimized Architectures.

**Domain 3 Review — Design High-Performing Architectures**

The Domain 3 review reinforced the high-value selection rules around:

- gp2 burst-credit exhaustion versus gp3 as the modern general-purpose EBS default.
- io2 Block Express for the highest IOPS and sub-millisecond database latency.
- DynamoDB versus Redshift versus RDS/Aurora versus Neptune, Timestream, and DocumentDB.
- LSI versus GSI: creation-time-only same-partition-key index versus add-anytime different-key index.
- DAX for DynamoDB microsecond reads versus ElastiCache for repeated RDS/Aurora reads.
- CloudFront for cacheable HTTP content and origin offloading versus Global Accelerator for TCP/UDP, static Anycast IPs, and fast network failover.
- Athena for ad-hoc serverless SQL directly on S3, Glue for ETL/cataloging, and Kinesis Data Streams for replay plus multiple independent consumers.
- Lambda's hard 15-minute execution ceiling, Fargate for long-running serverless container tasks, and EC2 for GPU/host-level control.
- Cluster, Spread, and Partition Placement Groups.
- ECS vs. EKS and Fargate vs. EC2 launch type.

**Quiz result:** **12/15 correct — 80%**

The three missed questions were tightly isolated:

- OLAP / billions of rows / BI aggregation → **Amazon Redshift**, not RDS.
- Global static HTTP file delivery plus reduced S3 origin load → **CloudFront**, not Global Accelerator.
- UDP gaming plus static IPs and fast regional failover → **Global Accelerator**, not CloudFront.

The two CloudFront/Global Accelerator answers were a service-pair mix-up rather than a broad architecture gap. The correction is now clear:

> **CloudFront stores copies. Global Accelerator speeds the path.**

**Domain 4 Review — Design Cost-Optimized Architectures**

The Domain 4 review reinforced:

- Right-size with Compute Optimizer before buying Reserved Instances or Savings Plans.
- Spot for interruptible workloads; Savings Plans/RIs for predictable committed baseline; On-Demand for genuinely unpredictable workloads.
- Dedicated Hosts for BYOL requirements tied to physical sockets or cores.
- S3 storage-class decisions based on retrieval time, storage duration, and access behavior.
- Glacier Instant Retrieval for archive data requiring millisecond access.
- Intelligent-Tiering for unknown/changing access patterns.
- Lifecycle-rule, minimum-duration, small-object, and versioning cost traps.
- Gateway Endpoints for free private S3/DynamoDB access rather than NAT Gateway data-processing charges.
- Interface Endpoints for high-volume private ECR access.
- Direct Connect for high sustained transfer volume versus Site-to-Site VPN for lower-volume, bursty, or fast-to-provision connectivity.
- Cost Explorer vs. AWS Budgets vs. CUR vs. Compute Optimizer vs. Trusted Advisor.
- Snow Family, DataSync, DMS + SCT, Storage Gateway, and Transfer Family.

**Quiz result:** **15/15 correct — 100%**

**Four-Domain Quiz Results**

| Domain | Focus | Result | Score |
|---|---|---:|---:|
| Domain 1 | Design Secure Architectures | 11/15 | 73.3% |
| Domain 2 | Design Resilient Architectures | 12/15 | 80.0% |
| Domain 3 | Design High-Performing Architectures | 12/15 | 80.0% |
| Domain 4 | Design Cost-Optimized Architectures | 15/15 | 100.0% |
| **Average** | **All four domains** | **50/60** | **83.3%** |

**Review Summary**

- Domain 1: 73.3% — above the practical threshold, but IAM and identity distinctions need one additional focused pass.
- Domain 2: 80.0% — solid recall of resilient architecture patterns.
- Domain 3: 80.0% — strong improvement in the former High-Performing weakness area.
- Domain 4: 100.0% — exceptionally stable Cost-Optimized Architectures knowledge.
- Overall: 83.3% across all 60 targeted-recall questions.

**What This Means**

This finishes a complete active-recall pass across the SAA-C03 blueprint. The targeted quizzes now show passing-level recall in every domain, with a combined **83.3%** average. Domain 4 is exceptionally stable at 100%, while Domains 2 and 3 are both at 80%. Domain 1 is above the practical threshold at 73.3%, but remains the domain that benefits most from one additional focused pass on IAM policy mechanics, Identity Center versus Cognito, and User Pool versus Identity Pool.

The meaningful next validation is no longer another domain-specific quiz. It is a fresh, mixed, unseen Tutorials Dojo practice exam, because that will test whether the recall framework transfers under full exam-style ambiguity, distractors, and cross-domain context.

> **What I understood**
> - Completing all four domains with an 83.3% average confirms the active-recall method is working consistently across the entire blueprint, not just isolated topics.
> - Domain 4 at 100% shows Cost-Optimized Architectures is now a reliable strength, while Domain 1 at 73.3% suggests one more focused IAM/identity pass would be high-leverage before the real exam.
> - The CloudFront vs. Global Accelerator mix-up in Domain 3 is a clean, fixable decision rule ("CloudFront stores copies, Global Accelerator speeds the path") rather than a structural gap.
> - The next meaningful test is a fresh, mixed, full-length mock exam under timed conditions, since domain-specific quizzes no longer stress cross-domain ambiguity the way the real exam does.

**Result**

All four SAA-C03 domains reviewed using the three-pass active-recall method, with targeted quizzes showing: Domain 1 (Secure) 73.3%, Domain 2 (Resilient) 80%, Domain 3 (High-Performing) 80%, Domain 4 (Cost-Optimized) 100%, for a combined average of **83.3%** across 60 questions. Next step is a fresh, mixed, full-length Tutorials Dojo mock exam to validate transfer under real exam-style conditions.

---

## August 29, 2026

**SAA-C03 Exam Prep | Day 30 · Domain 2 Active Recall — Resilient Architectures Consolidation**

Today I focused on **Domain 2: Design Resilient Architectures**, using the same deliberate active-recall approach that worked well yesterday for Domain 1 and previously contributed heavily to the successful DEA-C01 preparation.

**What I Did**

- Reviewed the complete Domain 2 section of the self-created SAA-C03 cheat sheet three times.
- On the third pass, covered the explanations, mappings, and answers instead of simply rereading them.
- Recalled the decision rules, architecture patterns, service distinctions, and known exam traps out loud from memory.
- Completed a 15-question Domain 2 quiz based on the cheat sheet.
- Achieved **12/15 correct — 80%**.

**What I Reinforced**

- **Multi-AZ vs. Read Replicas:** Multi-AZ is synchronous high availability with automatic failover; the classic standby is not readable. Read Replicas are asynchronous, readable, and built for read scaling—not automatic failover.
- **Aurora Global Database:** The cross-Region resilience solution when the target is recovery in minutes with potential data loss measured in seconds.
- **RDS Proxy:** The canonical answer for Lambda-to-RDS connection storms; it pools and multiplexes connections instead of adding Read Replicas.
- **ALB vs. NLB vs. GWLB:** ALB for Layer 7 content routing; NLB for TCP/UDP/TLS, static or Elastic IPs, and PrivateLink; GWLB for transparent inline third-party security appliances.
- **Auto Scaling policy selection:** Target Tracking for unpredictable demand, Scheduled Scaling for known time-based demand, Step Scaling for tiered bursts, and Predictive Scaling for recurring patterns—combined with a dynamic policy for scale-in.
- **Route 53 policies:** Geolocation for strict user-location requirements such as GDPR data residency; Geoproximity for resource-location-based traffic shifts using a bias; Multivalue Answer Routing for filtering unhealthy endpoints without a load balancer.
- **Disaster recovery:** RTO defines allowable downtime, RPO defines allowable data loss. Pilot Light keeps data replication running but compute off; Warm Standby keeps reduced compute capacity already running.
- **Decoupling:** SNS plus one dedicated SQS queue per subscriber for reliable fan-out; Kinesis Data Streams for sub-second processing, replay, and multiple independent consumers.

**Quiz Review**

| Missed area | Correct decision rule |
|---|---|
| Lambda concurrency exhausting RDS connections | **RDS Proxy** — connection pooling and multiplexing, not Read Replicas |
| HTTP application plus a fixed IP allowlist | **NLB in front of ALB** — ALB cannot receive an Elastic IP |
| Tens-of-minutes RTO with the lowest ongoing cost | **Pilot Light** — replicated data with compute off, not Warm Standby |

**What This Means**

The 80% score is a strong result, especially because the questions deliberately tested highly confusable service pairs and technically-valid-but-suboptimal distractors. The three misses are not broad knowledge gaps; they are specific selection traps where several AWS services can plausibly work, but only one exactly satisfies the deciding qualifier.

The method is showing the intended effect: after three passes, with the final pass requiring spoken recall instead of recognition, the core Domain 2 decision rules are becoming easier to retrieve under quiz conditions. The remaining work is to make the three high-value distinctions automatic:

1. **Lambda + database connection storm → RDS Proxy.**
2. **Static IP + HTTP routing → NLB in front of ALB.**
3. **Tens-of-minutes RTO + lowest cost → Pilot Light.**

> **What I understood**
> - Domain 2 at 80% and Domain 1 at 73.3% confirm the active-recall method is working consistently across both Security and Resilience domains.
> - The three misses are not broad knowledge gaps but specific, high-value decision traps that are exactly the kind of detail the exam uses to separate borderline scores.
> - Making these three distinctions automatic (RDS Proxy, NLB+ALB, Pilot Light) is a higher-leverage use of time than re-studying the entire domain.
> - With Domains 1 and 2 both above 70% in targeted quizzes, the next logical step is to apply the same active-recall treatment to Domain 3 (High-Performing Architectures).

**Result**

Domain 2 reviewed three times with an active cover-and-recall final pass, followed by a 15-question quiz at **80%**. Domain 1 and Domain 2 are now both above the 70% threshold in targeted recall quizzes, while the remaining review focus should shift toward Domain 3 — High-Performing Architectures.

---

## August 28, 2026

**SAA-C03 Exam Prep | Day 29 · Domain 1 Active Recall — Security Knowledge Consolidation**

Today I focused entirely on **Domain 1: Design Secure Architectures**, using the SAA-C03 cheat sheet for deliberate active recall rather than only passive reading. This is the exact learning method that had a major impact during my DEA-C01 preparation, and it is now becoming a core part of the SAA-C03 final-review strategy.

**What I Did**

- Read the complete Domain 1 section of my self-created SAA-C03 cheat sheet three times.
- On the third pass, deliberately covered the detailed explanations and answers.
- Recalled the relevant rules, service mappings, distinctions, and traps out loud from memory before checking the material.
- Completed a 15-question English quiz focused exclusively on Design Secure Architectures.
- Scored **11/15 correct (73.3%)**, clearing the quiz's 70% pass threshold.

**What I Reinforced**

- EC2 access to AWS services → IAM role through an instance profile, never stored access keys.
- `Principal` element → resource-based policy.
- Explicit Deny always overrides an Allow.
- SCPs set an organization/account-level permission ceiling but never grant permissions.
- Permission boundaries cap one user or role and prevent privilege escalation during delegated IAM administration.
- Workforce access across AWS accounts → IAM Identity Center; external application users → Cognito.
- Cognito User Pool = authentication and JWT issuance; Cognito Identity Pool = temporary AWS credentials for direct access to services such as S3.
- KMS key policies are a separate authorization layer from IAM policies.
- CloudHSM is required for dedicated, single-tenant key hardware and sole custody.
- Secrets Manager is the correct answer for automatic credential rotation.
- S3 default encryption does not enforce a specific encryption method; an explicit deny bucket policy is required.
- Security Groups are stateful and allow-only; NACLs are stateless, subnet-level, and the only control that can explicitly deny an IP range.
- Same-Region private access to S3 or DynamoDB → Gateway VPC Endpoint, never NAT Gateway.

**Missed Quiz Concepts**

The four missed questions were concentrated in IAM and identity distinctions, which makes the follow-up review highly focused:

- A policy containing `Principal` is resource-based, not identity-based.
- Permission Boundary vs. SCP: individual identity ceiling vs. organization-wide guardrail.
- IAM Identity Center vs. Cognito: workforce/multi-account access vs. application customer identity.
- Cognito User Pool vs. Identity Pool: authentication/JWT vs. temporary AWS credentials and AWS authorization.

**What This Means**

The score is encouraging because the most security-critical technical traps were answered correctly: IAM roles on EC2, KMS key-policy behavior, CloudHSM selection, S3 encryption enforcement, Object Lock Compliance Mode, NACL explicit-deny rules, the ephemeral-port trap, and Gateway Endpoints.

More importantly, today confirmed that the DEA-C01 method still works: repeated exposure builds familiarity, but covering the answer and explaining it out loud forces retrieval. That is the difference between recognizing a service name and being able to select the correct architecture under exam pressure.

> **What I understood**
> - Active recall (covering the answer and recalling out loud) is a fundamentally different cognitive task than passive re-reading, and it directly trains exam-day retrieval under pressure.
> - The four missed concepts cluster tightly around IAM and identity distinctions, which makes the next review pass highly targeted rather than a general re-study of the entire domain.
> - Getting the most security-critical traps right (IAM roles, KMS vs CloudHSM, S3 enforcement, NACLs, Gateway Endpoints) is a stronger signal than the raw 73.3% score.
> - The DEA-C01 method — repeated exposure plus active recall — transfers directly to SAA-C03 and should remain the core review technique going forward.

**Result**

Domain 1 was reviewed three times using a final active-recall pass, followed by a 15-question quiz at **73.3%**. The next Domain 1 review should focus specifically on policy classification, SCP vs. permission-boundary scope, IAM Identity Center vs. Cognito, and Cognito User Pool vs. Identity Pool.

---

## August 27, 2026

**SAA-C03 Exam Prep | Day 28 · Full Review Pass — 48 Missed Questions + Security Domain Deep Dive**

Today was a pure consolidation day: no new mock exam, just deliberate review of everything gotten wrong across the last two full exams, plus a targeted pass through my own cheat sheet's weakest-flagged domain.

**What I Covered**

*Review of 48 Incorrect Answers (24 + 24 from the two prior mock exams):*
- Went through every missed question from both the Aug 25 (63%, High-Performing weakest) and Aug 26 (63%, Secure weakest) mock exams.
- Read each explanation carefully rather than just noting the correct answer.

*Cheat Sheet Deep Dive — Design Secure Architectures Domain:*
- Worked through my own SAA-C03 Complete Cheat Sheet, Domain 1 section in full: IAM Core, EC2-to-AWS-service access patterns, identity-based vs resource-based policies, STS/cross-account access/SCPs/permission boundaries, workforce & application identity (IAM Identity Center vs Cognito), KMS/CloudHSM/ACM, runtime secrets, S3's six layers of defense, VPC networking foundations, Security Groups vs NACLs, VPC Endpoints & PrivateLink, WAF/Shield/Network Firewall, and threat detection & governance.
- Chose this domain specifically because it came out weakest (50%) in yesterday's mock exam.

**What This Means**

The review revealed something important about where I actually stand: most of the 48 missed questions weren't knowledge gaps in the traditional sense — I recognized the correct answer but wasn't fully confident enough to commit to it under pressure. That's a meaningfully different problem than not knowing the material, and it's frustrating precisely because it's so close to being solved.

> **What I understood**
> - Most missed questions were recognition failures under time pressure, not true knowledge gaps — a fundamentally different problem to solve than re-learning content.
> - This pattern is a classic signal of being in the "polish" phase rather than the "learning" phase of exam prep.
> - The underlying decision rules (Multi-AZ vs Read Replica, NACL vs Security Group, DAX's eventually-consistent catch, SCP vs Permission Boundary) are stored correctly; what's missing is recall speed and confidence under the clock.
> - Timed, repeated practice is the correct lever to close this specific gap, since it directly trains the confidence and speed dimension rather than adding new knowledge.

**What I Understood**

This pattern — knowing the right answer but hesitating — is a classic sign of being in the "polish" phase rather than the "learning" phase of exam prep. It suggests the underlying decision rules (Multi-AZ vs Read Replica, NACL vs Security Group, DAX's eventually-consistent catch, SCP vs Permission Boundary, etc.) are stored correctly, but recall speed and confidence under time pressure haven't fully caught up yet. That's exactly what repeated timed practice and deliberate review — like today's session — are meant to close.

**Result**

All 48 incorrect answers from the last two mock exams reviewed in full, plus a complete re-read of the Secure Architectures cheat sheet section. The gap remaining is confidence and recall speed rather than raw knowledge — next mock exam will be the real test of whether this review translated into faster, more decisive answers under the clock.

---

## August 26, 2026

**SAA-C03 Exam Prep | Day 27 · Second Full Mock Exam — Sharper Domain Picture Emerges**

Yesterday's domain breakdown felt too muddy to act on, so I ran a second complete 65-question exam today to get a clearer read on where the real gaps sit. The result reshuffled the picture significantly and points to a different priority than expected.

**Exam Results**

- Score: 63% (passing threshold is 70%)
- Correct: 41 / Incorrect: 24
- Status: Not Passed — "Keep going, review the missed answers and target your weak domains"

**Domain Performance**

| Domain | Score |
|---|---|
| Design High-Performing Architectures | **73%** |
| Design Resilient Architectures | 71% |
| Design Cost-Optimized Architectures | 62% |
| Design Secure Architectures | **50%** |

**What This Means**

This is a genuinely different signal than yesterday's exam, where High-Performing Architectures was the clear weak spot at 50%. Today it's the strongest domain at 73%, while **Design Secure Architectures** — previously sitting comfortably at 67% — has dropped to the weakest position at 50%. This kind of swing between two full mock exams suggests the earlier High-Performing weakness may have been partly question-set noise rather than a stable gap, while Security concepts haven't been as fully internalized as the consistent 67% scores suggested.

> **What I understood**
> - A single mock exam's domain breakdown can be misleading; the swing between two full exams (High-Performing 50%→73%, Security 67%→50%) shows why a second data point was necessary before committing to a review priority.
> - Question-set noise is real at this sample size, so a domain score should be treated as a trend signal across multiple exams, not a definitive verdict from one attempt.
> - Security dropping to the weakest domain across both exams' "Areas to Improve" flags (Security 50%, Cost-Optimized 62%) makes it the higher-confidence priority for the next review pass.
> - The cheat sheet's Domain 1 section (IAM roles, KMS vs CloudHSM, Security Groups vs NACLs, S3 enforcement, GuardDuty/Macie/CloudTrail/Detective) maps directly onto the specific concepts most likely to move a borderline score above the 720/1000 pass line.

**What I Understood**

Getting two data points instead of one is exactly why this second exam was worth running — a single mock exam can be misleading about which domain actually needs attention. With Security now flagged as the priority across both "Areas to Improve" call-outs (Security 50%, Cost-Optimized 62%), the next review pass should center on the Domain 1 section of the cheat sheet: IAM role patterns, KMS vs CloudHSM, Security Groups vs NACLs, S3 enforcement policies, and the GuardDuty/Macie/CloudTrail/Detective distinctions — since these are the areas most likely to swing a borderline score above the 720/1000 pass line.

**Result**

Second full mock exam completed at 63% overall (41/65 correct). Combined with yesterday's data, Design Secure Architectures and Design Cost-Optimized Architectures are the two domains flagged for improvement; next study session will target Security specifically using the cheat sheet before attempting a third mock exam.

---

## August 25, 2026

**SAA-C03 Exam Prep | Day 26 · First Full Mock Since StackLessons — 65 Fresh Questions at 63%**

Today marked the real test of everything the StackLessions series built: a full 65-question practice exam with completely new, previously unseen questions. The result confirms the decision-rule framework is working, while pinpointing exactly where the remaining gap lives.

**Session Numbers**

- Questions answered: 65, at 63% correct — the single best full-length attempt yet.
- Overall activity: 6 active study days, 401 questions total in the last 12 weeks.
- Score trend (last 30 days): climbed from 43% (Aug 13) through 56%, 59%, up to a latest **60%**, still flagged "Needs Work" against the 72% pass line but now on its most consistent upward run yet.

**Domain Mastery**

| Domain | Score |
|---|---|
| Design Secure Architectures | 67% |
| Design Resilient Architectures | 67% |
| Design Cost-Optimized Architectures | 67% |
| Design High-Performing Architectures | **50%** |

**What This Means**

Three of the four domains are now clustered tightly at 67%, showing the StackLessons decision-rule approach is generalizing well across Security, Resilience, and Cost — the exact areas that series structured most heavily around trigger keywords and elimination logic. Design High-Performing Architectures remains the clear outlier at 50%, which lines up exactly with the original baseline weakness flagged in the very first Tutorials Dojo mock exam (33% back then) — this is a long-running gap, not a new one.

> **What I understood**
> - Three domains clustering tightly at 67% is strong evidence the decision-rule framework from StackLessons generalizes to fresh, unseen questions, not just familiar material.
> - High-Performing Architectures being the persistent outlier across both the original baseline (33%) and this fresh mock (50%) confirms it's a structural gap, not noise from a single bad exam.
> - The dense, near-identical-sounding services in this domain (EBS types, purpose-built databases, DAX vs ElastiCache, FSx variants) are exactly the kind of content that benefits from targeted trap-based review rather than a general re-watch.

**What I Understood**

High-Performing Architectures covers exactly the material from StackLessons Episodes 22–30: EBS volume types, purpose-built databases (DynamoDB/Redshift/Neptune/Timestream), caching layer selection (DAX vs ElastiCache), FSx variants, placement groups, and container orchestration. These are dense, detail-heavy topics with lots of near-identical-sounding services — a good match for targeted review using the cheat sheet's Domain 3 section and its specific traps (gp2 vs gp3, LSI vs GSI, DAX's eventually-consistent-only catch).

**Result**

65 fresh questions completed at 63% overall, pushing the 30-day trend to 60%. Next step is a dedicated review pass on Design High-Performing Architectures specifically — re-reading the Domain 3 section of the cheat sheet and running targeted practice sets on EBS types, database selection, and caching before the next full mock attempt.

---

## August 24, 2026

**SAA-C03 Exam Prep | Day 25 · StackLessions Series COMPLETE — IaC, Production Patterns, Full Practice Exam & Cheat Sheet**

Today I finished the entire StackLessions "Cloud Architect Path" series. As expected, this content delivered exactly the depth of understanding it promised throughout — and now it's time to let the practice exams prove it over the coming days.

**What I Covered**

*Episode 36 – Infrastructure as Code and Managed Deployments: CloudFormation and Elastic Beanstalk:*
- Configuration drift as the disease; IaC as the cure — "if it isn't in the template, it doesn't exist."
- CloudFormation stacks, change sets (preview before execute), and stack policies (guard rails against accidental resource replacement/deletion — not IAM).
- CloudFormation (full control, any resource) vs Elastic Beanstalk (upload code, least operational overhead, still full access to underlying resources).
- Click-ops is always the wrong answer whenever it appears in a scenario.

*Episode 37 – Production Patterns: 10 AWS Architecture Decisions Senior Engineers Get Right:*
- Ten scenario-driven decisions mapped across all four exam pillars: Multi-AZ vs read replicas, IAM roles + Secrets Manager over static keys, free gateway endpoints over NAT, blue/green with alarm-gated rollback, cheapest-option-that-meets-requirements thinking, externalized session state, SNS+SQS fan-out with backlog-per-instance scaling, matching real RTO/RPO to DR tier, enforcing encryption via deny policies (default encryption ≠ enforcement), and right-sizing before committing to Reserved Instances.
- The unifying thesis: the decisions that keep production alive are the same decisions the exam tests.

*Episode 38 – Practice Exam Walkthrough: 18 Scenario Questions:*
- Full walkthrough across all four domains (Security, Resilience, Performance, Cost) using the read-qualifier-first, eliminate-the-impossible method.
- Reinforced the highest-value traps: IAM role over stored keys, CloudHSM vs KMS for sole custody, NACL as the only explicit-deny mechanism, deny-unencrypted-puts as true encryption enforcement, Amazon Detective for root-cause investigation (vs GuardDuty's detection-only role).

*Episode 39 – SAA-C03 Night-Before Cheat Sheet: The Complete Recall Pass:*
- One-screen recall drills across all four domains: Security Groups vs NACLs, SCPs restrict-never-grant, the four DR tiers by RTO, ALB/NLB/GWLB keyword triggers, Multi-AZ vs Read Replica, DAX for microseconds, Route 53 policy keywords, LSI vs GSI, FSx variant map, Spot/RI/Savings Plans, and key numeric anchors (DynamoDB 400 KB limit, gp3 baseline 3,000 IOPS, Lambda's 15-minute ceiling, S3 minimum storage durations, SQS vs Kinesis retention).
- Exam-day technique: read the last-sentence qualifier first, eliminate capability violations, decide on the dominant constraint, never leave a blank (compensatory scoring, pass at 720/1000).

**What This Means**

Finishing the full StackLessions series closes the loop I opened over a week ago, and the format delivered on its promise from DEA-C01: turning scattered service knowledge into repeatable decision rules rather than a memorized service catalog. The production-patterns episode in particular ties directly back to real engineering judgment, which should translate well to the scenario-heavy style of the actual exam.

> **What I understood**
> - CloudFormation stack policies protect against accidental replacement or deletion of resources — a distinct concern from IAM, and easy to conflate under time pressure.
> - The ten production patterns episode shows the exam isn't testing arbitrary trivia; it's testing the same judgment that keeps real systems alive, which reframes the whole prep effort as more than exam-passing.
> - The read-qualifier-first, eliminate-the-impossible method used throughout the practice exam walkthrough is now a repeatable technique I can apply to any unfamiliar scenario, not just ones I've already seen.
> - The night-before cheat sheet consolidates dozens of small decision rules and numeric anchors into a single recall pass, which is exactly the kind of high-density review that pays off right before the real exam.
> - Completing the full series (39 episodes, 3 checkpoints, a practice exam, and a cheat sheet) means the next phase is purely about validating retention under real exam conditions, not acquiring new content.

**Result**

StackLessions SAA-C03 series fully completed — 39 episodes plus 3 retrieval checkpoints, a full practice exam walkthrough, and the night-before cheat sheet. Next up: a fresh round of Tutorials Dojo mock exams over the coming days to validate how much of this decision-rule framework has actually stuck under real exam conditions.

---

## August 23, 2026

**SAA-C03 Exam Prep | Day 24 · StackLessions — Cost-Optimized Compute, Storage, Networking & FinOps Tooling**

Today covered five full episodes on the "Design Cost-Optimized Architectures" domain, from purchasing models through S3 storage classes, networking cost traps, FinOps tooling, and hybrid migration services.

**What I Covered**

*Episode 31 – Cost-Optimized Compute: Reserved Instances, Savings Plans, and Spot:*
- A Reserved Instance is a billing discount, not physical hardware — Standard RI (up to 72% off, locked config, sellable on the Marketplace) vs Convertible RI (up to 54% off, exchangeable family).
- AWS itself now recommends Savings Plans over RIs for most customers: Compute Savings Plans (up to 66%, most flexible, covers Fargate/Lambda) vs EC2 Instance Savings Plans (up to 72%, locked to one family/Region).
- Spot Instances: up to 90% off, reclaimed with 2 minutes' notice — never for databases or stateful/SLA-bound workloads.
- The critical sequencing rule: right-size with Compute Optimizer *before* committing to any purchasing model, or you lock in waste at a discount.
- Dedicated Hosts (BYOL, per-socket/per-core visibility) vs Dedicated Instances (isolation only, no hardware visibility).

*Episode 32 – Cost-Optimized Storage: S3 Classes and Lifecycle Policies:*
- The storage class spectrum: Standard → Standard-IA (30-day min + retrieval fee) → Glacier Instant Retrieval (millisecond reads, 90-day min) → Glacier Flexible Retrieval (hours, free bulk restore) → Deep Archive (12–48hr restore, 180-day min, cheapest).
- The most-tested rule: archived data needing millisecond reads always means Glacier Instant Retrieval, never Flexible or Deep.
- S3 Intelligent-Tiering for unknown/changing access patterns — no retrieval fees, no minimum duration, but objects under 128 KB never get auto-tiered.
- Lifecycle rules are retroactive and apply even against explicit-deny bucket policies; versioned buckets need NoncurrentVersionExpiration or old versions keep billing forever.

*Episode 33 – Cost-Optimized Networking: NAT Gateway, Endpoints, and Data Transfer:*
- The data transfer cost map: same-AZ private IP is free; cross-AZ costs $0.01/GB each way (even double-billed via public/Elastic IPs); internet egress is the most expensive path.
- NAT Gateway stacks three separate charges: hourly existence fee, $0.045/GB processing, plus $0.09/GB egress if internet-bound.
- The rule that pays for itself: private access to S3/DynamoDB always means a free gateway endpoint, never routed through NAT.
- Interface endpoints beat NAT per-GB at volume; Direct Connect wins over VPN at high sustained throughput (50 TB/month favors Direct Connect by over $3,300/month).

*Episode 34 – FinOps Tooling: Cost Explorer, Budgets, and Compute Optimizer:*
- Cost Explorer (passive analysis, 14-month history, forecasts) vs AWS Budgets (active alerting on thresholds, can trigger automated SCP actions).
- Cost and Usage Report (CUR) as the most granular line-item billing dataset, queryable via Athena — distinct from Cost Explorer's dashboard.
- Cost-allocation tags require explicit activation and are never retroactive — unattributed spend before activation is permanently lost.
- Compute Optimizer (ML-driven, names specific replacement instance types, 14-day free / 93-day paid lookback) vs Trusted Advisor (simple threshold checks, flags idle resources only).

*Episode 35 – Migration and Hybrid Transfer: Snow Family, DataSync, and DMS:*
- Snow Family for offline/petabyte-scale/bandwidth-constrained transfers; DataSync for automated online file transfer when bandwidth is sufficient.
- DMS for live database migration via full-load + CDC (near-zero downtime); heterogeneous migrations (different engines) always require the Schema Conversion Tool (SCT) first — DMS alone is never enough.
- Storage Gateway provides ongoing hybrid access after migration — it is explicitly not a migration tool, unlike its name suggests.
- The canonical pattern: DataSync migrates the data, Storage Gateway keeps providing access afterward.

**What This Means**

This block reinforces my strongest domain (Cost-Optimized Architectures scored 75% in the baseline mock exam) with the specific decision rules and dollar-figure anchors the exam actually tests: purchasing model sequencing, storage class retrieval-time tradeoffs, and the NAT-vs-endpoint cost traps that show up constantly in scenario questions.

> **What I understood**
> - Right-sizing with Compute Optimizer must happen before committing to Reserved Instances or Savings Plans, otherwise the discount just locks in existing waste.
> - Storage class selection hinges specifically on retrieval time requirements, not just "how old is the data" — Glacier Instant Retrieval vs. Flexible vs. Deep Archive is a retrieval-speed decision first.
> - NAT Gateway's three stacked charges (hourly, processing, egress) make it an expensive default, and gateway endpoints for S3/DynamoDB are the free alternative that's easy to overlook.
> - Cost-allocation tags are never retroactive, meaning cost visibility gaps from before activation are permanent — a governance lesson as much as a technical one.
> - Migration tooling has clear role separation: DataSync moves data, DMS/SCT migrates databases, and Storage Gateway only provides ongoing hybrid access afterward, despite its name suggesting otherwise.

**Result**

Five StackLessions episodes completed (Cost-Optimized Compute, Cost-Optimized Storage, Cost-Optimized Networking, FinOps Tooling, Migration & Hybrid Transfer), each with practice quizzes, continuing the parallel Tutorials Dojo review cycle.

---

## August 22, 2026

**SAA-C03 Exam Prep | Day 23 · StackLessions — Purpose-Built Databases, Caching, Content Delivery & Data Analytics**

Today covered five dense episodes plus a full retrieval checkpoint targeting the exact weak spot flagged weeks ago in the first Tutorials Dojo mock exam: Design High-Performing Architectures, which sat at only 33%.

**What I Covered**

*Episode 26 – Purpose-Built Databases: DynamoDB, Redshift, and Specialized Engines:*
- Keyword-to-engine map: key-value/massive scale → DynamoDB; data warehouse/OLAP → Redshift; graph/relationships → Neptune; time-series → Timestream; immutable ledger → QLDB (retired, migrate to Aurora PostgreSQL + pgAudit); MongoDB-compatible → DocumentDB; joins/ACID → RDS or Aurora.
- DynamoDB's 400 KB item limit, on-demand (spiky traffic) vs provisioned (steady traffic) capacity modes, and the hot-partition trap from low-cardinality partition keys.
- LSI (same partition key, must be defined at table creation) vs GSI (different keys, addable anytime) — the classic "can I add an index later" trap.
- DynamoDB Global Tables for true multi-region active-active, distinct from read replicas (read scaling only) and Multi-AZ (single-region HA).

*Episode 27 – Caching Layers: ElastiCache, DAX, and CloudFront:*
- Matching the cache to the bottleneck: repetitive RDS/Aurora reads → ElastiCache; DynamoDB microsecond reads → DAX; global static content → CloudFront; shared session state → ElastiCache/DynamoDB.
- Redis/Valkey (persistence, replication, Multi-AZ failover, advanced structures) vs Memcached (simple, multithreaded, disposable, no HA).
- DAX only accelerates eventually consistent reads — strongly consistent reads bypass it entirely and go straight to DynamoDB.
- Session state externalization as the fix for sticky-session Auto Scaling conflicts.

*Episode 28 – Content Delivery and Network Acceleration: CloudFront and Global Accelerator:*
- CloudFront caches HTTP/HTTPS content at 750+ edge locations; Global Accelerator routes any TCP/UDP over the AWS backbone via static anycast IPs but caches nothing.
- Signed URLs (per-file) vs signed cookies (section-wide) — both require Origin Access Control to prevent direct S3 bypass.
- Lambda@Edge (all four hooks, network calls, authored in us-east-1) vs CloudFront Functions (viewer-only, JavaScript, sub-millisecond, far cheaper).
- Direct Connect (private fiber, not encrypted by default) vs Site-to-Site VPN (IPsec-encrypted, minutes to provision) — layering VPN over Direct Connect for regulated workloads needing both.

*Episode 29 – Data Ingestion and Analytics: Kinesis, Glue, and Athena:*
- Kinesis Data Streams (replayable, sub-second, multiple independent consumers, shards as the throughput unit) vs Data Firehose (managed delivery only, 60–900s buffer, zero replay).
- AWS Glue Data Catalog stores metadata only — data always stays in S3; Glue Crawlers auto-infer schema.
- Amazon Athena as serverless SQL directly on S3, $5/TB scanned; converting CSV to Parquet can cut scanned data by 30–90%.
- Glue (serverless ETL, auto-scaled Spark) vs EMR (managed Hadoop/Spark cluster, full tuning control).

*Episode 30 – High-Performing Architectures Retrieval Challenge (Checkpoint 3):*
- Five scenarios where every distractor "technically works" but one qualifier decides: microsecond DynamoDB reads → DAX (not ElastiCache); ad-hoc SQL on S3 → Athena (not Redshift/EMR); shared file system for thousands of Linux instances → EFS (not EBS Multi-Attach); consistent baseline IOPS at lowest cost → gp3 (not gp2/io2); replay plus multiple independent consumers → Kinesis Data Streams (not Firehose/SQS).

**What This Means**

This was the single most targeted study day so far relative to my known weak domain. The checkpoint's five-scenario format directly drills the "every wrong answer technically works" pattern that likely caused the 33% score on High-Performing Architectures in the first mock exam — purpose-built database selection, caching layer matching, and storage/analytics tool selection are all core to that domain.

> **What I understood**
> - The "keyword-to-engine" mapping for purpose-built databases (key-value, graph, time-series, ledger, document) turns a wide service list into a fast, reliable decision rule.
> - LSI vs. GSI hinges on a single practical constraint — LSIs must be defined at table creation, GSIs can be added anytime — which is exactly the kind of detail an exam trap relies on.
> - DAX and ElastiCache solve caching for different databases (DynamoDB vs. RDS/Aurora) and are not interchangeable despite both being "caching layers."
> - CloudFront and Global Accelerator solve different problems (HTTP caching vs. any-protocol network routing), and neither one substitutes for the other.
> - The retrieval checkpoint's "every answer technically works" format is likely the exact mechanism behind the earlier 33% High-Performing score, so drilling this pattern directly targets the real weakness.

**Result**

Five StackLessions episodes completed (Purpose-Built Databases, Caching Layers, Content Delivery & Network Acceleration, Data Ingestion & Analytics) plus the High-Performing Architectures Checkpoint, each with practice quizzes, continuing the parallel Tutorials Dojo review cycle.

---

## August 21, 2026

**SAA-C03 Exam Prep | Day 22 · StackLessions — Route 53, Storage, Compute & Container Orchestration**

Today was another marathon session covering six full episodes: Route 53 routing policies, a full retrieval checkpoint on Resilient Architectures, high-performing storage, the FSx family, elastic compute options, and container orchestration.

**What I Covered**

*Episode 20 – Route 53 Routing Policies and Health Checks:*
- Eight routing policy types: Simple (no health checks), Weighted (A/B testing, canary), Latency-based (fastest measured region, not nearest), Failover (active-passive DR), Geolocation (user location, compliance), Geoproximity (resource location with a bias dial), Multivalue (up to 8 healthy IPs, client-side load balancing), IP-based.
- The pair everyone confuses: Geolocation asks where the USER is; Geoproximity asks where the RESOURCE is.
- Alias records work at the zone apex and are free for AWS resources; CNAME records cannot exist at the apex (RFC 1034) and are billed per query.
- Health checkers live outside any VPC — private endpoints need a CloudWatch alarm instead.

*Episode 21 – Resilient Architectures Retrieval Challenge (Checkpoint 2):*
- Five scenarios testing the whole resilience toolkit: automatic failover with no data loss → Multi-AZ (never read-from-standby); static IP + non-HTTP TCP → NLB; tens-of-minutes RTO at low cost → Pilot Light; residency compliance → Geolocation; spiky producer with one slow consumer → SQS.

*Episode 22 – High-Performing Storage: EBS, EFS, and Instance Store:*
- The storage decision tree: must survive a stop? Shared by many instances? API-only access?
- gp3 as the modern default (3,000 IOPS/125 MiB/s baseline on any size, no burst credits) vs gp2's burst-credit cliff (drains in ~30 minutes under load).
- io2 Block Express as the top tier (up to 256,000 IOPS, sub-500μs latency, 99.999% durability) for mission-critical databases.
- EFS as Linux-only shared NFS across multiple AZs — a Windows file-share question always points to FSx, not EFS.
- Instance store as the fastest but fully ephemeral option — never for durable data.

*Episode 23 – Shared File Systems: The Amazon FSx Family:*
- FSx for Windows File Server: native SMB, NTFS permissions, Active Directory integration — the only AWS SMB file share.
- FSx for Lustre: parallel HPC/ML file system with Scratch (temporary, unreplicated, cheaper) vs Persistent (replicated within the AZ) deployment types.
- FSx for NetApp ONTAP: the only multi-protocol variant (NFS + SMB + iSCSI simultaneously), with SnapMirror replication for NetApp migrations.
- FSx for OpenZFS: low-latency Linux NFS with near-instant copy-on-write clones for dev/test dataset copies.

*Episode 24 – Elastic Compute: EC2, Lambda, and Fargate:*
- The compute spectrum: EC2 (full control) → Fargate (containers, no cluster) → Lambda (event-driven, scale to zero).
- EC2 instance families mapped to bottleneck resource: M (general purpose), C (compute), R/X (memory), I/D (storage), T (burstable, credit-based).
- Lambda's hard 15-minute ceiling as an instant disqualifier for longer jobs; CPU scales directly with memory (1,769 MB = 1 vCPU).
- Placement groups: Cluster (same rack, low latency, single-AZ only), Spread (max 7 instances/AZ, fault isolation), Partition (rack sets, max 7 partitions/AZ, for Kafka/Cassandra-style replication).

*Episode 25 – Container Orchestration: Amazon ECS, EKS, and ECR:*
- Two independent axes: orchestrator (ECS vs EKS) and compute layer (Fargate vs EC2 launch type).
- ECS: AWS-native, no control-plane fee, simplest path. EKS: full Kubernetes API, ~$0.10/hr per cluster, chosen for existing K8s tooling or portability.
- Fargate works under both ECS and EKS but never supports GPUs, DaemonSets, or privileged containers — GPU workloads require the EC2 launch type.
- ECR as the private, IAM-gated registry with Basic vs Enhanced (Inspector-powered, continuous re-scan) vulnerability scanning.
- Task Execution Role (pulls images, sends logs — invisible to app code) vs Task Role (what the application actually assumes) — a classic AccessDenied trap.

**What This Means**

This was the broadest single day yet, closing the entire Resilient Architectures checkpoint and then covering the full compute and storage decision space that underlies both the Resilient and High-Performing domains. The FSx family and placement group distinctions in particular fill in gaps that the earlier Tutorials Dojo mock exams flagged as weak (33% on High-Performing Architectures).

> **What I understood**
> - Geolocation (user location) and Geoproximity (resource location with a bias dial) are structurally similar but answer different questions, making them a classic exam confusion pair.
> - The gp3 vs. gp2 distinction, especially the burst-credit cliff under sustained load, is exactly the kind of performance detail the High-Performing domain tests directly.
> - FSx has four genuinely different variants (Windows, Lustre, ONTAP, OpenZFS), each solving a distinct protocol or workload need — treating them as one generic "FSx" service would be a mistake.
> - Placement group types (Cluster, Spread, Partition) map to specific failure and latency requirements, not general-purpose scaling.
> - Task Execution Role vs. Task Role is a subtle but common source of confusing AccessDenied errors in containerized workloads.

**Result**

Six StackLessions episodes completed (Route 53 Routing Policies, Resilient Architectures Checkpoint, High-Performing Storage, Amazon FSx Family, Elastic Compute, Container Orchestration), each with practice quizzes, continuing the parallel Tutorials Dojo review cycle.

---

## August 20, 2026

**SAA-C03 Exam Prep | Day 21 · StackLessions — Load Balancing, Auto Scaling & Disaster Recovery**

Only four episodes today, but each one was dense enough that a fifth would have added noise rather than value. Better to stop while retention is still high and pick up Episode 20 fresh tomorrow.

**What I Covered**

*Episode 16 – Elastic Load Balancing: ALB vs NLB vs GWLB:*
- ALB (Layer 7): routes by path/host/header, attaches WAF, offloads auth to Cognito/OIDC, but has no static IP.
- NLB (Layer 4): ultra-low latency TCP/UDP/TLS, static/Elastic IP per AZ, the only ELB type that can back PrivateLink.
- GWLB (Layer 3): transparently inserts third-party appliances (firewalls, IDS/IPS) inline via GENEVE on port 6081, preserving original packet addresses.
- The classic trap: "HTTP" doesn't automatically mean ALB — a static IP requirement means NLB, or NLB in front of ALB.
- Cross-zone load balancing: always on for ALB, off by default (and billed) for NLB/GWLB.

*Episode 17 – EC2 Auto Scaling Strategies:*
- ASG fundamentals: min/desired/max capacity, launch templates (versioned, modern) vs launch configurations (deprecated since Oct 2024).
- The health check grace period trap: defaults to 300s in the console but 0 via CLI/SDK, killing instances before they finish booting.
- Four scaling policy types matched to demand shape: target tracking (unpredictable/gradual), step scaling (multi-threshold bursts), scheduled (known time-based spikes), predictive (recurring cyclical demand).
- Predictive scaling only scales out — a dynamic policy is still needed to scale back in.
- Warm pools (stopped state recommended) to cut scale-out latency without paying for idle running instances.

*Episode 18 – Relational Resilience: RDS Multi-AZ, Read Replicas, and Aurora:*
- The canonical trap: "route reads to the Multi-AZ standby" is always wrong — the standby is never readable.
- Multi-AZ (synchronous, automatic failover, same endpoint) vs Read Replicas (asynchronous, manually promoted, no auto-failover) as two independent dials: availability vs read scaling.
- Aurora's 6-copy/3-AZ storage redundancy exists automatically, even with zero replicas.
- Aurora Replicas (shared storage, sub-100ms lag, double as failover targets) vs standard RDS Read Replicas (separate async copies, seconds-to-minutes lag).
- Aurora Global Database for cross-region DR (RTO in minutes, RPO in seconds) and RDS Proxy for Lambda connection pooling (cuts failover from ~24s to ~3.1s).

*Episode 19 – Disaster Recovery Strategies and RTO/RPO:*
- RTO (downtime tolerance) and RPO (data-loss tolerance) as two independent axes that drive every DR decision.
- The four strategies on the cost-vs-speed spectrum: Backup & Restore (hours), Pilot Light (tens of minutes, data replicates but compute is off), Warm Standby (minutes, reduced capacity already running), Multi-Site Active/Active (near-zero, all regions serve live traffic).
- The critical distinction: pilot light can't serve traffic until compute is turned on; warm standby serves immediately at reduced capacity.
- Even active/active needs point-in-time backups — replication instantly copies corruption to every region.
- AWS Backup as the centralized policy layer (Vault Lock for WORM immutability, cross-account copies for ransomware isolation, Audit Manager for SOC 2 evidence).

**What This Means**

This block ties together nearly every resilience concept from the exam's second-heaviest domain (26%): load balancer selection, scaling strategy matching, and the RDS/Aurora availability-vs-read-scaling distinction that trips up even experienced engineers. The RTO/RPO decision framework in particular gives a repeatable method for any disaster recovery scenario question, regardless of the specific services involved.

> **What I understood**
> - Choosing between ALB, NLB, and GWLB comes down to OSI layer and specific requirements like static IP or PrivateLink support, not just "HTTP vs. not HTTP."
> - The health check grace period default trap (300s console vs. 0s CLI/SDK) is exactly the kind of operational detail that silently breaks a working setup.
> - Availability (Multi-AZ) and read scaling (Read Replicas) are two independent dials, not a single "resilience" setting, and Aurora's shared-storage replicas behave differently from standard RDS replicas.
> - RTO and RPO as two independent axes give a repeatable framework for any DR question, and knowing that even active/active setups still need point-in-time backups closes a subtle but important gap.
> - Stopping at four dense episodes instead of pushing a fifth protected retention rather than just maximizing volume.

**Result**

Four StackLessions episodes completed (Elastic Load Balancing, EC2 Auto Scaling Strategies, Relational Resilience, Disaster Recovery Strategies), each with practice quizzes. Picking up with Episode 20 tomorrow with a clear head rather than pushing a fifth episode tonight.

---

## August 19, 2026

**SAA-C03 Exam Prep | Day 20 · StackLessions — Web Protection, Threat Detection, Decoupling & Orchestration**

Today covered another dense StackLessions block: web application protection, threat detection and governance, a full retrieval checkpoint on the entire Secure Architectures domain, and two more episodes on decoupling and application integration.

**What I Covered**

*Episode 11 – Web Application Protection: WAF, Shield, and Network Firewall:*
- The layer map: WAF for Layer 7 (HTTP/HTTPS content — SQLi, XSS, rate-limiting), Shield for Layers 3/4 (volumetric DDoS), Network Firewall for Layers 3–7 inside the VPC (any protocol, DPI via Suricata), Firewall Manager for org-wide enforcement.
- Web ACL scope: Global (us-east-1, CloudFront only) vs Regional (ALB, API Gateway, AppSync).
- Shield Standard (free, automatic, L3/L4) vs Shield Advanced (paid, cost protection, 24/7 response team, pairs with WAF for L7 DDoS mitigation).
- Network Firewall for domain-based egress filtering (SNI/HTTP host) — a capability neither security groups nor WAF provide.

*Episode 12 – Threat Detection and Governance: GuardDuty, Macie, and CloudTrail:*
- The core distinction: GuardDuty (behavior — "is someone acting suspicious?"), Macie (content — "where does sensitive data live in S3?"), CloudTrail (the immutable record of every API call).
- AWS Config (state — "was this compliant over time?") vs CloudTrail (action — "who did it?").
- Security Hub as the aggregation layer — requires AWS Config enabled or most controls show INSUFFICIENT_DATA.
- Amazon Inspector for proactive CVE scanning across EC2, ECR, and Lambda.
- GuardDuty only detects, never remediates — automated response requires EventBridge → Lambda.

*Episode 13 – Secure Architectures Retrieval Checkpoint:*
- Five pure-retrieval scenarios covering the entire security block: EC2-to-S3 access (IAM role via instance profile), blocking a CIDR at the subnet level (NACL, not security group), RDS credential rotation with least effort (Secrets Manager, not Parameter Store), lowest-cost private S3 access (Gateway Endpoint, free), and discovering unprotected PII across buckets (Macie).

*Episode 14 – Decoupling Architectures: SQS, SNS, and EventBridge:*
- SQS as point-to-point buffering (Standard: high-throughput, at-least-once; FIFO: strict order, exactly-once).
- SNS as push-based fan-out to many subscribers at once.
- EventBridge as content-based routing with native SaaS integrations (45+ partner sources).
- The flagship pattern: one event triggering many services → SNS topic with one SQS queue per subscriber.
- SQS vs Kinesis Data Streams: SQS deletes on consumption (one consumer group), Kinesis retains and allows replay for multiple independent consumers.
- Scaling consumers by backlog-per-instance, not raw queue depth or CPU.

*Episode 15 – Application Integration: API Gateway and Step Functions:*
- API Gateway as the synchronous HTTP front door (REST API for usage plans/API keys/WAF/caching vs cheaper HTTP API for simple Lambda proxying).
- Step Functions as the serverless workflow orchestrator with built-in Retry and Catch.
- Standard Workflows (exactly-once, up to 1 year, for anything non-idempotent like payments) vs Express Workflows (at-least-once, high-volume, cheaper).
- The 29-second API Gateway integration timeout ceiling and the async 202-Accepted-then-poll fix for long-running workflows.
- API keys identify and throttle clients but never authenticate or authorize — that needs IAM, Cognito, or a Lambda authorizer.

**What This Means**

Today closed out the entire "Design Secure Architectures" domain (30% of the exam) with a dedicated retrieval checkpoint, then pivoted into Application Integration patterns (SQS/SNS/EventBridge/API Gateway/Step Functions) that show up heavily across both the Resilient and High-Performing domains — directly targeting the 33% weak spot flagged in the earlier Tutorials Dojo mock exam.

> **What I understood**
> - WAF, Shield, and Network Firewall map to distinct OSI layers, and the exam expects picking the tool by the layer and traffic type, not by generic "security" framing.
> - GuardDuty, Macie, CloudTrail, and Config each answer a fundamentally different question (behavior, content, action, state), and confusing them is a classic distractor pattern.
> - The retrieval checkpoint format (recalling answers cold, not just recognizing them) is a much better test of exam-day readiness than passive review.
> - SQS, SNS, EventBridge, and Kinesis are frequently confused but solve different decoupling problems, and the "one event, many services" pattern (SNS fan-out to per-subscriber SQS queues) is a recurring exam scenario.
> - Standard vs. Express Step Functions workflows hinge entirely on idempotency requirements, a distinction that's easy to overlook under time pressure.

**Result**

Five StackLessions episodes completed (Web Application Protection, Threat Detection & Governance, Secure Architectures Checkpoint, Decoupling Architectures, Application Integration), each with practice quizzes, continuing the parallel Tutorials Dojo review cycle.

---

## August 18, 2026

**SAA-C03 Exam Prep | Day 19 · StackLessions — Secrets, S3 Security & VPC Networking Deep Dive**

Today continued the StackLessions series with five dense episodes covering runtime secrets management, the full S3 security stack, VPC networking foundations, traffic control between security groups and NACLs, and VPC endpoints with PrivateLink.

**What I Covered**

*Episode 6 – Runtime Secrets: Secrets Manager vs Parameter Store:*
- Parameter Store (free standard tier, SecureString via KMS, no built-in rotation) vs Secrets Manager (paid, purpose-built for credentials with automatic rotation).
- The decision rule: need automatic database credential rotation → Secrets Manager; just need cheap encrypted config → Parameter Store SecureString.
- Common trap: forgetting `WithDecryption=true` returns ciphertext, not plaintext.
- Canonical pattern: EC2 instance role fetches secrets at runtime, never stored in user-data.

*Episode 7 – Securing Data in Amazon S3:*
- The six layers of S3 defense: Block Public Access, bucket policies/disabled ACLs, server-side encryption, deny-unencrypted-puts policy, presigned URLs/VPC endpoints, and Object Lock (WORM).
- Object Ownership "Bucket owner enforced" as the fix for cross-account upload ownership problems.
- SSE-S3 vs SSE-KMS vs SSE-C vs DSSE-KMS, and why SSE-KMS with a customer-managed key is the compliance answer (CloudTrail audit trail).
- Presigned URLs (max 7 days via CLI/SDK) and their hidden expiry tied to the credentials that signed them.
- Object Lock Governance mode (bypassable) vs Compliance mode (no bypass, ever — not even root).

*Episode 8 – VPC Foundations: Subnets, Route Tables, Internet and NAT Gateways:*
- VPC scoped to one region across AZs; a subnet lives in exactly one AZ.
- Public vs private subnet is purely a route table decision — no toggle exists.
- Internet Gateway (two-way traffic for public IPs) vs NAT Gateway (outbound-only for private subnets, must sit in a public subnet, one per AZ for HA).
- VPC Peering is non-transitive (point-to-point only) vs Transit Gateway as the transitive hub for many VPCs.

*Episode 9 – VPC Traffic Control: Security Groups vs NACLs:*
- Security Groups: instance-level, allow-only, stateful (return traffic automatic), evaluated as one combined ruleset.
- NACLs: subnet-level, allow AND deny, stateless (return traffic must be explicit), numbered rules evaluated in order with first-match-wins.
- The classic ephemeral-port trap: NACLs need an explicit outbound rule for ports 1024–65535 or replies get silently dropped.
- Only a NACL can block a specific IP/CIDR — security groups cannot express deny.
- Security group referencing (by group ID) for maintenance-free multi-tier architectures.

*Episode 10 – Private Connectivity: VPC Endpoints and PrivateLink:*
- Gateway Endpoints: free, route-table-based, S3 and DynamoDB only, same-region/same-VPC traffic only.
- Interface Endpoints (PrivateLink): ENI with a private IP, covers 100+ services, billed hourly + per-GB, works cross-region and on-premises.
- Gateway endpoints cannot serve on-premises, peered VPCs, or cross-region traffic — that requires an interface endpoint.
- Endpoint policies are additive on top of IAM and bucket policies, useful for blocking data exfiltration to external buckets.

**What This Means**

Today's material lines up almost perfectly with the two heaviest exam domains (Security 30%, Resilient Architectures 26%) and directly reinforces the VPC networking I covered in the Maarek course, but now framed as decision rules rather than a feature tour — exactly the kind of reinforcement needed to convert the earlier 33%-on-High-Performing weak spot into real exam-day confidence.

> **What I understood**
> - The Secrets Manager vs. Parameter Store decision boils down to one question: does this need automatic rotation, or just cheap encrypted storage?
> - S3 security is genuinely layered defense-in-depth (six distinct controls), not a single setting, and Object Lock Compliance mode is the one true point of no return, even for root.
> - Security Groups and NACLs solve overlapping but distinct problems — stateful allow-only at the instance level vs. stateless allow/deny at the subnet level — and the ephemeral-port trap is a classic exam gotcha.
> - Gateway Endpoints and Interface Endpoints are not interchangeable: only PrivateLink-based interface endpoints support cross-region, on-premises, and the 100+ service coverage beyond S3/DynamoDB.

**Result**

Five StackLessions episodes completed (Runtime Secrets, S3 Security, VPC Foundations, Security Groups vs NACLs, VPC Endpoints & PrivateLink), each with built-in practice quizzes, continuing in parallel with the Tutorials Dojo review cycle.

---

## August 17, 2026

**SAA-C03 Exam Prep | Day 18 · StackLessions Series — A Genuine Game Changer**

Today I worked through the full StackLessions "Cloud Architect Path" video series for SAA-C03, and it lived up to the hype from DEA-C01: the way this content is structured for exam-day thinking, not just service memorization, is genuinely one of the best study formats I've used.

**What I Covered**

*Episode 1 – Exam Format, Domain Weights & How to Study:*
- Scaled scoring (100–1000, pass at 720), compensatory scoring model, pretest questions.
- Domain weight breakdown: Secure Architectures 30%, Resilient 26%, High-Performing 24%, Cost-Optimized 20% — Security and Resilience alone make up 56% of the exam.
- The "decathlon, not pass/fail gates" mental model and the four-step reading method: read the qualifier, list hard requirements, eliminate violations, apply the qualifier.
- The three traps for experienced engineers: over-engineering, technically-valid-but-suboptimal answers, and near-identical service name pairs.

*Episode 2 – IAM Core: Users, Groups, Roles, and Policy Evaluation:*
- Default-deny model, explicit Deny always wins over Allow.
- Users vs Groups vs Roles, and why groups can only contain users (no nesting, no roles).
- The canonical EC2 pattern: IAM role via instance profile, never stored access keys.
- Identity-based vs resource-based policies, spotting a resource-based policy via the Principal element.
- Root account hygiene: MFA always on, never create root access keys.

*Episode 3 – IAM Roles Assumed: STS, Cross-Account Access, SCPs, and Permission Boundaries:*
- STS AssumeRole and temporary credentials as the tie-breaker heuristic.
- Trust policy (who) vs permissions policy (what) on every role.
- External ID for defending against the confused deputy problem.
- SCPs as org-wide guardrails that only restrict, never grant; permission boundaries as the per-identity equivalent.
- IAM Roles Anywhere for on-premises/non-AWS workloads via X.509 certificates.

*Episode 4 – Workforce and Application Identity: IAM Identity Center and Cognito:*
- The bright-line rule: workforce and multi-account access → IAM Identity Center; application end users → Cognito.
- SAML for authentication vs SCIM for provisioning/directory sync.
- Cognito user pools (authentication, "who you are") vs identity pools (authorization, "what you can touch").
- Why IAM users are the wrong tool for customer-facing apps (5,000 user quota, long-term credential risk).

*Episode 5 – Encryption and Key Management: KMS and CloudHSM:*
- Envelope encryption: KMS wraps a data key, the data key does the bulk encryption locally.
- The three KMS key types (AWS-owned, AWS-managed, customer-managed) on a control spectrum.
- The KMS key policy as a separate authorization gate from IAM — the most common AccessDenied cause.
- Automatic key rotation rules, and why imported (BYOK) key material can only rotate manually.
- When CloudHSM is the correct answer: single-tenant, sole-custody hardware mandates only.
- KMS (at rest) vs ACM (in transit), and the us-east-1 quirk for CloudFront certificates.

**What This Means**

This series reframes the entire exam around decision rules instead of feature lists — exactly the shift needed after weeks of service-by-service course content. The heavy emphasis on Security (30% of the exam) tracks with my current domain mastery gap from the Tutorials Dojo mock exams, so front-loading this material now is well-timed rather than redundant.

> **What I understood**
> - The exam rewards decision rules (qualifier reading, requirement elimination) far more than raw service recall, which is a genuinely different skill than what the Maarek course built.
> - Security and Resilience together make up 56% of the exam weight, which validates prioritizing the security-heavy episodes right now given my mock exam weak spots.
> - Small distinguishing rules — explicit Deny always wins, groups can't be nested, KMS key policies as a separate gate from IAM — are exactly the kind of near-identical trap the exam is designed to test.
> - Running StackLessions in parallel with the Tutorials Dojo review cycle, rather than replacing it, keeps both the conceptual reframing and the steady score-trend momentum intact.

**Result**

Five full StackLessions episodes completed today, each with built-in practice quizzes. This series becomes the primary study format for the coming days, run in parallel with the ongoing Tutorials Dojo review cycle.

---

## August 16, 2026

**SAA-C03 Exam Prep | Strategy Shift — StackLessions YouTube Series Discovered**

Big find today: StackLessions has finally uploaded a dedicated video series for SAA-C03 on YouTube, mirroring what they did for DEA-C01. Since that format had the single biggest learning impact on me during DEA-C01 prep, I'm shifting focus for the next several days to work through this new series in full.

**What This Means**

This isn't a random course-hop — it's a deliberate return to the resource format that historically produced my best retention. The plan is to treat the next few days primarily as a StackLessions video block, layered on top of (not replacing) the Tutorials Dojo question-review cycle that's been steadily pushing my 30-day score trend upward (43% → 59% this past week).

> **What I understood**
> - Switching resources deliberately, based on a format that already proved effective for DEA-C01, is different from random course-hopping.
> - The StackLessions block is meant to layer on top of the existing Tutorials Dojo review cycle, not replace the momentum it already built.
> - Protecting the upward 30-day trend (43% → 59%) means keeping the question-review cycle running in parallel rather than pausing it for new content.

**Result**

Study focus pivots starting now: StackLessions SAA-C03 video series becomes the primary content source for the next few days, while Tutorials Dojo practice questions continue in parallel to keep reinforcing weak domains.

**SAA-C03 Exam Prep | Day 17 · Reviewing Yesterday's Questions — Steady Upward Climb**

Today I went back through yesterday's fresh questions and did a full review pass, including reading the explanations for every answer I got wrong again. It's a smaller, more focused session, but the trend line keeps moving in the right direction.

**Session Numbers**

- Questions answered today: 96, at 67% correct.
- Overall activity: 5 active study days, 336 questions total in the last 12 weeks.
- Score trend (last 30 days): now at a latest 59%, continuing the climb from 43% (Aug 13) → 56% (Aug 14) → 56% (Aug 15) → 59% today. Still flagged "Needs Work" against the 72% pass line, but the trajectory has been consistently upward since the Aug 13 low point.

**What This Means**

Going from 57% on yesterday's fresh attempt to 67% on today's review of the exact same question set shows the explanation-reading habit is doing real work — it's converting first-pass mistakes into retained knowledge rather than just repeated guessing. More importantly, the 30-day trend line itself has now risen for three consecutive check-ins, which is a much stronger signal than any single day's score.

> **What I understood**
> - Re-reviewing the same question set with explanations converted a meaningful share of yesterday's mistakes into retained knowledge, shown by the 57% → 67% jump.
> - Three consecutive upward check-ins on the 30-day trend line is a stronger signal of real progress than any single day's score.
> - The repeating cycle of fresh questions followed immediately by a review-with-explanations pass appears to be the actual mechanism moving the 30-day average, not just raw question volume.
> - Still being flagged "Needs Work" at 59% against a 72% threshold means there's real gap left, but the direction and consistency of the trend now matter more than the absolute number.

**What I Understood**

The pattern across this week is becoming clear: fresh questions expose the actual gap, and the immediate review-with-explanations pass closes a meaningful chunk of it right away. Repeating this cycle — new batch, then review — seems to be the mechanism actually moving the 30-day average, rather than volume alone.

**Result**

96 questions reviewed at 67% correct, pushing the 30-day trend to 59%. Progress is steady and visible; next step is continuing the new-question-then-review cycle to keep closing the gap toward the 72% pass threshold.

---

## August 15, 2026

**SAA-C03 Exam Prep | Day 16 · Fresh Questions Reveal Real Progress**

Today I deliberately worked through a batch of completely new, previously unseen questions in Tutorials Dojo to get an honest read on my actual knowledge level — separate from the boost that reviewing already-seen questions tends to give. The result confirms a genuine learning curve is forming.

**Session Numbers**

- Questions answered today: 96, at 57% correct.
- Overall activity: 4 active study days, 240 questions total in the last 12 weeks.
- Score trend (last 30 days): climbed from 43% (Aug 13) to 56% (Aug 14) to a latest 56% today, still flagged "Needs Work" against the 72% pass line but clearly trending upward since the Aug 13 low point.

**What This Means**

Testing myself on entirely fresh questions rather than repeating known ones is the more rigorous signal here, and scoring 57% on unfamiliar material — up from the 42% low earlier this week — shows the improvement isn't just an artifact of memorizing specific question-answer pairs from Smart Review. The underlying concept understanding is genuinely strengthening.

> **What I understood**
> - Testing on fresh, unseen questions is a more honest measure of readiness than repeating known ones, since it isolates real concept understanding from memorized answers.
> - A 42% → 57% jump on unfamiliar material this week is meaningful evidence that Smart Review is building durable knowledge, not just pattern-matching on specific questions.
> - The trend line curving upward since the Aug 13 low point matters more than any single day's percentage, since it shows sustained direction rather than a one-off spike.
> - Still being flagged "Needs Work" against the 72% threshold is expected at this stage; the goal now is closing the remaining gap through the same review discipline that worked earlier this week.

**What I Understood**

Comparing this session against the past few days makes the trajectory clear: Aug 12 baseline mock at 50%, a dip to 42% on Aug 13 after hitting harder material, recovery to 68% on Aug 14 through Smart Review of known mistakes, and now 57% on brand-new questions today. That pattern is consistent with real skill consolidation rather than noise.

**Result**

96 new questions completed at 57% correct, confirming an upward learning curve. Tomorrow's plan is to go back and review today's specific mistakes and their explanations before introducing the next batch of fresh questions.

---

## August 14, 2026

**SAA-C03 Exam Prep | Day 15 · Smart Review Pays Off — Score Trend Turns "Improving"**

Today I used Tutorials Dojo's Smart Review feature for the first time, which resurfaces previously missed questions and lets me read through their explanations again. The impact on today's numbers was immediate and clear.

**Session Numbers**

- Questions answered today: 69, at 68% correct — just shy of the 72% pass line.
- Overall activity: 3 active study days, 144 questions total in the last 12 weeks.
- Score trend (last 30 days): moved from 43% (Aug 13) up to a latest score of 55%, with the trend now officially flagged as "Improving" instead of "Needs Work."

**What This Means**

The jump from 42% correct yesterday to 68% correct today validates the review approach directly: instead of grinding fresh questions blindly, revisiting exactly the questions I got wrong and reading their explanations closes knowledge gaps far more efficiently. Smart Review essentially turns every mistake into a targeted micro-lesson rather than a one-off wrong answer, which is exactly the kind of deliberate practice that moves a score trend from declining to improving in a single session.

> **What I understood**
> - Smart Review's targeted resurfacing of missed questions closed gaps far faster than answering fresh, unrelated questions would have.
> - A single well-designed review session can shift a 30-day trend line from "Needs Work" to "Improving," showing that method matters more than raw question volume.
> - Being close to the 72% pass line on a daily score, even if not yet there, is a meaningful signal that the underlying gaps are shrinking, not just noise.
> - The next real test is whether these gains hold up on fresh, previously unseen questions, not just on material I've already reviewed.

**What I Understood**

This confirms the plan from yesterday was the right one. The daily score itself (68%) is already close to the 72% pass threshold, and the 30-day trend line curving upward suggests that consistent Smart Review sessions, rather than just volume of new questions, is the more effective lever for closing the remaining gap to exam-readiness.

**Result**

69 questions completed at 68% correct, pushing the 30-day trend to "Improving" at 55% latest. Next step is continuing Smart Review cycles on remaining flagged questions while gradually mixing in fresh questions to confirm the retained gains transfer beyond just previously-seen material.

---

## August 13, 2026

**SAA-C03 Exam Prep | Day 14 · Weaker Session — 65 Questions at 42% Correct**

Today was a noticeably weaker study day compared to the recent streak. I worked through 65 questions in Tutorials Dojo and only scored 42% correct, pulling my 30-day score trend further below the 72% pass line to a latest score of 43%.

**Session Numbers**

- Questions answered today: 65, at 42% correct.
- Overall activity so far: 2 active study days, 75 questions total in the last 12 weeks.
- Score trend (last 30 days): dropped from roughly 50% on August 12 to 43% on August 13, still well below the 72% pass threshold, flagged as "Needs Work."

**What This Means**

A dip like this right after finishing the full course and taking the first mock exam is a normal part of the process — it usually reflects genuine knowledge gaps surfacing under exam-style pressure rather than a step backward. What matters now is how I close those gaps, not the raw score itself.

> **What I understood**
> - A score dip right after course completion is a common pattern, since exam-style questions surface gaps that passive video content doesn't reveal.
> - Volume of questions answered isn't the same as progress; the trend line matters more than any single session's score.
> - Reading explanations for every missed question, not just the correct answer, is the mechanism that actually converts weak recall into durable understanding.
> - Staying at "Needs Work" status this early is expected and shouldn't be read as a setback, since the review process hasn't started yet.

**My Plan Going Forward**

I'm staying confident because I have a concrete follow-up strategy: bookmarking every missed question, then carefully reading through the explanations for each one rather than just noting the correct answer. This kind of deliberate review — understanding *why* an option is right or wrong — tends to convert weak recall into durable understanding much faster than re-answering fresh questions blindly.

**Result**

65 questions completed at 42% today; next step is a dedicated review pass over all flagged incorrect questions and their explanations before attempting further mock exams, working toward exam-readiness at the 72%+ pass level.

---

## August 12, 2026

**SAA-C03 Exam Prep | Day 13 · First Tutorials Dojo Mock Exam — Reality Check**

Today I purchased the Tutorials Dojo SAA-C03 practice exam bundle and immediately took a 100-question mock exam to get an honest baseline now that the Maarek course is fully completed. The result: not passed, but a clear and actionable map of where the remaining work needs to go.

**Mock Exam Results**

- Score: 50% (passing threshold is 70%)
- Correct: 50 / Incorrect: 50
- Status: Not Passed — "Keep going, review the missed answers and target your weak domains"

**Domain Performance**

| Domain | Score |
|---|---|
| Design Cost-Optimized Architectures | 75% |
| Design Resilient Architectures | 50% |
| Design Secure Architectures | 50% |
| Design High-Performing Architectures | 33% |

**What This Means**

Cost-Optimized Architectures is clearly my strongest domain right now, while Design High-Performing Architectures is the weakest by a wide margin at 33%. This domain covers compute, storage, database, and networking solutions for performance — directly overlapping with the EC2, VPC, and storage sections I worked through hard in the past week, so the gap suggests I need deeper review rather than just re-watching, likely through targeted question review and hands-on reinforcement of performance-oriented service choices (e.g., placement groups, caching, read replicas, storage classes).

Design Resilient and Secure Architectures sitting at 50% each are close behind and represent the next priority tier, since both are large, heavily-weighted domains on the actual exam.

> **What I understood**
> - Finishing the full course does not automatically translate into a passing score; the mock exam exposed a real gap between watching content and applying it under exam conditions.
> - Design High-Performing Architectures needs targeted question review and hands-on reinforcement, not just a re-watch of the course sections.
> - Cost-Optimized Architectures being the strongest domain suggests trade-off reasoning transfers well when the decision criteria are more clear-cut (pricing models, storage tiers).
> - Resilient and Secure Architectures are close behind at 50% and should be treated as the next priority tier after Performance.

**Result**

First Tutorials Dojo mock exam completed with a 50% baseline score. Next step is reviewing all missed answers in detail and building a focused study plan around Design High-Performing Architectures first, then Resilient and Secure Architectures, before attempting the next mock exam.

---

## August 11, 2026

**SAA-C03 Exam Prep | Day 12 · COURSE COMPLETE**

Today marks the finish line: I completed the entire Maarek SAA-C03 course from Section 28 all the way through to the "Congratulations" lecture. Six sections in one day, closing out disaster recovery, advanced architectures, miscellaneous services, whitepapers, and exam preparation itself.

**What I Covered**

*Section 28 – Disaster Recovery & Migrations (completed):*
- Disaster Recovery in AWS, Elastic Disaster Recovery (DRS).
- Database Migration Service (DMS) and Hands On, RDS/Aurora Migrations.
- On-Premises Strategies with AWS, AWS Backup and Hands On.
- Application Migration Service (MGN), Transferring Large Datasets into AWS.
- VMware Cloud on AWS.
- Completed the Disaster Recovery & Migration Quiz (10 questions).

*Section 29 – More Solution Architectures (completed):*
- Event Processing in AWS, Caching Strategies in AWS.
- Blocking an IP Address in AWS, High Performance Computing (HPC) on AWS.
- EC2 Instance High Availability.
- Completed the More Solution Architectures Quiz (3 questions).

*Section 30 – Other Services (completed):*
- CloudFormation Intro, Hands On, Service Role.
- Amazon SES, Amazon Pinpoint.
- SSM Session Manager and Other Services.
- AWS Cost Explorer, AWS Cost Anomaly Detection.
- AWS Outposts, AWS Batch, Amazon AppFlow, AWS Amplify, Instance Scheduler on AWS.
- Completed the Other Services Quiz (5 questions).

*Section 31 – Whitepapers and Architectures (completed):*
- AWS Well-Architected Framework & Well-Architected Tool.
- AWS Trusted Advisor Overview and Hands-On.
- Examples of Architecture for the SAA exam.
- Completed the Whitepapers & Architectures Quiz (1 question).

*Section 32 – Preparing for the Exam (completed):*
- Exam Preparation Introduction, State of Learning Checkpoint.
- Exam Tips, Links to Whitepapers (article).
- Exam Walkthrough and Signup, saving on exam cost, extra time for non-native English speakers.
- How does the exam work, plus the built-in practice exam.

*Section 33 – Congratulations (completed):*
- AWS Certification Paths.
- Congratulations lecture and Bonus Lecture.

**What This Means**

This closes the full instructional portion of the SAA-C03 prep. Disaster recovery and migration services (DMS, DRS, AWS Backup) round out the resilience domain, while the Well-Architected Framework and Trusted Advisor tie together the architectural best practices that show up across nearly every exam scenario. The exam-prep section itself now gives me a clear checklist for signup, timing, and logistics.

> **What I understood**
> - DMS, DRS, and AWS Backup each target a different point in the migration/resilience lifecycle, and the exam expects precise matching of scenario to service.
> - The Well-Architected Framework and Trusted Advisor function as the connecting thread across nearly every domain covered so far, not as a standalone topic.
> - Finishing the exam-logistics section removes uncertainty about signup, timing, and accommodations, so the only remaining unknowns are content-related.
> - Completing all 33 sections confirms the course backlog is fully closed; the next phase is entirely about targeted practice and weak-domain review, not new material.

**Result**

Course officially finished end-to-end — all 33 sections and their quizzes completed. Next milestone: shifting fully into practice exams and targeted review of weak domains (Compute and Networking, per the baseline exams) ahead of scheduling the real SAA-C03 exam.

---

## August 10, 2026

**SAA-C03 Exam Prep | Day 11 · Monitoring, IAM Advanced, Security & Full VPC Networking**

Back to maximum intensity as planned — today I processed a massive amount of material, completing four full sections that together cover operational visibility, advanced identity management, security services, and the entire VPC networking deep dive.

**What I Covered**

*Section 24 – AWS Monitoring & Audit: CloudWatch, CloudTrail, Config (completed):*
- CloudWatch Metrics, Logs, Logs Hands On, Live Tail Hands On, Agent.
- CloudWatch Alarms and Hands On, Network Synthetic Monitor.
- Amazon EventBridge Overview and Hands On.
- CloudWatch Insights and Operational Visibility.
- CloudTrail Overview, Hands On, and EventBridge Integration.
- AWS Config Overview and Hands On.
- CloudTrail vs CloudWatch vs Config comparison.
- Completed the Monitoring & Auditing Quiz (16 questions).

*Section 25 – Identity and Access Management (IAM) Advanced (completed):*
- AWS Organizations Overview, Hands On, Tag Policies.
- IAM Advanced Policies, Resource-based Policies vs IAM Roles, Policy Evaluation Logic.
- AWS IAM Identity Center.
- AWS Directory Services and Hands On.
- AWS Control Tower.
- Completed the IAM Advanced Quiz (5 questions).

*Section 26 – AWS Security & Encryption: KMS, SSM Parameter Store, Shield, WAF (completed):*
- Encryption 101, KMS Overview, Hands On with CLI, Multi-Region Keys.
- S3 Replication with Encryption, Encrypted AMI Sharing Process.
- SSM Parameter Store Overview and Hands On CLI.
- AWS Secrets Manager Overview and Hands On.
- AWS Certificate Manager (ACM), AWS CloudHSM.
- WAF, Shield DDoS Protection, Firewall Manager, WAF/Shield Hands On.
- DDoS Protection Best Practices.
- Amazon GuardDuty, Amazon Inspector, Amazon Macie.
- Completed the AWS Security & Encryption Quiz (25 questions).

*Section 27 – Networking: VPC (completed):*
- CIDR, Private vs Public IP, Default VPC Overview, VPC Overview and Hands On.
- Subnet Overview and Hands On.
- Internet Gateways & Route Tables, and Hands On.
- Bastion Hosts, NAT Instances, NAT Gateways, Regional NAT Gateway (all with Hands On).
- NACLs & Security Groups and Hands On.
- VPC Peering and Hands On.
- VPC Endpoints and Hands On.
- VPC Flow Logs and Hands On with Athena.
- Site-to-Site VPN, Virtual Private Gateway/Customer Gateway and Hands On.
- Direct Connect, Direct Connect Gateway, Transit Gateway.
- VPC Traffic Mirroring, IPv6 for VPC and Hands On.
- Egress-Only Internet Gateway and Hands On, Section Cleanup, VPC Section Summary.
- Networking Costs in AWS, AWS Network Firewall.
- Completed the VPC Quiz (23 questions).

**What This Means**

This was one of the heaviest and most exam-critical days yet. VPC networking alone is consistently one of the largest, most tested domains on SAA-C03, and combining it with the security/encryption stack (KMS, WAF, Shield, GuardDuty) and monitoring/auditing tools (CloudWatch, CloudTrail, Config) covers nearly the entire "secure and monitor architectures" pillar of the exam in one sitting.

> **What I understood**
> - CloudWatch, CloudTrail, and Config each answer a different question (metrics/alarms, API activity history, and configuration compliance), and mixing them up is a common exam trap.
> - IAM policy evaluation logic and resource-based policies vs. roles are precise, rule-based mechanics that need to be memorized exactly, not approximated.
> - KMS, Secrets Manager, and SSM Parameter Store overlap in purpose but differ in rotation, cost, and integration depth — exactly the kind of distinction SAA-C03 tests.
> - VPC networking, my confirmed weakest baseline domain, got its most complete single-day coverage yet, from CIDR and subnets through NAT, peering, endpoints, VPN, and Direct Connect.

**Result**

Four full sections completed end-to-end (Monitoring & Audit, IAM Advanced, Security & Encryption, VPC Networking) with all four section quizzes finished, confirming the return to full study intensity after vacation.

---

## August 9, 2026

**SAA-C03 Exam Prep | Day 10 · Quiet Day — Data & Analytics and Machine Learning Overview**

Today was a calmer, lower-volume day compared to the recent streak, but I still closed out two content-rich sections covering NoSQL/analytics extras, the full data & analytics toolset, and a broad AWS machine learning services overview. Starting tomorrow, I'm going back to maximum intensity.

**What I Covered**

*Section 21 – Databases & Analytics Extras (tail end):*
- Amazon Keyspaces (for Apache Cassandra).
- Amazon Timestream.

*Section 22 – Data & Analytics (completed):*
- Amazon Athena and Athena Hands On.
- Amazon Redshift.
- OpenSearch (formerly ElasticSearch).
- Amazon EMR.
- Amazon QuickSight.
- AWS Glue and Lake Formation.
- Amazon Managed Service for Apache Flink and its Hands On.
- MSK (Managed Streaming for Apache Kafka).
- Big Data Ingestion Pipeline overview.
- Completed the Data & Analytics Quiz (14 questions).

*Section 23 – Machine Learning (completed):*
- Rekognition, Transcribe, Polly, and Translate overviews.
- Lex + Connect Overview.
- Comprehend and Comprehend Medical overviews.
- SageMaker AI Overview.
- Kendra, Personalize, and Textract overviews.
- Machine Learning Summary.
- Completed the Machine Learning Quiz (13 questions).

**What This Means**

Even on a lighter day, this material matters: analytics services like Athena, Redshift, and Glue frequently show up on the SAA-C03 exam in data pipeline and reporting scenarios, while the AI/ML overview section builds the "which service does what" recognition needed for scenario-based questions, even though deep ML expertise isn't required for this exam.

> **What I understood**
> - Athena, Redshift, EMR, and Glue each fit different points in a data pipeline, and the exam tests recognizing which one fits a given scenario rather than deep implementation detail.
> - MSK sitting alongside Kinesis and Data Firehose shows there are multiple valid streaming approaches on AWS, chosen based on existing tooling and control needs.
> - The ML section is about service recognition (Rekognition, Comprehend, Textract, Lex, SageMaker, etc.), not deep machine learning expertise, since SAA-C03 tests architecture decisions, not ML theory.
> - A lighter day still made real progress, closing two full sections while leaving room to reset before increasing intensity again tomorrow.

**Result**

Section 21 wrapped up, Section 22 (Data & Analytics) and Section 23 (Machine Learning) both completed in full including their quizzes, with a heavier pace resuming tomorrow.

---

## August 8, 2026

**SAA-C03 Exam Prep | Day 9 · Storage Extras, Messaging, Containers & Serverless**

Today continued the increased study pace from Cologne, covering five full sections: AWS storage extras, application decoupling with messaging services, containers, and a deep serverless block ending in solutions architecture discussions.

**What I Covered**

*Section 16 – AWS Storage Extras (completed):*
- AWS Snow Family Overview and Hands On, Snowball into Glacier architecture.
- Amazon FSx and Hands On.
- Storage Gateway Overview and Hands On.
- AWS Transfer Family, DataSync Overview.
- All AWS Storage Options Compared.
- Completed the AWS Storage Extras Quiz (17 questions).

*Section 17 – Decoupling Applications: SQS, SNS, Kinesis, Active MQ (completed):*
- Introduction to Messaging.
- SQS Standard Queues Overview and Hands On, Message Visibility Timeout, Long Polling, FIFO Queues.
- SQS + Auto Scaling Group integration.
- Amazon SNS Overview and Hands On, SNS + SQS Fan Out Pattern.
- Amazon Kinesis Data Streams and Hands On.
- Amazon Data Firehose and Hands On.
- SQS vs SNS vs Kinesis comparison.
- Amazon MQ.
- Completed the Messaging & Integration Quiz (12 questions).

*Section 18 – Containers on AWS: ECS, Fargate, ECR & EKS (completed):*
- Docker Introduction.
- Amazon ECS, ECS Cluster Hands On, ECS Service Hands On.
- ECS Auto Scaling, ECS Solutions Architectures, ECS Clean Up.
- Amazon ECR.
- Amazon EKS Overview and Hands On.
- Completed the Containers on AWS Quiz (7 questions).

*Section 19 – Serverless Overviews from a Solutions Architect Perspective (completed):*
- About the Serverless Section (article), Serverless Introduction.
- Lambda Overview, Hands-On, Limits, Concurrency and Hands On.
- Lambda SnapStart, Lambda@Edge & CloudFront Functions, Lambda in VPC.
- RDS Invoking Lambda & Event Notifications.
- Amazon DynamoDB, Hands-On, and Advanced Features.
- API Gateway Overview and Basics Hands-On.
- Step Functions, Amazon Cognito Overview.
- Completed the Serverless Overview Quiz (17 questions).

*Section 20 – Serverless Solutions Architecture Discussions (completed):*
- Mobile Application case study: MyTodoList.
- Serverless Website case study: MyBlog.com.
- MicroServices Architecture.
- Software Updates Distribution.
- Completed the Serverless Solutions Architecture Discussions Quiz (8 questions).

**What This Means**

This day covered a huge swath of modern application architecture: decoupled messaging patterns (SQS/SNS/Kinesis), container orchestration (ECS/EKS), and the full serverless stack (Lambda, DynamoDB, API Gateway, Cognito). These topics are heavily represented on the SAA-C03 exam under application integration and modern architecture design, so closing five sections in one sitting is a major dent in the remaining course backlog.

> **What I understood**
> - SQS, SNS, and Kinesis solve different decoupling problems (queueing, pub/sub fan-out, and streaming), and the exam expects precise use-case matching.
> - ECS, Fargate, ECR, and EKS represent a spectrum from managed orchestration to full Kubernetes control, each with different operational trade-offs.
> - The serverless stack (Lambda, DynamoDB, API Gateway, Cognito, Step Functions) forms a cohesive architecture pattern rather than isolated services.
> - Covering five sections in one day shows the storage, messaging, container, and serverless domains are now much more consolidated than before this study block.

**Result**

Five sections completed end-to-end (Storage Extras, Messaging & Integration, Containers, Serverless Overview, Serverless Solutions Architecture Discussions), with all five section quizzes finished.

---

## August 7, 2026

**SAA-C03 Exam Prep | Day 8 · Massive Volume Increase — RDS Through CloudFront**

Today I finally delivered on the promise to increase study volume now that I'm back in Cologne, and it shows: I worked through 7 full course sections in a single day, from database fundamentals all the way to global content delivery.

**What I Covered**

*Section 9 – AWS Fundamentals: RDS + Aurora + ElastiCache (completed):*
- Amazon RDS Overview, RDS Read Replicas vs Multi-AZ, RDS Hands On.
- RDS Custom for Oracle and Microsoft SQL Server.
- Amazon Aurora, Aurora Hands On, Aurora Advanced Concepts.
- RDS & Aurora Backup and Monitoring, RDS Security, RDS Proxy.
- ElastiCache Overview, ElastiCache Hands On, ElastiCache for Solutions Architects.
- List of Ports to be familiar with (article).
- Completed the RDS, Aurora, & ElastiCache Quiz (24 questions).

*Section 10 – Route 53 (completed):*
- What is a DNS, Route 53 Overview, registering a domain, creating first records.
- Route 53 EC2 Setup, TTL, CNAME vs Alias.
- Routing Policies: Simple, Weighted, Latency, Failover, Geolocation, Geoproximity, IP-based, Multi-Value.
- Route 53 Health Checks and Hands On.
- 3rd Party Domains & Route 53, Route 53 Resolvers & Hybrid DNS, Section Cleanup.
- Completed the Route 53 Quiz (7 questions).

*Section 11 – Classic Solutions Architecture Discussions (completed):*
- Solutions Architecture Discussions Overview.
- Case studies: WhatsTheTime.com, MyClothes.com, MyWordPress.com.
- Instantiating applications quickly, Beanstalk Overview, Beanstalk Hands On.
- Completed the Classic Solutions Architecture Discussions Quiz (6 questions).

*Section 12 – Amazon S3 Introduction (completed):*
- S3 Overview and Hands On.
- S3 Security: Bucket Policy and Hands On.
- S3 Website Overview and Hands On.
- S3 Versioning, Replication, Replication Notes and Hands On.
- S3 Storage Classes Overview and Hands On, S3 Express One Zone.
- Completed the Amazon S3 Quiz (7 questions).

*Section 13 – Advanced Amazon S3 (completed):*
- S3 Lifecycle Rules (with S3 Analytics) and Hands On.
- S3 Requester Pays, Event Notifications and Hands On.
- S3 Performance, Batch Operations, Storage Lens.
- Completed the Amazon S3 Advanced Quiz (9 questions).

*Section 14 – Amazon S3 Security (completed):*
- S3 Encryption and Hands On, About DSSE-KMS (article), S3 Default Encryption.
- S3 CORS and Hands On, S3 MFA Delete and Hands On.
- S3 Access Logs and Hands On, S3 Pre-signed URLs and Hands On.
- Glacier Vault Lock & S3 Object Lock, S3 Access Points, S3 Object Lambda.
- Completed the Amazon S3 Security Quiz (12 questions).

*Section 15 – CloudFront & AWS Global Accelerator (completed):*
- CloudFront Overview, CloudFront with S3 Hands On.
- CloudFront ALB/EC2 as an Origin, Geo Restriction, Cache Invalidation.
- AWS Global Accelerator Overview and Hands On.
- Completed the CloudFront & AWS Global Accelerator Quiz (5 questions).

**What This Means**
This was by far the highest-volume day so far, closing out the database fundamentals section and pushing all the way through DNS, classic architecture patterns, and a very deep dive into Amazon S3 across three dedicated sections plus CDN/global routing. S3 alone spans four sections in this course, which reflects how heavily SAA-C03 weights storage architecture, security, and performance decisions.

> **What I understood**
> - RDS, Aurora, and ElastiCache each solve different reliability and performance needs, and the exam tests exactly when to choose which.
> - Route 53 routing policies (weighted, latency, failover, geolocation, geoproximity) are architectural decisions, not just DNS trivia.
> - S3 is disproportionately weighted in this course across four sections, matching how central Storage is to the SAA-C03 exam.
> - CloudFront and Global Accelerator solve different problems — caching/CDN vs. global network-layer routing — and shouldn't be confused.

**Result**

Six sections completed in one day (RDS/Aurora/ElastiCache, Route 53, Classic Solutions Architecture Discussions, S3 Introduction, Advanced S3, S3 Security) plus CloudFront & Global Accelerator, with every section quiz completed along the way.

---

## August 6, 2026

**SAA-C03 Exam Prep | Day 7 · Finishing EC2 Storage and Advancing Through ELB & ASG**

Today I continued through the Maarek SAA-C03 course and made strong progress across EC2 storage, high availability, and scaling topics. I officially returned from vacation and am back in Cologne, which means starting tomorrow I can increase the study volume again and move through the course with more intensity.

**What I Covered**

*Section 7 – EC2 Instance Storage:*
- EBS Overview and EBS Hands On.
- EBS Snapshots and EBS Snapshots Hands On.
- AMI Overview and AMI Hands On.
- EC2 Instance Store.
- EBS Volume Types.
- EBS Multi-Attach.
- EBS Encryption.
- Amazon EFS and Amazon EFS Hands On.
- EFS vs EBS.
- EBS & EFS Section Cleanup.
- Reached the EC2 Data Management Quiz.

*Section 8 – High Availability and Scalability: ELB & ASG:*
- High Availability and Scalability.
- Elastic Load Balancing Overview.
- Application Load Balancer (ALB).
- Application Load Balancer Hands On Part 1 and Part 2.
- Network Load Balancer (NLB) and NLB Hands On.
- Gateway Load Balancer (GWLB).
- Sticky Sessions.
- Cross Zone Load Balancing.
- SSL Certificates and SSL Certificates Hands On.
- Connection Draining.
- Auto Scaling Groups Overview.
- Auto Scaling Groups Hands On.
- Auto Scaling Groups Scaling Policies.
- Auto Scaling Groups Scaling Policies Hands On.
- Reached the High Availability & Scalability Quiz.

**What This Means**

This was one of the most relevant study days so far because it directly targeted two of my biggest weakness clusters from the three baseline practice exams: Compute and Storage. EBS, EFS, AMIs, load balancers, and Auto Scaling are core SAA-C03 building blocks, so getting through these sections gives me more of the infrastructure-level thinking that the exam has clearly been demanding from the start.

> **What I understood**
> - EBS, EFS, and Instance Store each serve a fundamentally different access pattern and need to be chosen based on the specific use case, not interchangeably.
> - ALB, NLB, and GWLB are not interchangeable either — each targets a different layer and traffic type, and the exam tests precisely these distinctions.
> - Auto Scaling policies (scheduled, target tracking, step scaling) are one of my confirmed weak spots from the baseline, so working through them in the course is directly closing that gap.
> - Being back in Cologne means the next phase can have the consistency and volume SAA-C03 actually requires to get through the remaining sections cleanly.

**Result**

Section 7 effectively completed, Section 8 advanced through load balancers and Auto Scaling, and from tomorrow onward the study pace increases again now that the România vacation is officially over.

---

## August 5, 2026

**SAA-C03 Exam Prep | Day 6 · Completing EC2 Fundamentals & Advancing into EC2 Associate Level**

Today I continued through the Maarek SAA-C03 course, finishing Section 5 – EC2 Fundamentals entirely and progressing well into Section 6 – EC2 Solutions Architect Associate Level.

**What I Covered**

*Section 5 – EC2 Fundamentals (completed):*
- AWS Budget Setup, EC2 Basics, and creating an EC2 instance with EC2 User Data to serve a website (hands-on).
- EC2 Instance Types Basics.
- Security Groups & Classic Ports Overview, plus a hands-on lab.
- SSH Overview, and SSH connection walkthroughs for Linux/Mac, Windows, and Windows 10.
- SSH Troubleshooting (article).
- EC2 Instance Connect and EC2 Instance Roles Demo.
- EC2 Instance Purchasing Options (On-Demand, Reserved, Spot, etc.).

*Section 6 – EC2 - Solutions Architect Associate Level (in progress):*
- Private vs Public vs Elastic IP, including the hands-on lab.
- EC2 Placement Groups, plus hands-on.
- Elastic Network Interfaces (ENI) — overview, hands-on, and extra reading.
- EC2 Hibernate, plus hands-on.
- Reached the EC2 SAA Level Quiz (5 questions) at the end of the section.

**What This Means**

This was a dense, practical day covering the full EC2 lifecycle: from basic instance creation and SSH access through to associate-level architecture concepts like IP addressing strategy, placement groups for performance/compliance, and ENIs for advanced networking setups. Since Compute has consistently been one of my weakest domains across all three baseline practice exams, this section is directly closing one of my highest-priority gaps.

> **What I understood**
> - EC2 fundamentals (instance types, security groups, SSH access, purchasing options) form the base layer that all associate-level compute concepts build on.
> - Private vs. Public vs. Elastic IP choices are a recurring architectural decision, not just a networking detail.
> - Placement Groups and ENIs address specific performance, resilience, and compliance requirements rather than being general-purpose defaults.
> - Compute is one of my confirmed baseline weaknesses, so this section is directly targeted rework, not just course progression.

**Result**

Section 5 (EC2 Fundamentals) completed in full; Section 6 (EC2 - Solutions Architect Associate Level) advanced through lesson 55, with the EC2 SAA Level Quiz.

---

## August 4, 2026

**SAA-C03 Exam Prep | Day 5 · Course Start — IAM & AWS CLI Section**

Today I watched through an entire section of Stephane Maarek's course from the beach at Olimp, Romania — a fitting contrast between coastal downtime and dense IAM content.

**What I Covered**

I completed Section 4 – IAM & AWS CLI in full, from the introduction through the hands-on labs and the section quiz. The lessons covered:

- IAM fundamentals: Users, Groups, Policies, and how Root accounts should never be used or shared.
- Groups only contain Users, not other Groups, and Users can belong to multiple Groups at once.
- Hands-on labs for IAM Users & Groups, IAM Policies, and IAM MFA setup.
- AWS Access Keys, CLI, and SDK setup across Windows, Mac OS X, and Linux.
- AWS CloudShell as a browser-based CLI alternative, plus its Region availability constraints.
- IAM Roles for AWS services and their hands-on configuration.
- IAM Security Tools and IAM Best Practices, closing out with an IAM & AWS CLI quiz (9 questions).

**What This Means**

This section builds the identity and access foundation that underpins almost every other AWS service tested on SAA-C03, so getting IAM Users, Groups, Policies, and Roles solid early is a good structural start before moving into networking and compute, which remain my weakest baseline areas.

> **What I understood**
> - IAM is the identity layer that every other AWS service and exam domain builds on top of.
> - Groups only ever contain Users, never other Groups — a small but exam-relevant detail.
> - CLI/SDK setup and CloudShell give practical alternatives to console-based work, each with their own constraints.
> - Starting the course with IAM was the right structural choice before tackling my weaker Networking and Compute domains.

**Result**

Section 4 (IAM & AWS CLI) of the Maarek SAA-C03 course completed, including hands-on labs and the section quiz.

---

## August 3, 2026

**SAA-C03 Exam Prep | Day 4 · Course Decision After 3-Exam Baseline**

Today was mostly travel, driving from Balea Lac down to Mamaia, Constanța on the Black Sea coast, but I used the downtime to make a key decision about my SAA-C03 preparation path.

**Decision**

After mapping three full baseline practice exams (41%, 46%, 33% correct), I've decided to commit to Stephane Maarek's "Ultimate AWS Certified Solutions Architect Associate" course as my structured path forward for SAA-C03. It's the most established SAA-C03 prep course on the market, with roughly 27 hours of video, hands-on labs, over 800 slides, and a full practice exam, and it's built specifically around the architectural depth this certification demands.

**Why This Makes Sense**

My hope was that DEA-C01 and CLF-C02 knowledge would carry over significantly, but the three-exam baseline made it clear that SAA-C03 is a fundamentally different exam with a different approach. It requires deep AWS cloud architecture thinking rather than data-platform-centric reasoning, and the weakest domains from my baseline (Networking, Compute, Database) are exactly the architecture-heavy areas this course is structured to build up systematically. The course covers VPC networking, compute scaling design, database architecture trade-offs, security, and the AWS Well-Architected Framework in the depth needed to actually close these gaps.

**What This Means**

> - Self-study through practice exams alone wasn't sufficient to close the architectural depth gap.
> - The Maarek course is widely regarded as the de facto standard for SAA-C03 preparation, with a 4.7 rating across hundreds of thousands of reviews.
> - My plan: work through the course systematically, prioritizing Networking, Compute, and Database sections first based on my baseline weaknesses.

**Result**

Committed to the Stephane Maarek SAA-C03 course as the structured study path, informed directly by the combined weakness mapping from Practice Exams 1–3.

---

## August 2, 2026

**SAA-C03 Exam Prep | Day 3 · Practice Exam 3 and Full 3-Exam Priority Mapping**

Today I finished the third and final SAA-C03 mapping practice exam, this time from the top of the Transfagarasan near Balea Lac in Romania, and the view genuinely stole focus from the questions. The result was **33% correct (22/65)**, the lowest of the three baseline exams, with Networking & Content Delivery scoring only 22% correct across 18 questions, making it the single largest and weakest domain overall.

**Result Overview — All Three Exams (% Correct)**

| Topic Area | Exam 1 | Exam 2 | Exam 3 |
|---|---|---|---|
| Networking & Content Delivery | 55% | 58% | 22% |
| Compute | 42% | 36% | 36% |
| Database | 33% | 58% | 25% |
| Security, Identity & Compliance | 40% | 22% | 50% |
| Storage | 44% | 44% | 41% |
| Application Integration | 29% | 0% | 67% |
| Migration & Transfer | 0% | 100% | 100% |
| Management & Governance | 75% | 0% | 100% |

**Combined Priority List (All 3 Exams)**

1. Networking & Content Delivery — largest and now weakest domain overall.
2. Compute — consistently around 36% correct across all three exams.
3. Database — unstable, weakest in the most recent exam.
4. Security, Identity & Compliance — fluctuating, never reliably passed.
5. Storage — consistently medium-weak.
6. Application Integration — highly volatile between exams.
7. Migration & Transfer, Analytics, Management & Governance — lowest priority, either consistently strong or too few questions to be statistically meaningful.

**What I Understood**

My hope was that DEA-C01 and CLF-C02 knowledge would carry over significantly into SAA-C03, but across all three baseline exams it's clear that SAA-C03 is a fundamentally different exam with a completely different approach. It tests deep AWS cloud architecture thinking, infrastructure trade-offs, and design reasoning rather than the data-platform-centric knowledge that DEA-C01 rewarded, and this gap shows up hardest in Networking, Compute, and Database, which are architecture-heavy domains by nature. Based on this full three-exam overview, I've concluded that self-study alone isn't going to close this gap efficiently, and I need a structured SAA-C03 course to properly rebuild the architectural mental models this exam actually demands.

> **What I understood**
> - SAA-C03 rewards architecture and trade-off reasoning, not data-platform knowledge like DEA-C01 did.
> - Networking, Compute, and Database are consistently the weakest domains across all three baseline exams.
> - Fluctuating results in Security and Application Integration point to unstable, shallow understanding rather than real mastery.
> - Self-study alone is not sufficient here; a structured course is needed to rebuild the correct mental models.

**Result**

Three-exam baseline mapping complete: 41%, 46%, 33% correct respectively, with Networking, Compute, and Database confirmed as the top rework priorities before moving into structured course-based study.

---

## August 1, 2026

**SAA-C03 Exam Prep | Day 2 · Practice Exam 2/3 Result and Combined Weakness Picture**

Today I completed the second SAA-C03 practice exam and scored **46% correct (30/65)**, a slight improvement over Exam 1, but Security, Compute, and Storage remain clearly the biggest problem areas.

**Result Overview — Practice Exam 2/3**

| Topic Area | Questions | Correct | Wrong |
|---|---|---|---|
| Migration & Transfer | 1 | 100% | 0% |
| Application Integration | 1 | 0% | 100% |
| Analytics | 1 | 100% | 0% |
| Networking & Content Delivery | 12 | 58% | 42% |
| Database | 12 | 58% | 42% |
| Storage | 18 | 44% | 56% |
| Compute | 11 | 36% | 64% |
| Security, Identity & Compliance | 9 | 22% | 78% |

Total: 46% correct, 1h 51m test time, August 1, 2026.

**What Stands Out**

- Security is clearly the weakest area in this exam with a 78% error rate, with repeated mistakes on permissions boundaries, Security Lake, PrivateLink, presigned URLs, and encryption strategies.
- Storage remains the largest topic block with 18 questions and still shows gaps around FSx variants (Lustre vs. Windows File Server), lifecycle policies, and EBS/EFS/S3 decisions.
- Compute also has a high error rate at 64%, mainly around Auto Scaling strategies, ECS/EKS decisions, and scaling based on SQS queue length.
- Database and Networking improved moderately to 58% correct each, but are not yet reliable.
- Migration & Transfer, Application Integration, and Analytics each had only one question, so these results are not statistically meaningful and should not be overweighted.

**Rework Priority for Exam 2/3**

1. Security, Identity & Compliance (78% wrong, biggest gap): IAM permissions boundaries, Security Lake, PrivateLink, Secrets Manager vs. Parameter Store, S3 encryption options.
2. Compute (64% wrong, 11 questions): Auto Scaling (scheduled vs. target tracking), ECS/EKS networking and IAM design, SQS-based scaling.
3. Storage (56% wrong, largest topic block with 18 questions): FSx variants, lifecycle transitions, EBS vs. EFS vs. S3 by use case.
4. Networking & Content Delivery (42% wrong): Transit Gateway, Direct Connect resilience, VPC endpoints.
5. Database (42% wrong): Aurora endpoints (custom/reader/writer), RDS Proxy, backup strategies.

**Combined Picture from Exam 1 + Exam 2**

Migration & Transfer looks strong in Exam 2, but that is only because it had a single question, so it should not be treated as a confirmed strength. Security is now a consistently weak area across both exams, and the same is true for Compute and Storage — these three are the real core topics to prioritize before Practice Exam 3.

> **What I understood**
> - A single improvement in overall score does not mean the weak areas have actually closed; Security got worse relative to Exam 1.
> - Topics with very few questions in an exam can create misleading signals of strength or weakness.
> - Security, Compute, and Storage are now confirmed as the persistent weak areas across two exams, not one-off mistakes.
> - The rework plan should now focus on these three areas specifically before attempting Exam 3.

---

## July 31, 2026

**SAA-C03 Exam Prep | Day 1 · Practice Exam 1 Baseline and Priority Mapping**

Today I finished the first SAA-C03 practice exam and used it as a pure knowledge map rather than as a final judgment. The result was **41% correct (27/65)**, which shows that I already have some transfer from DEA-C01, but SAA-C03 clearly tests a different set of architectural decisions and trade-offs.

**Result Overview**

| Topic Area | Questions | Correct | Wrong |
|---|---|---|---|
| Migration & Transfer | 4 | 0% | 100% |
| Management & Governance | 4 | 75% | 25% |
| Networking & Content Delivery | 11 | 55% | 45% |
| Analytics | 4 | 50% | 50% |
| Compute | 12 | 42% | 58% |
| Storage | 9 | 44% | 56% |
| Security, Identity & Compliance | 5 | 40% | 60% |
| Database | 9 | 33% | 67% |
| Application Integration | 7 | 29% | 71% |

Total: 41% correct, 1h 24m test time.

**What This Means**

- Migration & Transfer did not come out as a strength in this exam, so it should not be treated as a confirmed strong area from this result.
- The biggest gaps are Application Integration, Database, and Security, which are exactly the areas where SAA-C03 is about different use-case decisions, not just broader versions of the same topics.
- Compute also needs priority because it had the largest question weight in the exam.
- This first exam is useful as a baseline for targeted study, not as a final performance verdict.

**Rework Priority**

1. Application Integration: SQS, SNS, EventBridge, Kinesis decisions, pub/sub patterns, queue prioritization.
2. Database: Aurora Global Database, Read Replicas, RDS encryption migration, multi-region database strategies.
3. Security, Identity & Compliance: IAM Roles Anywhere, SCPs, Tag Policies, cross-account access, PrivateLink.
4. Storage: EFS vs. FSx vs. Storage Gateway, EBS types, IOPS sizing.
5. Compute: EKS, ECS, Fargate decisions, Auto Scaling, EC2 vs. container vs. serverless trade-offs.

Networking & Content Delivery is already above 50% correct, so it only needs targeted cleanup. Analytics and Management & Governance are moderate or low-priority refresh areas. Migration & Transfer should be revisited only as needed, but it is not the area to prioritize from this exam.

**Result**

The first practice exam worked exactly as intended: it mapped out where the real SAA-C03 gaps are and where DEA-C01 knowledge does not transfer as cleanly. The next two practice exams will provide more evidence, and only after all three will I draw the final conclusion and start the targeted rework phase.

> **What I understood**
> - SAA-C03 is a different exam with different architectural choices compared to DEA-C01.
> - A practice exam is most valuable when used as a diagnostic tool, not as a final scorecard.
> - Application Integration, Database, Security, and Compute are the highest-value areas to revisit first.
> - My migration background is not the main story here; architectural reasoning still needs sharpening.

---

## July 30, 2026

**Month 4 · Officially Finished + Month 4 project uploaded**

Today I learned that finishing a project is often less about writing the last line of code and more about closing all the loose ends around it. The big takeaway from today was that my Month 4 project is truly finished now: the Kafka + Airflow event-stream pipeline works, the validation and metric layers behave as expected, and the project can be treated as the official Month 4 proof point in my roadmap.

I also learned how important it is to clean up the repository before publishing. I spent time adjusting the GitHub structure, removing unnecessary empty folders, and making the project look like a deliberate final version rather than a raw work-in-progress. That matters because a good GitHub repo is not just about working code — it is also about readability, structure, and how clearly the project communicates what it is.

A big technical lesson today was related to Docker and Airflow state. I hit an authentication problem during `airflow-init` because the Postgres volume still contained old state, and the fix was to reset the stack with `docker compose down -v` so the metadata database could be rebuilt cleanly. After that, the initialization succeeded, which reminded me again that containerized data projects often fail because of persistent state rather than because the code itself is wrong.

Another useful lesson was that `airflow tasks test` is extremely valuable as a quick verification step. Once the environment was clean again, I used it to confirm that the `create_tables` task worked before trusting the full pipeline run. That gave me confidence that the DAG import, SQL loading, and database connectivity were all healthy before I moved on to the rest of the pipeline.

From a project perspective, today was a strong closing day. I manually prepared the project for GitHub, restructured the repository layout, validated the pipeline end to end, and treated the project as the finished Month 4 milestone. That also means the transition into Month 5 is now clean: Month 4 is done, the public project exists, and the next focus can move fully toward Feast and the feature store direction.

> **What I understood**
> - Finishing a data infrastructure project means closing the environment, repository, and validation gaps too, not just the code gaps.
> - Persistent Docker state can cause misleading Airflow errors even when the code is fine.
> - `airflow tasks test` is a fast, practical confidence check before trusting the full DAG run.
> - Repo cleanup is part of shipping a project because presentation communicates engineering maturity.



---

## July 29, 2026

**Event Stream Pipeline · Full Reset, Docker Compose Debugging & End-to-End Recovery**

Today I spent more than 11 hours working on my event-stream pipeline project and started the entire setup from scratch in a practical way. The main focus was debugging Docker Compose, environment variables, a wrong Postgres password lingering in the shell environment, and a persisted Postgres volume that had credential issues.

**What I Debugged**

- Built the complete local stack from scratch! 
- Tracked down a stale `POSTGRES_PASSWORD=airflow_secure_pwd` shell variable that was overriding the `.env` value
- Learned that `docker compose down` does not remove named volumes, while `docker compose down -v` removes volumes and therefore also old data and Kafka topics
- Used `down -v --remove-orphans` to fully clean the environment before bringing the stack back up again

**What I Learned**

- Shell variables can override values from `.env`, so a local shell can silently keep the wrong credentials active
- Persisted Docker volumes can preserve old database state long after the config file has changed
- A clean reset is sometimes faster and safer than trying to salvage a broken dev environment
- Infrastructure debugging is part of the project itself, not just an annoyance around the project

**What Worked**

- Postgres was freshly initialized after the cleanup
- The Airflow database migration completed successfully
- The `event_stream_pipeline` DAG ran without errors
- I was able to produce an event into Kafka and verify that the DAG consumed it correctly
- The raw record appeared in `raw_events` in Postgres, confirming the full end-to-end flow

**Result**

Today was a hard debugging day, but also a very productive learning day. The project is now built on a clean foundation, and I understand the interaction between Docker Compose, volumes, environment variables, Airflow, Kafka, and Postgres much more deeply.

> **What I understood**
> - `docker compose down` and `docker compose down -v` have very different effects, especially when persistent state is involved
> - Shell environment variables can override `.env` values and cause confusing credential bugs
> - Seeing the full event flow work again proved that the pipeline is now based on a much more solid foundation

---

## July 28, 2026

**Apache Airflow · Assets, Executors, Task Groups, XCom & Branching**

Second Airflow day with a focus on advanced concepts: data-driven scheduling via assets, the three executor architectures, task organization, and data exchange between tasks.

**Assets as Data-Driven Scheduling**

- Understood assets via the `@asset` decorator: an asset (e.g. `user`) encapsulates an external data source with a URI and schedule, and automatically pushes its result as an XCom
- Learned asset chaining — a second asset (`user_location`) can set `schedule=user` and gets triggered automatically once the source asset is materialized, including `xcom_pull` with `include_prior_dates=True`
- Learned `@asset.multi` with multiple outlets to produce several downstream assets (`user_location`, `user_login`) from one asset at once, plus the `airflow assets materialize` CLI command for manual triggering

**The Three Executor Types**

| Executor | How It Works | Use Case |
|---|---|---|
| SequentialExecutor | Runs exactly one task at a time, uses SQLite | Debugging, default on first install |
| LocalExecutor | Runs multiple tasks in parallel on one machine | Small to medium setups, easy to configure |
| CeleryExecutor | Distributes tasks via a broker (Redis) and result backend to multiple worker nodes | Production scaling across multiple machines |

- Understood the SQLite limitation: only one writer at a time, which is why it is not compatible with the Local or Celery executor, confirmed by quiz
- Practically set up Celery queues with dedicated worker pools (`high_cpu`, `ml_model`, `default`) to route tasks by resource need, and learned monitoring via Flower
- Internalized key concurrency parameters: `parallelism` (max tasks per scheduler, default 32), `max_active_tasks_per_dag` (default 16), and `max_active_runs_per_dag` (default 16)

**Task Groups for DAG Organization**

- Used task groups with `@task_group` to visually bundle related tasks and apply `default_args` (e.g. `retries`) to a group instead of the whole DAG
- Built nested task groups and understood how values are passed between groups and individual tasks via parameters

**XCom and Branching**

- Fully worked through XCom mechanics: `xcom_push`/`xcom_pull` for explicit data exchange, plus implicit passing of return values via the TaskFlow API (`val = t1(); t2(val)`)
- Implemented branching with `@task.branch`: depending on the return value, only one path executes while the other is automatically marked "skipped," clearly visible in the UI
- Learned `@task.sql` as a specialized SQL task decorator that dynamically generates SQL strings from Python code and executes them via `SQLExecuteQueryOperator`

**Custom Provider SDK**

As the most advanced point of the day, I built a small custom SDK (`my-sdk`) with its own `@task.sql` decorator and integrated it into an Airflow instance via `pyproject.toml` and a custom Dockerfile — an important step toward extensibility and platform engineering.

> **What I understood**
> - Assets shift scheduling from purely time-based to data-driven, which is a much more natural model for real pipelines
> - Choosing the right executor is an infrastructure decision, not a code decision, and directly determines how far a setup can scale
> - Task groups and nested groups are what keep large DAGs readable and maintainable as complexity grows
> - Building a custom provider SDK is the first real platform-engineering move, since it turns Airflow into something extensible for a team rather than just a personal tool

---

## July 27, 2026

**Apache Airflow · Fundamentals, Architecture & First Practical DAG**

Today was my first real contact with Apache Airflow: why it exists, all core components, architecture variants, and a complete practical example (the user_processing DAG) with an API sensor, PostgreSQL, and CSV export.

**Why Airflow and What It Delivers**

- Internalized the four core benefits: organization (controlling task order and timing), visibility (a dashboard for all workflows), flexibility/scalability (from simple queries to ML training), and extensibility via provider packages.
- Clearly separated what Airflow is NOT: not a data-processing framework, not a real-time streaming solution, not a data storage system — so it doesn't fit high-frequency sub-minute scheduling or direct bulk data processing.
- Understood Airflow explicitly as an orchestrator rather than a processing engine, which cleanly separates it from Kafka and Spark from the last few weeks.

**Core Components in Detail**

- Worked through seven core components: Metadata Database, Scheduler, DAG File Processor, Executor, API Server, Worker, Queue, and Triggerer (manages deferrable tasks waiting on external events).
- Compared single-node vs. multi-node architecture: single-node is simple but not scalable, while multi-node distributes scheduler, worker, and API server across multiple machines for scalability and fault tolerance, at the cost of setup complexity.

**Core Concepts: DAG, Operator, Task, Workflow**

- Understood a DAG as an acyclic task structure — cycles are explicitly not allowed, confirmed via quiz.
- Grasped the operator as the blueprint for a single task, with task/task instance as the concrete execution of an operator at a specific point in time.
- Learned the important standard operators: PythonOperator, BashOperator, SQLExecuteQueryOperator, FileSensor, plus S3KeySensor and HttpSensor from the Astronomer Registry.
- Correctly understood task dependencies both via `set_upstream`/`set_downstream` and via bitshift operators (`>>`, `<<`), confirmed by quiz.
- Internalized the sensor concept: a long-running task that waits for an external event at fixed intervals via a poke function, e.g. `@task.sensor` with `PokeReturnValue`.

**Practical Example: user_processing DAG**

- Built a complete pipeline: `create_table` (SQLExecuteQueryOperator against PostgreSQL) → `is_api_available` (sensor on an external API) → `extract_user` (PythonOperator/TaskFlow) → `process_user` (CSV creation) → `store_user` (PostgresHook with `copy_expert` for bulk insert).
- Learned the TaskFlow API with `@dag` and `@task` decorators as an alternative to classic operator instances, including implicit data passing between tasks without manual XCom handling.
- Correctly set up Airflow connections (e.g. `postgres`) and provider packages (`apache-airflow-providers-postgres`), and tested individual tasks in isolation via `airflow tasks test`.
- First contact with assets/datasets: understood how one DAG (e.g. `daily_report`) produces an asset via outlets and a second DAG (`monthly_report`) listens to it and gets triggered automatically.

**Result**

A very dense first day: solid architecture understanding plus a fully functional end-to-end DAG example with a real database connection.

> **What I understood**
> - Airflow is an orchestrator, not a processing engine, which makes its role next to Spark and Kafka very clear.
> - The core components (scheduler, executor, worker, triggerer) each solve a distinct part of reliably running scheduled workflows.
> - The TaskFlow API removes a lot of boilerplate compared to classic operator instances, especially around passing data between tasks.
> - Sensors and deferrable tasks are the mechanism for waiting on external events without wasting resources.

---

## July 26, 2026

**Kafka · Real-World Case Studies, Enterprise Admin & Advanced Topic Configurations** 

Today I worked through the final three sections of the Kafka course: real-world case studies for system-design thinking, enterprise admin fundamentals, and deep internal topic behavior. This officially completes the full Kafka beginners course, from producer basics all the way to enterprise administration. 

**Real-World Case Studies**

- Went through four architecture patterns with Kafka as the backbone: GetTaxi (IoT/position tracking using Kafka Streams for surge pricing), MySocialMedia (CQRS pattern with separated command/query paths for posts, likes, and comments), MyBank (CDC via Debezium combined with Kafka Streams for real-time alerts), and logging/metrics aggregation plus big-data ingestion as a "speed layer" in front of batch systems. 
- Core design heuristic: topic key choice (e.g. user_id, post_id) and partition count need to be planned correctly early, since both are very hard to change safely later. 
- Understood why state changes in event streams should be modeled as events (e.g. "User X liked Post Y at time Z") instead of as raw state. 

**Kafka in the Enterprise for Admins**

- Learned the most important monitoring metrics: under-replicated partitions, request handler utilization, and request timing, exposed via JMX and typically visualized in Prometheus, Datadog, or ELK. 
- Internalized the security pillars: encryption (SSL between client and broker), authentication (SSL certificates, SASL/PLAINTEXT, SASL/SCRAM, Kerberos, OAuth), and authorization via ACLs. 
- Understood advertised listeners in detail: why misconfigured private/public IPs or localhost settings can prevent clients outside the network from reaching the broker. 
- Compared multi-cluster replication strategies: active/passive (simple, but no clean failover) vs. active/active (better latency and redundancy, but conflict risk with asynchronous writes). 

**Advanced Topic Configurations**

- Understood segments and their two indexes (offset-to-position, timestamp-to-offset), along with the `log.segment.bytes` and `log.segment.ms` levers. 
- Clearly distinguished the two cleanup policies: `delete` (default, time/size based) vs. `compact` (keeps only the latest value per key, used for example in `__consumer_offsets`). 
- Traced log compaction practically through an employee-salary topic: only the last salary value per employee key survives compaction, order is preserved, and deleted records remain visible for `delete.retention.ms`. 
- Understood unclean leader election as a tradeoff between availability and data loss when all in-sync replicas are offline. 
- Internalized two strategies for large messages (>1MB): external storage (S3/HDFS) with a reference in Kafka vs. directly raising `message.max.bytes`, `replica.fetch.max.bytes`, `max.partition.fetch.bytes`, and `max.request.size`. 

**Result**

This completes the entire Kafka course, from producer basics to enterprise administration — a very solid foundation for the Month 4 streaming-pipeline project in the roadmap. 

> **What I understood**
> - Topic key and partition design decisions are effectively permanent, so system design thinking has to happen before the first record is written. 
> - Enterprise Kafka is as much about monitoring, security, and multi-cluster strategy as it is about producers and consumers. 
> - Log compaction and segment internals explain a lot of Kafka's "magic" behavior, like how `__consumer_offsets` stays efficient at scale. 
> - Finishing the full course from basics to admin-level topics closes the loop needed before starting the actual streaming pipeline project. 

---

## July 25, 2026

**Kafka · OpenSearch Consumer, Delivery Semantics & Extended APIs**

Today I completed OpenSearch Consumer and Advanced Consumer Configurations and Kafka Extended APIs. It was an especially dense day with a very direct connection to the streaming-pipeline direction of the roadmap.

**OpenSearch Consumer Implementation**

- OpenSearch cluster set up with Docker Compose (`opensearch` and `opensearch-dashboards`), including access to the Dev Tools console
- `OpenSearchConsumer` project built with the Kafka client and the OpenSearch REST High Level Client, including handling for both secured and unsecured REST clients
- Wikimedia index created programmatically in OpenSearch and individual Kafka records indexed via `IndexRequest`

**Idempotence and Delivery Semantics**

- Compared two idempotence strategies for the consumer: IDs based on Kafka coordinates (`topic_partition_offset`) versus IDs extracted from the JSON payload itself; the payload-based approach prevents duplicates even across consumer restarts over multiple runs
- Fully internalized the three delivery semantics: at-most-once (commit offset before processing, data loss possible), at-least-once (commit offset after processing, duplicates possible, so idempotence is needed), exactly-once (only with the Transactional API or an idempotent consumer)
- Reinforced that at-least-once plus idempotent processing is the standard recommendation for most real-world applications

**Offset Commit Strategies and Batching**

- Understood auto-commit behavior: with `enable.auto.commit=true`, offsets are committed every `auto.commit.interval.ms` on the next `.poll()`, which can lead to data loss if processing has not finished before the next poll
- Implemented manual offset committing with `consumer.commitSync()` after a successful bulk insert, including batching multiple records into one `BulkRequest` instead of sending each record individually
- Understood `auto.offset.reset` behavior for `latest`, `earliest`, and `none`

**Kafka Extended APIs**

- Understood Kafka Connect as the high-level API for source and sink integrations, solving External Source → Kafka and Kafka → External Sink without custom code, with built-in fault tolerance, idempotence, and scaling
- Connected a Kafka Connect Wikimedia source and ElasticSearch sink in practice and configured them via Connect Standalone properties
- Learned Kafka Streams as a Java library for Kafka → Kafka transformations and built three own stream processors: bot-vs-human counter, website counter with one-minute time windowing, and an event-count timeseries with 10-second windows
- Understood the core Kafka Streams model: one-record-at-a-time processing, exactly-once capable, no separate cluster required, runs as a normal Java application

**Schema Registry**

- Understood the core problem without Schema Registry: Kafka only handles bytes without validation, so producer schema changes can silently break consumers
- Internalized the role of Schema Registry: producers register schemas, Kafka validates via Avro, consumers fetch the schema for deserialization; supports backward, forward, and full compatibility
- Saw schema evolution demonstrated live in Conduktor: from one field (`f1`) to two fields (`f1`, `f2`), including how incompatible messages are rejected by the schema rules

**Result**

This completes both the practical producer/consumer reliability side and the high-level ecosystem overview across Connect, Streams, and Schema Registry. That is exactly the foundation this part of Month 4 is supposed to build for the streaming-pipeline project.

> **What I understood**
> - Reliability in Kafka is not only about the producer; the consumer side matters just as much through offset strategy, batching, and idempotent writes
> - At-least-once plus idempotent processing is the practical default because it balances correctness and operational simplicity
> - Kafka Connect, Streams, and Schema Registry form the real ecosystem layer that turns Kafka from a log into a platform
> - Today was the first full view of how a production-style Kafka pipeline is assembled end to end

---

## July 24, 2026

**Kafka · Real-World Wikimedia Producer & Advanced Producer Configurations**

Today I worked through sections 10 and 11 of the Kafka course: from the real-world project concept through a complete Wikimedia producer to the critical producer reliability settings. This was exactly the part I expected to be most relevant to my streaming pipeline goal.

**Real-World Project**

- Target architecture understood: Wikimedia Recent-Change stream → Kafka producer → Kafka topic → consumer → OpenSearch
- Docker Compose setup with ZooKeeper and a Kafka broker configured (KRaft-adjacent Confluent images, ports, listener config)
- Java project structure with Gradle set up for the Wikimedia producer, including OkHttp3 and okhttp-eventsource as dependencies for the SSE stream

**Wikimedia Producer Implementation**

- Implemented `WikimediaChangeHandler` as an `EventHandler` reacting to the SSE stream and sending every message asynchronously via `kafkaProducer.send()` to the `wikimedia.recentchange` topic
- Understood that the event stream runs on its own thread (`eventSource.start()`) while the producer keeps running in the background and the main thread blocks
- Ran the producer live against real Wikimedia traffic and verified messages arriving in the topic via the Conduktor Console UI

**Producer Acknowledgements Deep Dive**

- Fully internalized the three acks levels: `acks=0` (no waiting, highest throughput, data loss possible), `acks=1` (only the leader confirms, limited loss possible), `acks=all` (leader plus ISR confirm, no loss)
- Understood `min.insync.replicas` as the lever between availability and durability: with `acks=all`, RF=3, and `min.insync.replicas=2`, exactly one broker can fail without write operations failing
- Took away the rule of thumb: `acks=all` combined with `min.insync.replicas=2` is the most common compromise between resilience and availability

**Producer Retries and Idempotence**

- Understood why retries without an idempotent producer can cause reordering under parallel in-flight processing, especially relevant for key-based ordering
- Learned `delivery.timeout.ms` as the overarching timeout budget that wraps `linger.ms`, `retries`, and `request.timeout.ms`
- Internalized the idempotent producer as the Kafka 3.0 standard: prevents duplicates from network errors via server-side duplicate detection, automatically combining `acks=all`, high retries, and controlled in-flight requests
- Worked fully through the safe-producer summary: `acks=all`, `min.insync.replicas=2`, `enable.idempotence=true`, `retries=MAX_INT`, `delivery.timeout.ms=120000`, `max.in.flight.requests.per.connection=5`

**Performance Tuning**

- Understood message compression: snappy/lz4 as a good tradeoff between CPU cost and compression ratio, more effective with larger batches
- Internalized `linger.ms` and `batch.size` as the levers for throughput vs. latency, applied practically in the high-throughput producer demo with snappy, a 20ms linger, and a 32KB batch size
- Compared default partitioner behavior: round-robin (Kafka ≤2.3) vs. sticky partitioner (Kafka ≥2.4), and why sticky partitioning lowers p99 latency through larger batches
- Understood `max.block.ms` and `buffer.memory` as the backpressure mechanism when the producer produces faster than the broker can absorb

**Result**

Completed the "Quiz on Producer Configurations" with 6 out of 6 correct answers.

> **What I understood**
> - Reliability in Kafka is a tunable spectrum, not a fixed guarantee, and acks plus min.insync.replicas define exactly where a system sits on that spectrum
> - Idempotent producers solve a real correctness problem, not just a convenience issue, once retries and parallel in-flight requests are in play
> - Throughput and latency tuning (batching, linger, compression, sticky partitioning) are concrete, measurable levers, not vague performance advice
> - The Wikimedia producer made all of these settings feel like production decisions instead of abstract configuration flags

---

## July 23, 2026

**Kafka · Java Producer & Consumer API**

Today I worked through the Java programming part of the Kafka course and moved from project setup to the actual producer and consumer APIs. The focus was never really Java syntax itself, but the transferable Kafka logic behind the examples, which made the material feel directly relevant to the streaming layer I want to build later.

**Producer side**

- Kafka project set up with Gradle and the first Java producer implemented
- Producer callbacks learned as asynchronous confirmations that reveal which partition and offset a message was actually written to
- Producer with keys implemented, reinforcing that a key is consistently hashed to the same partition and preserves ordering for related events

**Consumer side**

- Java consumer implemented and the pull model for reading from partitions understood
- Graceful shutdown covered so the consumer can stop cleanly without losing processing state
- Consumer behavior inside a consumer group explored, including exclusive partition assignment per group member
- Incremental cooperative rebalancing and static group membership reviewed as modern strategies that cause less interruption than classic rebalancing
- Auto offset commit behavior understood, including when offsets are committed automatically and why that matters for delivery semantics

**Result**

The chapter "Kafka Java Programming 101" is now fully complete, including the final quiz with 6 out of 6 correct answers. The next section in the course is already the "Kafka Real World Project", which moves from isolated examples into a connected, realistic use case.

> **What I understood**
> - Kafka producers are not just about sending records; callbacks and keys control observability, partitioning, and ordering.
> - Consumer groups are the core scaling mechanism, and rebalancing behavior directly affects stability.
> - Auto commit is convenient, but it also changes the risk profile for delivery semantics.
> - The Java examples matter because they expose the Kafka mechanics cleanly, even if the long-term goal is broader than Java itself.

---

## July 22, 2026

**Kafka · Fundamentals & CLI**

Today I started my Kafka block and finally built a clean mental model for why Kafka exists at all: it replaces brittle N×M point-to-point integrations with a decoupled log-based system where sources and targets can evolve independently. The architecture started to click through brokers, topics, partitions, replication, and the CLI tools that make the whole system practical.

The most important idea for me was that topics are like tables without constraints, while partitions are the real unit of ordering and scale. Ordering is only guaranteed within a partition, keys are hashed to a partition so that related records stay together, and replication gives the cluster resilience through leaders and in-sync replicas. That also made delivery semantics and acks feel much more concrete, because the tradeoff between speed and durability is now easy to read in the configuration.

I also worked through consumer groups, offsets, and the internal `__consumer_offsets` topic, which made pull-based consumption and group balancing much clearer. On top of that, I learned the practical Kafka CLI flow for topics, producers, consumers, and consumer-group management, plus the important shift away from ZooKeeper toward KRaft and the standard `--bootstrap-server` approach.

This was exactly the right start for the next phase of the roadmap, because Kafka is not just theory here — it is the streaming ingestion layer I want to connect to the existing PySpark ETL project. The Java + Gradle setup will be the bridge into real producer and consumer work, and today gave me the architecture vocabulary to move into that work with more confidence.

> **What I understood**
> - Kafka exists to decouple systems cleanly instead of forcing direct point-to-point integrations.
> - Ordering, replay, and fault tolerance all depend on partitions, replication, and the chosen ack strategy.
> - Consumer groups, offsets, and CLI tools are not side topics; they are the operational core of Kafka.
> - KRaft is the modern direction, so ZooKeeper should no longer be treated as the default mental model.

---

## July 21, 2026

**Month 3 · Officially Completed**

Today I officially closed Month 3 of the roadmap, and the milestone feels real because it now has a visible public artifact behind it. The PySpark ETL project was finished from scratch in the planned style, intentionally small in scope but technically meaningful, and published on GitHub as the Month 3 deliverable.

That choice mattered. Instead of trying to make the project bigger than necessary, I kept it focused on proving that Spark fundamentals are not just understood in theory, but can be applied in a real repository with a clean pipeline, clear output, and proper presentation. I also cleaned up my GitHub profile and repositories so the portfolio feels consistent and complete rather than scattered.

What this month taught me is that small projects can still be strong evidence when the scope is intentional and the execution is clean. Spark becomes much clearer once it is turned into an actual pipeline, and roadmap progress is not only about learning new topics, but also about finishing and publishing them properly. Month 3 is now officially complete, and the next phase will move into Kafka, Airflow, and system design foundations.

> **What I understood**
> - A compact project can still be strong proof when it is well scoped and well presented.
> - Spark understanding becomes more concrete once it is used in a real ETL pipeline.
> - Portfolio hygiene, documentation, and cleanup are part of the proof, not optional extras.
> - Progress is measured not only by learning, but by shipping and publishing.

---

## July 20, 2026

**Scala + Spark Scala Basics — Day 5: Spark ML, Streaming, and GraphX with Pregel**

Today spanned an impressive arc from Spark ML through streaming (DStream and Structured Streaming)
all the way to GraphX with Pregel, and the course material itself already flags which parts are
outdated. It was a dense but very rewarding day that closed several loops at once.

**Spark ML**

- The ML library covers feature extraction (TF/IDF), basic statistics, linear/logistic regression, SVM, Naive Bayes, decision trees, K-Means, PCA/SVD, and recommendations via Alternating Least Squares
- Explicit note in the course itself: MLlib (the RDD-based library) is deprecated in Spark 3, and the new ML library works exclusively with DataFrames
- `ALS().setMaxIter(5).setRegParam(0.01).setUserCol().setItemCol().setRatingCol()` as a compact API, trained with `.fit(ratings)`
- Critical self-reflection built right into the course material: recommendation quality is called questionable ("putting your faith in a black box is dodgy"), noting that the previously built movie-similarity solution often performs better

**Linear Regression and Decision Trees with Spark ML**

- `VectorAssembler` combines multiple feature columns into a single vector, followed by a train/test split via `randomSplit()`
- `LinearRegression().setRegParam().setElasticNetParam().setMaxIter().setTol()` uses stochastic gradient descent, but is sensitive to feature scaling, assuming normal distribution and defaulting the y-intercept to 0
- Practice exercise: real-estate valuation on the Taiwan dataset using `DecisionTreeRegressor` instead of linear regression, since decision trees handle differing scales more robustly

**Classic Spark Streaming (DStream)**

- Concept: continuous data streams are aggregated in intervals, with sources like Kinesis, HDFS, Kafka, and Flume; checkpointing saves state to disk for fault tolerance
- Windowed operations (`window()`, `reduceByWindow()`, `reduceByKeyAndWindow()`) and `updateStateByKey()` for ongoing state management across batches
- Practice example: Twitter hashtag counting using `flatMap()` to split text, `filter()` for hashtags, `map()` to key/value pairs, and `reduceByKeyAndWindow()` over a 300-second window

**Structured Streaming as the Successor**

- The course material itself clarifies that Spark 2 introduced Structured Streaming, which uses DataSets as the primary API and is no longer based on micro-batches
- Practice example: `spark.readStream.text()` reads Apache access logs, `regexp_extract()` parses host, timestamp, method, endpoint, status, and content size, followed by `groupBy("status").count()` with `.writeStream.outputMode("complete")`
- Windowed aggregation with event time: `groupBy(window(col("eventTime"), "30 seconds", "10 seconds"), col("endpoint"))` to find top URLs in a sliding time window

**GraphX and Pregel**

- GraphX works with `VertexRDD` and `EdgeRDD`, useful for connectivity, degree distribution, path lengths, triangle counting, and PageRank, but without native support for something like "Degrees of Separation"
- Reimplemented the BFS example once more, this time via the Pregel API: vertices iteratively send messages to neighbors in "supersteps" until convergence
- Core logic: `(id, attr, msg) => math.min(attr, msg)` as the vertex program preserving the shortest known distance, plus a reduce function that also keeps the minimum when multiple messages arrive

**Important note on current status**

Both DStream and GraphX are now officially deprecated: DStream since Spark 3.4.0 and GraphX since Spark 4.0.x, both being replaced by DataFrame-native successors, Structured Streaming and GraphFrames. Notably, the course material already flags this exact caveat for MLlib ("MLlib is deprecated in Spark 3") but not for DStream and GraphX, simply because the course predates their official deprecation.

**Why this was still worthwhile**

Today's Pregel-based BFS implementation was the third time solving the same algorithm, now in a
third philosophy (message-passing instead of RDD-reduce or DataFrame-join), which rounds out a solid
understanding of the tradeoffs between RDD, DataFrame, and graph-native APIs. The most important
transfer for the roadmap is that Spark ML is built entirely on DataFrames, and Structured Streaming
follows the same architectural line, exactly the direction production feature pipelines are built
in today.

>**What I understood**
>- MLlib and DStream/GraphX represent an older RDD-centric era of Spark that is actively being phased out
>- DataFrame-native APIs (ML, Structured Streaming, GraphFrames) are the clear direction for production systems
>- Seeing BFS solved three times across three paradigms made the tradeoffs between RDD, DataFrame, and graph APIs concrete rather than abstract

---

## July 19, 2026

**Scala + Spark Scala Basics — Day 4: Collaborative Filtering, Caching, SBT Packaging, and AWS EMR**

Today's focus was item-based collaborative filtering, caching strategy, packaging with SBT, and
running a real production-style cluster job on AWS EMR. This was the first day that closed the full
loop from local development to actual cluster deployment.

**Item-Based Collaborative Filtering (Movie Similarities)**

- Strategy: find every movie pair rated by the same user, measure the similarity of their ratings across all shared users, group by movie, and sort by similarity strength
- Technical core is a self-join on the same ratings DataSet: `ratings.as("ratings1").join(ratings.as("ratings2"), $"ratings1.userId" === $"ratings2.userId" && $"ratings1.movieId" < $"ratings2.movieId")`, where the `<` condition avoids duplicate pairs
- Cosine similarity implemented manually: computing `xx`, `yy`, `xy` columns, then per movie pair `sum(xy)` as the numerator and `sqrt(sum(xx)) * sqrt(sum(yy))` as the denominator, the classic vector similarity formula translated directly into Spark SQL
- Result filtering by a score threshold (0.97) and a minimum co-occurrence count (`numPairs`) to exclude weak or noisy similarities

**Caching Concept**

- Clear rule: as soon as more than one action runs on the same DataSet, it should be cached with `.cache()` or `.persist()`, otherwise Spark re-evaluates the full lineage every time
- Difference: `.persist()` additionally allows caching to disk instead of only memory, acting as a fallback if a node fails

**Packaging with SBT**

- `build.sbt` with `name`, `version`, `organization`, `scalaVersion`, and `libraryDependencies`, marking Spark-Core and Spark-SQL as `"provided"` so they are not bundled into the JAR
- `sbt-assembly` plugin wired in via `assembly.sbt` to build a fat JAR with all dependencies included
- The command `sbt assembly` produces a self-contained JAR in the `target/scala-x.xx` folder, runnable directly with `spark-submit <jar>` without specifying a class
- Important practical note: never use local filesystem paths in the script; use HDFS or S3 instead, since the cluster cannot access the local machine

**spark-submit and Cluster Parameters**

- Syntax: `spark-submit --class <MainClass> --jars <deps> --files <files> <jar>`
- Key parameters: `--master` (yarn, hostname:port, mesos), `--num-executors` (must be set explicitly on YARN, since the default is only 2), `--executor-memory`, `--total-executor-cores`
- Architecture concept: the Spark Driver communicates with the Cluster Manager, which coordinates multiple cluster workers and executors

**Amazon EMR (Elastic MapReduce)**

- EMR as a fast way to spin up a cluster with Spark, Hadoop, and YARN pre-installed, billed by instance hours plus network and storage I/O
- Practical setup workflow: AWS account, EC2 key pair, SSH access (PuTTY on Windows including .pem to .ppk conversion), IAM roles for service and instance profiles, and configuring S3 bucket access
- Concrete cluster workflow: place scripts and data on S3, launch the cluster via the AWS Console, SSH into the master node, download the JAR from S3 with `aws s3 cp s3://bucket/file .`, then run `spark-submit`
- Important warning: always terminate the cluster after use, otherwise costs keep accruing; roughly $30 was spent for a few hours of test runtime
- Practical proof: a successful run of the "Star Wars" similarity example on the real 1M dataset, producing scores like 0.99 for "The Empire Strikes Back"

**Partitioning as a Performance Factor**

- Central insight: Spark does not automatically distribute expensive operations like self-joins optimally; explicit `.repartition()` (DataFrame) or `.partitionBy()` (RDD) is required
- Operations that preserve partitioning in the result: `join()`, `cogroup()`, `groupWith()`, `leftOuterJoin()`, `rightOuterJoin()`, `groupByKey()`, `reduceByKey()`, `combineByKey()`, `lookup()`
- Practical rule of thumb: at least as many partitions as cores/executors, but not too many to avoid shuffle overhead; `repartition(100)` as a solid starting point for large operations

**Cluster Debugging and Dependency Management**

- Spark Web UI (port 4040) shows jobs, stages, shuffle read/write, and DAG visualization, though it is hard to reach externally on EMR
- Recommendation: avoid hardcoding Spark configuration including the master in the driver script, so EMR defaults and spark-submit parameters can take effect
- Executor memory can be adjusted on error directly via `--executor-memory` in the spark-submit call
- Broadcast variables serve as a way to share data outside RDDs/DataSets between driver and executors, important since executors don't run on the same machine as the driver
- Missing dependencies can either be bundled into the JAR via `sbt assembly` or passed at submit time via `--jars`

**Why this mattered for the roadmap**

Today was the first time the complete chain from local development to fat-JAR packaging to cluster
deployment on AWS EMR was run end to end. This is exactly the skillset that matters for an L5
Data/Feature Infrastructure role, since real deployment and scaling questions like partitioning,
executor memory, cluster cost, and dependency management showed up, not just algorithm logic. The
partitioning concept is especially relevant since it is the kind of performance tuning regularly
needed in production feature pipelines.

>**What I understood**
>- Caching is not optional once a DataSet is reused across multiple actions; it directly affects cost and speed
>- Fat-JAR packaging with SBT is the standard bridge between local Scala code and cluster execution
>- EMR makes cluster setup fast, but cost discipline (terminating clusters) is a real operational responsibility
>- Partitioning is a manual performance decision, not something Spark solves automatically for expensive joins

---

## July 18, 2026

**Scala + Spark Scala Basics — Day 3: RDD vs. DataSet Tradeoffs and BFS with Accumulators**

Today's focus was implementing the same problems in parallel RDD and DataSet form, culminating in a
BFS-based "Degrees of Separation" algorithm using accumulators. This was the clearest day yet for
understanding when each API actually fits better.

**Spark SQL with DataSets (case class + SparkSession)**

- `SparkSession.builder.appName(...).master("local[*]").getOrCreate()` as the new entry point instead of `SparkContext`
- `case class Person(id, name, age, friends)` for schema definition, combined with `.as[Person]` on CSV read
- `createOrReplaceTempView("people")` plus `spark.sql("SELECT ...")` for direct SQL queries on DataSets

**DataFrame Operations vs. RDD Style**

- `.select()`, `.filter()`, `.groupBy().count()`, and column arithmetic directly on the DataFrame, e.g. `people("age") + 10`
- FriendsByAge reimplemented using `.groupBy("age").avg("friends")` instead of manual `reduceByKey` logic
- Refined with `agg(round(avg(...), 2).alias("friends_avg"))` for clean output formatting

**Key Insight: DataSets Are Not Always the Better Choice**

- DataSets work best with structured data; on unstructured text like a book, the DataSet version gets stuck with generic Row objects and a single "value" column, while RDDs stay more direct
- WordCount solved additionally with SQL functions like `explode()`, `split()`, `lower()`, and the special comparison operators `=!=` and `===`
- RDDs and DataSets can be mixed, for example loading data as an RDD and converting it into a DataSet with `.toDS()`

**Schema Definition with StructType**

- Explicit schema via `new StructType().add("col", Type, nullable)` instead of inference, important for weather data (MinTemperatures) and customer orders
- `withColumn()` to create new or transformed columns, such as a Fahrenheit conversion directly in the DataFrame

**Broadcast Variables and UDFs**

- Motivation: a large lookup table (movie ID to name) should be transferred once per executor, not repeatedly per task
- `sc.broadcast(loadMovieNames())` to distribute the table, `.value` to access it inside the executor
- A UDF built with `udf(lookupName)` to display movie names via the broadcast map in a new column

**MostPopularSuperhero: RDD vs. DataSet Comparison**

- RDD version: `flatMap(parseNames)` returning `Option` to discard malformed rows, `reduceByKey`, `map` to swap key/value, and `.max()`
- DataSet version: `split()`, `size()`, `withColumn()`, `groupBy().agg(sum(...))`, and `.sort($"connections".desc).first()`, noticeably more compact than the RDD solution
- Bonus task "MostObscureSuperheroes": `.agg(min("connections")).first().getLong(0)` and `.join(names, usingColumn="id")` to resolve names of the least-connected heroes

**BFS and Degrees of Separation — the Central Tradeoff Showcase**

- Classic breadth-first search with color coding (WHITE for unvisited, GRAY for marked to explore, BLACK for fully processed) and distance values
- Data model: `BFSNode = (heroID, (connections, distance, color))`, initialized with distance 9999 and color WHITE, except for the start node
- RDD implementation: iterative `flatMap(bfsMap)` to expand gray nodes plus `reduceByKey(bfsReduce)` to merge duplicates per hero ID, keeping the shortest distance and darkest color
- Accumulator concept: `sc.longAccumulator("Hit Counter")` as a global, driver-readable counter that executors can increment in parallel, crucial for detecting when the target node is found
- Important pitfall: the accumulator only updates when an action (`mapped.count()`) actually forces evaluation of the RDD; lazy transformations alone are not enough
- DataSet implementation of the same BFS: using `explode()`, `join()` with `left_outer`, and `when().otherwise()` constructs instead of manual reduce logic to update color and distance each iteration

>**What I understood**
>- DataSets shine on structured data, but RDDs are still more direct for unstructured or highly custom logic
>- Mixing RDDs and DataSets in the same pipeline is a normal and practical pattern, not a compromise
>- Accumulators only reflect real state once an action triggers evaluation, which is a subtle but critical Spark behavior
>- The BFS exercise made the RDD-vs-DataSet tradeoff concrete instead of theoretical

---

## July 17, 2026

**Scala + Spark Scala Basics — Day 2: RDDs, Key/Value Transformations, DataFrames and DataSets**

Today went deep into RDDs, key/value transformations, and the conceptual transition toward
DataFrames and DataSets in Spark-Scala. It was a dense but coherent day that moved from raw
functional transformations to real architectural understanding of where Spark is heading.

**Functional Programming and RDD Basics**

- `sc.parallelize(...)` to create an RDD from a list
- `.map(x => x*x)` as a basic example of functional transformation
- A named function like `def squareIt` can be passed to `.map()` just like a lambda
- RDD actions: `collect`, `count`, `countByValue`, `take`, `top`, `reduce`
- RDD transformations: `map`, `flatMap`, `filter`, `distinct`, `sample`, `union`, `intersection`, `subtract`, `cartesian`

**RDD Creation and Data Sources**

- Creating RDDs from lists, text files (`sc.textFile`), S3, and HDFS
- `HiveContext` and running SQL queries directly on RDDs via `hiveCtx.sql(...)`
- Additional sources: JDBC, Cassandra, HBase, Elasticsearch, JSON, CSV, Sequence Files, Object Files, and compressed formats
- Lazy evaluation: nothing runs until an action is called

**Practice Example: RatingsCounter**

- Full Scala code using `SparkContext`, `textFile`, `map`, `countByValue`, `sortBy`, and `foreach(println)`
- Concept of stages and tasks: Spark builds an execution plan from RDD operations and splits it into stages and tasks for cluster distribution

**Key/Value RDDs**

- RDDs can hold key/value pairs, such as (age, number of friends)
- SQL-style joins: `join`, `rightOuterJoin`, `leftOuterJoin`, `cogroup`, `subtractByKey`
- Specialized key/value operations: `reduceByKey`, `groupByKey`, `sortByKey`, `keys()`, `values()`
- Creating key/value RDDs by mapping to tuples, e.g. `rdd.map(x => (x, 1))`
- `mapValues()` and `flatMapValues()` for more efficient transformations when only values change

**Practice Example: FriendsByAge**

- `parseLine` function to parse CSV rows into `(age, numFriends)` tuples
- `mapValues(x => (x, 1))` and `reduceByKey` to compute sum and count per key
- Average calculation with `mapValues(x => x._1 / x._2)`

**Practice Example: MinTemperatures / MaxTemperatures**

- Parsing weather data into `(stationID, entryType, temperature)`
- `filter()` to isolate specific entry types, such as only "TMIN"
- Temperature conversion handled directly in the parsing step
- `reduceByKey` with `min()` / `max()` to aggregate per station

**flatMap() vs. map()**

- `map()` transforms each element one to one
- `flatMap()` can produce multiple new elements from a single input, such as splitting sentences into words

**Practice Example: WordCount / WordCountBetter / WordCountBetterSorted**

- Reading text, splitting into words with the regex `\W+`, and normalizing everything to lowercase
- Word counting with `map(x => (x,1)).reduceByKey(_+_)`
- Sorting results by frequency by swapping key and value and using `sortByKey()`

**Practice Example: TotalSpentByCustomer**

- `extractCustomerPricePairs` function to parse customer ID and amount
- `reduceByKey` to sum spending per customer
- Results sorted and printed by amount

**Transition to DataFrames and DataSets**

- DataFrames extend RDDs and add automatic optimization
- DataFrames contain Row objects, support SQL queries, carry a schema, read/write JSON, Hive, and Parquet, and connect to JDBC, ODBC, and Tableau
- DataSets are typed (`DataSet[Person]`, `DataSet[(String, Double)]`), with the schema known at compile time rather than only at runtime like DataFrames
- DataSets can only be used in compiled languages like Java and Scala, not in Python
- RDDs can be converted to DataSets with `.toDS()`
- The Spark trend is moving away from RDDs toward DataSets, since they serialize more efficiently, allow better compile-time execution plans, and simplify development
- MLLib and Spark Streaming are moving toward DataSets rather than RDDs as their primary API
- `SparkSession` replaces `SparkContext` for Spark SQL and DataSets, including operations like `.select()`, `.filter()`, `.groupBy().mean()`, and `.rdd().map(...)`
- Spark SQL exposes a JDBC/ODBC server via `start-thriftserver.sh`, accessible through `beeline`
- User-Defined Functions (UDFs) via `org.apache.spark.sql.functions.udf`

**Why today's observation mattered**

The key insight today was recognizing exactly what makes Scala indispensable for Spark: DataSets are
type-safe and checked at compile time, which is simply not possible in Python because Python is not
compiled. This is not a nice-to-have detail, it is the core reason production Spark codebases at
companies like Netflix lean so heavily on Scala, which is precisely the target environment for this
roadmap.

>**What I understood**
>- This was a dense but highly coherent day, moving from pure RDD transformations through key/value
>pair operations to a conceptual grasp of DataFrames and DataSets

---

## July 16, 2026

**Scala + Spark Scala Basics — Day 1**

Today I started my Scala and Spark-Scala learning block, and I went much deeper than syntax alone. The first crash course sections made it clear why Scala matters so much inside the Spark ecosystem, and the transition into Spark already felt like the right next step for my roadmap.

What stood out most today was how Scala feels familiar coming from Python, but also much more explicit and strongly typed. That difference makes the language feel stricter at first, but it also explains why Scala + Spark is such a powerful combination in real-world codebases.

I covered immutable values with `val`, basic string concatenation, primitive data types, string interpolation with `s` and `f`, regex extraction, boolean logic, control flow, typed functions, higher-order functions, tuples, lists, maps, and safe fallbacks with `Try(...).getOrElse(...)`. I also reached the Spark introduction, Spark basics, and the beginning of the RDD section, which made the whole path feel more concrete and engineering-focused.

For my roadmap, this is exactly the right direction. I do not need to become a full-time Scala engineer; I need to become comfortable enough to read and adapt Spark-Scala code, and today felt like a strong first step toward that goal.

> **What I understood**
> - Scala is not about replacing Python for me; it is about unlocking Spark code comprehension and adaptation.
> - Strong typing and explicitness make the language feel more rigid, but also more predictable.
> - The real objective is practical Spark-Scala literacy, not language mastery for its own sake.

---

## July 15, 2026

**AWS DEA-C01 Retake Prep 3.0 — Day 15: Passed**

Today I officially passed the AWS Certified Data Engineer – Associate exam, finishing in under an hour and coming out with the clear feeling that the preparation had paid off. This result validated the entire training arc from late March to mid-July, including the CLF-C02 pass shortly before DEA-C01.

The path to this point was not lightweight. It cost stress, energy, repetition, and focus, and it also happened alongside private challenges, a hernia, moving back to Germany, and the experience of living and following work in Seattle. But that difficulty is exactly what made the knowledge durable, practical, and real instead of shallow memorization.

Starting from no IT experience at the end of March 2026, my understanding of AWS data engineering best practices has changed completely. The goal is no longer just passing an exam; it is building pipelines correctly, choosing the right storage solution, and applying security and governance patterns with confidence. This certification now stands as a concrete proof point of that growth and a real anchor for the long-term L5 goal.

Tomorrow starts the next phase: more power, more depth, and a stronger focus on reading and adapting Spark-Scala code without needing to write everything from scratch. The momentum is here, and now it is about turning the certification into practical engineering strength.

> **What I understood**
> - Real competence comes from repeated retrieval, correction, and pressure-tested study, not from cramming.
> - Stress can be converted into durable skill when the work is treated seriously and consistently.
> - The certification is not the finish line; it is evidence that the engineering path is now becoming tangible and earned.

---

## July 14, 2026

**AWS DEA-C01 Retake Prep 3.0 — Day 14: Final Trap Review**

Today I ran one final 20-question pre-exam quiz focused on the highest-value DEA-C01 traps plus the
newer topics that were added more recently. The result was **20/20**, which made it seven perfect quiz
results in a row across domain-specific quizzes, a mixed-domain quiz, an active recall quiz, and the
final trap review.

**What I reinforced**

- Kinesis Data Streams is the right answer when a scenario requires low-latency processing with custom consumers, while Firehose remains a buffered delivery service
- Rising IteratorAge points to consumer lag, so the fix is consumer-side scaling or parallelism rather than changing producers
- S3 Intelligent-Tiering is the right choice for unknown access patterns, while explicit lifecycle transitions are better when the pattern is known
- One Zone-IA remains a trap whenever the prompt also requires multi-AZ resilience or high availability
- Deep Archive is the right answer when retrieval can take many hours and minimum storage cost is the priority
- Macie discovers and classifies sensitive data, Lake Formation enforces governed access, and S3 Object Lambda masks data dynamically on read
- Glue Data Catalog stores lake table metadata, while Glue Schema Registry handles streaming schemas and compatibility
- Redshift Spectrum is for querying S3 data, while Redshift Federated Query is for operational sources like RDS or Aurora
- Secrets Manager is the answer when automatic secret rotation is required, while Parameter Store fits general configuration values
- CloudTrail captures API calls, AWS Config tracks configuration history, and CloudWatch Logs handles application logs
- MWAA is the correct migration path when existing Airflow DAGs must be preserved with minimal code changes

**Newer topics that locked in**

- AWS Transfer Family is the managed answer for SFTP, FTPS, and FTP ingestion into AWS storage
- AWS CDK is the high-level programmable IaC layer that synthesizes CloudFormation, while AWS SAM is the specialized framework for serverless stacks
- Amazon Bedrock with Knowledge Bases is the native fit for managed LLM integration, summarization, and retrieval-augmented generation over enterprise data
- HNSW is a strong vector index choice for high-recall semantic search, and pgvector in Aurora PostgreSQL enables vector storage and approximate nearest neighbor search
- SageMaker Unified Studio, domains, and projects form the governed collaboration model for modern ML workspaces
- SageMaker Catalog combined with IAM and Lake Formation enables project-scoped access to governed datasets and ML assets

**Main takeaway**

The knowledge is no longer just familiar, it is stable under recall pressure. The exam is tomorrow, and
the job now is not to learn more but to protect energy, sleep well, and show up calm.

---

## July 13, 2026

**AWS DEA-C01 Retake Prep 3.0 — Day 13: Active Recall Quiz and Confidence Check**

Today I ran another active recall quiz across the DEA-C01 blueprint and scored **20/20** again.
That confirmed the material is stable across single-domain, mixed-domain, and pure recall formats.

**Active Recall Quiz**

- Kinesis Data Streams for real-time personalization with multiple consumers and custom logic
- Consumer-side scaling and Enhanced Fan-Out to address rising IteratorAge when producers are within throughput limits
- S3 One Zone-IA as the class disqualified by high-availability requirements because it stores data in a single AZ
- S3 Intelligent-Tiering for unknown and variable access patterns
- Glacier Instant Retrieval for compliance archives that still need millisecond retrieval
- S3 Object Lambda to intercept and transform object data at read time without modifying the stored object
- Lake Formation to enforce fine-grained column and row-level permissions across Athena, Redshift Spectrum, and EMR
- Macie to automatically discover and classify sensitive data in S3 using machine learning
- EMR Master and Core On-Demand with Task Spot to protect HDFS stability while still saving cost
- Redshift Federated Query for querying RDS or Aurora data without copying it into the warehouse
- Redshift Spectrum for querying S3 data directly using the existing cluster as the query engine
- Redshift distribution keys for minimizing data movement during frequent joins on a specific key
- Athena for ad hoc pay-per-query analytics on S3
- Glue Data Catalog for centralizing technical metadata for tables used by Athena, Spectrum, and EMR
- Glue Schema Registry for centralizing streaming payload schemas and enforcing compatibility rules across producers and consumers
- Secrets Manager when automatic secret rotation is required
- AWS Config for tracking configuration state and compliance over time
- CloudTrail for capturing the full audit trail of API calls across an account
- Parameter Store for configuration and secrets management without automatic rotation
- MWAA for migrating existing Airflow DAGs with minimal code changes

**What I reinforced**

- Kinesis Data Streams versus Firehose depends on custom consumer needs and latency requirements
- IteratorAge problems are usually solved by scaling consumers or improving parallelism, not by changing producers first
- Storage class selection depends on availability, retrieval time, and access pattern, not just the storage family name
- Macie discovers, Lake Formation governs, and S3 Object Lambda masks or transforms at read time
- EMR Spot placement should protect HDFS by keeping master and core nodes On-Demand
- Redshift feature selection depends on source system and data location, especially when comparing federated access and Spectrum
- Glue Data Catalog and Glue Schema Registry solve different metadata layers
- Secrets Manager, Config, and CloudTrail each answer a different governance question

**Main takeaway**

Six consecutive perfect quiz results now confirm that the material is stable across single-domain, mixed-domain,
and pure recall formats. The exam date move to July 15 is protecting focus without costing any retention,
since today's recall accuracy matched every previous result exactly.

---

## July 12, 2026

**AWS DEA-C01 Retake Prep 3.0 — Day 12: Active Recall Session and Exam Date Decision**

Today was focused on active recall against the master battle plan, plus a strategic decision to move
the retake date. The session confirmed strong retention across all four domains, and the exam booking
was shifted to July 15 to protect performance quality.

**Active Recall Session**

- Read through the full master battle plan PDF twice as an encoding pass to refresh all four domains
- Ran a third pass using active recall by covering the answers and testing memory before checking each one
- Confirmed that this blurting-style method (cover the answer, recall, then verify) is one of the most effective techniques for long-term retention, stronger than passive rereading alone
- Noticed that most answers came back correctly on the first recall attempt, which signals strong retention across all domains rather than just recognition memory

**Exam Date Decision**

- A personal incident came up that affects readiness for the originally planned exam date
- Decided to move the exam booking to July 15 instead of pushing through under added stress
- This is a deliberate, strategic choice, not a setback, since the mixed-domain quiz already scored 20/20 and the extra days can be used for spaced recall instead of new material

**What I reinforced**

- Active recall combined with spaced repetition builds stronger memory pathways than rereading, even when a recall attempt is not fully successful
- Confidence under exam conditions comes from repeated retrieval practice, not from cramming more content
- Rescheduling an exam under personal stress is a valid strategy to protect performance quality

**Main takeaway**

The best use of the remaining days is short, spaced active recall sessions focused on weak points and
exam traps, not additional reading. Protecting mental capacity now matters more than adding new material.

>**What I understood**
>- Blurting-style active recall exposes true retention far better than a second or third rereading pass
>- Rescheduling is a controlled decision made from a position of strength, not weakness
>- The extra days should be spent on spaced recall and trap review, not new domain content

---

## July 11, 2026

**AWS DEA-C01 Retake Prep 3.0 — Day 11: Master Battle Plan Expansion**

Today I expanded the master battle plan again because a few important DEA-C01 topics were still
missing. The new version now covers all four domains with keyword-to-answer mappings and trap-focused
patterns for faster recall under exam pressure.

**What changed**

- A full English version was created with keyword-to-answer mappings for all four domains
- The document was restructured around exam traps instead of only topic summaries
- Cross-domain trap patterns were added so the same keyword logic can be reused across question styles
- The missing DEA-C01 topics were filled in to make the battle plan more complete for revision

**Why this helped**

The new structure is more useful than a simple topic list because it trains the mind to map a keyword
to the exact AWS responsibility layer. That matters when a service is relevant but not actually the
right answer category.

Examples of the trap logic include:

- Discovery vs. governance: Macie finds sensitive data, Lake Formation controls access
- Ingestion vs. delivery: Kinesis Data Streams supports multiple consumers, Firehose delivers data downstream
- Storage class vs. lifecycle intent: Glacier retrieval time and access pattern decide the choice
- Service capability vs. exam qualifier: the last sentence often decides the correct answer

**Main takeaway**

The biggest lesson today was that DEA-C01 rewards precise reading of the qualifier and the service
boundary. A service can be relevant without being the actual answer category, so the question must be
mapped to the exact responsibility layer before selecting the option.

>**What I understood**
>- The battle plan now works as a fast recall sheet, not just a study summary
>- Trap-based structure is more valuable than raw topic coverage for exam performance
>- Service boundary thinking is the real filter that prevents wrong but plausible answers

---

## July 10, 2026

**AWS DEA-C01 Retake Prep 3.0 — Day 10: Mixed-Domain Trap Drill**

Today was a mixed-domain quiz across all DEA-C01 areas, focused on qualifiers, service boundaries,
and exam traps. The result was **20/20**, which confirmed that the concepts hold up across domains
and not just inside one topic.

**Key answers from the drill**

- Real-time or near-real-time processing with multiple consumers: Kinesis Data Streams or MSK, depending on replay and Kafka compatibility
- Automatic discovery and classification of sensitive data in S3: Amazon Macie
- Long-term archival with up to 12 hours retrieval: Glacier Flexible Retrieval
- EMR Spot placement that keeps HDFS stable while saving cost: Master and Core On-Demand, Spot only on Task nodes
- Unpredictable access pattern: S3 Intelligent-Tiering
- Rising IteratorAge in Kinesis: add shards and increase parallelization, or use Enhanced Fan-Out
- Predictable BI dashboard workloads: Redshift provisioned or Redshift Serverless depending on elasticity needs
- Column-level and row-level access control in a data lake: Lake Formation
- Sporadic ad hoc analytics on S3: Athena
- High-cardinality joins and date filtering: Redshift distribution and sort keys aligned to access patterns
- Near-real-time delivery to S3: Kinesis Data Firehose
- Known access pattern over time: S3 Lifecycle rules
- Mask data on read without changing the source object: S3 Object Lambda
- Serverless SQL exploration over S3: Athena
- Macie-style discovery plus Lake Formation-style governed access: Macie + Lake Formation together
- Parquet plus partitioning to reduce scan cost: Athena or Spectrum
- Strict performance and concurrency control: provisioned services when serverless simplicity is not enough

**Main takeaway**

The biggest lesson was to read the last sentence first, identify the qualifier, and eliminate
answers that violate it. That approach turned the mixed drill into a clean **20/20** result
and confirmed that the concepts now hold up across the full exam blueprint.

>**What I understood**
>- Qualifier-first reading is now the main exam pattern, not a backup trick
>- The difference between discovery, masking, governance, and storage tier selection is now clearer across domains
>- The final mixed drill showed that the full blueprint is stable enough for the retake

---

## July 9, 2026

**AWS DEA-C01 Retake Prep 3.0 — Day 9: Domain 3 and 4 Baseline Assessment**

Today I ran a 15-question baseline quiz for Domain 3 and another 15-question baseline quiz
for Domain 4. Both came back **15/15**, which confirmed that the operational and security
patterns are still stable and that full-domain coverage is now in place across the exam.

**Domain 3 — Data Operations and Support**

The quiz reinforced these operational choices:

- AWS Step Functions for multi-service orchestration with retries, branching, and human-in-the-loop approval
- Amazon EventBridge + AWS Lambda for low-overhead scheduled checks and validation tasks
- Amazon MWAA for managed Apache Airflow DAGs when existing workflows already live in Airflow
- AWS DataBrew for code-free data preparation and rule-based quality checks
- Amazon Athena for rolling averages, log analysis, mismatch detection, and skew investigation using SQL over S3
- Amazon QuickSight SPICE for fast dashboarding over large datasets while keeping source data in S3
- Amazon Redshift Serverless vs. provisioned tradeoffs based on elasticity, cost predictability, and workload spikes
- CloudWatch Logs, Glue console history, and Athena-over-S3-log analysis for pipeline troubleshooting
- EMR log analysis plus S3 access logs for intermittent timeout debugging

**Domain 4 — Data Security and Governance**

The quiz reinforced these security and governance choices:

- Cross-account S3 access using IAM roles, STS temporary credentials, trust policies, and bucket policies in the target account
- ABAC using resource tags and condition keys for scalable attribute-based authorization
- AWS Secrets Manager for sensitive values with rotation; Systems Manager Parameter Store for non-sensitive configuration
- SSE-S3 for low-overhead encryption at rest, SSE-KMS with customer-managed keys for tighter control and auditability
- TLS/HTTPS to protect data in transit, including explicit enforcement in clients
- AWS Lake Formation for fine-grained governance across table-, column-, and row-level access with LF-Tags
- Amazon Macie for discovering PII and sensitive data in S3
- Amazon S3 Object Lambda for dynamic masking and transformation at read time
- AWS CloudTrail as the primary audit-log service, supported by AWS Config and CloudWatch alarms
- Residency concerns handled by keeping data and processing in the correct Regions, not by IAM alone

**Milestone | Full DEA-C01 Domain Coverage**

All four DEA-C01 domains now have baseline assessments completed:

- Domain 1: 15/15
- Domain 2: 15/15
- Domain 3: 15/15
- Domain 4: 15/15

This is the strongest signal so far that the core exam patterns are stable across ingestion,
storage, operations, and security.

>**What I understood**
>- The exam is no longer about discovering missing major themes, but about staying sharp on traps and wording
>- Full-domain baseline coverage is now complete, so the remaining work can shift to mixed practice and qualifier heuristics

---

## July 8, 2026

**AWS DEA-C01 Retake Prep 3.0 — Day 8: Domain 1 and 2 Baseline Assessment**

Today I ran a 15-question baseline quiz for Domain 1 and another 15-question baseline quiz
for Domain 2. Both came back **15/15**, which confirmed that the core patterns are still
solid and that the remaining prep can stay focused on the final blueprint coverage.

**Domain 1 — Data Ingestion & Transformation**

The quiz reinforced the main architectural choices:

- MSK for fan-out and replayability across independent consumer groups
- Kinesis Data Firehose for near-real-time delivery with minimal custom code
- Kinesis Data Streams retention + sequence numbers for ordered, replayable pipelines
- Enhanced Fan-Out for dedicated per-consumer throughput
- AppFlow for low-code SaaS ingestion without custom API clients
- Lambda reserved concurrency as the direct lever against throttling from Kinesis-driven invocations
- Step Functions for multi-service orchestration with human-in-the-loop approval via Wait states
- AWS CDK in TypeScript for type-safe, reusable IaC
- CodeCommit + CodeBuild + CodePipeline as the native AWS CI/CD pattern
- Parquet as the default transformation target for analytics cost and performance

**Deep dive: EMR Spot placement**

The safe exam default remains **On-Demand Master, On-Demand Core, Spot Task**. Core nodes
hold HDFS state, so Spot there is only safe when the scenario explicitly makes data-loss
risk acceptable or resilience is already engineered. The question wording matters a lot here.

**Domain 2 — Data Store Management**

The quiz reinforced these choices:

- RDS for OLTP workloads that need ACID guarantees
- Lake Formation for fine-grained governance in multi-source data lakes
- Redshift Spectrum for hybrid queries joining S3 external data with Redshift tables
- Redshift materialized views for repeated aggregations on refreshed data
- Partitioning to reduce scanned data and lower Athena / Spectrum cost
- DynamoDB TTL for automatic expiry of transient records
- S3 Versioning + Object Lock for compliant and recoverable protection
- SageMaker Feature Store for ML-specific lineage and cataloging
- Apache Iceberg for ACID transactions, row-level deletes, and schema evolution on S3

**What I understood**

> The foundational and classic decision patterns for DEA-C01 are still strong, and the
baseline results show that Domains 1 and 2 are ready for the next phase of mixed trap drills.

**Progress check**

- Domain 1 baseline: **15/15**
- Domain 2 baseline: **15/15**
- Next up: Domain 3 and Domain 4 baseline assessment

---

## July 7, 2026

**AWS DEA-C01 Retake Prep 3.0 — Day 7: LLM Integration and Data Governance**

Today focused on LLM integration in data pipelines and on governance frameworks for
controlled data sharing. The goal was to understand how AWS services keep LLMs inside
governed, auditable boundaries instead of letting them act as uncontrolled automation.
This was the last of the newly added exam-skill areas in the current gap list, so the
focus was on closing the final new concepts cleanly.

**What I learned**

- PII classification and governance metadata belong in catalog and tagging systems before data ever reaches an LLM
- AWS Lake Formation is the main control point for fine-grained access, so LLM-driven workflows must still respect user permissions
- The AWS Glue Data Catalog acts as the authoritative metadata source for data classification, ownership, and allowed usage
- LLMs should suggest policy templates, masking rules, or classifications, but deterministic AWS services and human stewards must enforce them
- Asynchronous patterns like SQS and EventBridge are safer than synchronous per-record LLM calls because they support retries, throttling, and centralized checks
- Row-level security, SCP guardrails, versioned source documents, and detailed redacted logs all help make AI-assisted data processing compliant and auditable

**Quiz result**

- LLM Integration and Governance Quiz: **15/15 — 100%**

**The core pattern**

The quiz reinforced one central idea: the **LLM advises, AWS enforces**. That means the
model can classify, summarize, or draft policies, but actual access control, masking, and
routing must be handled by governed AWS services. Whenever compliance, audit, or data
residency came up, the correct answer was always the deterministic AWS control, not the
LLM itself.

>**What I understood**
>- The final new exam-skill area is now covered and no longer needs separate discovery work
>- Governance metadata has to exist before AI touches the data, not after the fact
>- The answer pattern is consistent: LLM for suggestion, AWS for enforcement

**Progress check**

All newly added exam-skill gaps are now covered. The remaining work is repetition, trap
recognition, and mixed practice rather than new topic discovery.

---

## July 6, 2026

**AWS DEA-C01 Retake Prep 3.0 — Day 6: AWS Transfer Family and Infrastructure as Code**

Today focused on AWS Transfer Family and Infrastructure as Code with SAM and CDK. The goal
was to understand how to build secure file transfer workflows into S3 or EFS and how to
define them cleanly in code.

**What I learned**

- AWS Transfer Family provides managed SFTP, FTPS, and FTP endpoints for secure file transfer into AWS
- Transfer Family can use S3 or EFS as the backend storage layer
- For custom authentication, Transfer Family uses a Lambda-based identity provider rather than reading users directly from Secrets Manager
- IAM roles and prefix-level permissions are central to controlling what each Transfer Family user can access
- AWS SAM is useful for compact serverless templates, especially when wiring S3 events to Lambda
- AWS CDK is better when the infrastructure becomes more complex and you want reusable constructs in TypeScript or Python
- CDK also supports testing infrastructure logic with normal unit test frameworks

**Quiz result**

- AWS Transfer Family and IaC Quiz: **13/15 — 86%**

**What the misses taught me**

The first mistake was thinking Secrets Manager could act as the identity provider. It cannot;
the correct pattern is a Lambda custom identity provider. The second mistake was assuming
the identity provider Lambda is triggered by S3 events. In reality, Transfer Family calls
it directly during authentication. That clarified the key exam idea: identity for Transfer
Family is an auth-time callback, not an event-driven workflow.

**Key exam pattern**

- If the question asks about custom authentication for Transfer Family, think Lambda identity provider
- If the question asks about automation and repeatable infrastructure, think SAM or CDK depending on complexity
- If the question asks about auditing or logging, combine CloudTrail data events with Transfer Family logs in CloudWatch

>**What I understood**
>- Transfer Family auth is a direct authentication callback, not a trigger-based workflow
>- SAM is the concise option for simple serverless wiring; CDK is the better choice when the stack grows and needs reusable logic
>- The repeated trap is now identified clearly enough to avoid on the next quiz

**Next step**

Keep moving through the remaining gaps instead of revisiting already stable topics.

---

## July 5, 2026

**AWS DEA-C01 Retake Prep 3.0 — Day 5: SageMaker Unified Studio, Catalog, and ML Lineage**

Today I focused on the remaining DEA-C01 gap area around SageMaker Unified Studio,
SageMaker Catalog, domains, domain units, projects, and ML lineage tracking. I also
removed another false gap from the study plan: the miss was not a technical weakness,
but a wording trap around compliance and audit.

**What I learned**

- SageMaker Unified Studio is the browser-based interface that brings together authoring, experimentation, deployment, monitoring, governance, and the catalog in one place
- A SageMaker domain is the managed control plane for users, access, and shared resources, while domain units are logical sub-divisions inside a domain for team or environment isolation
- SageMaker Projects provide standardized templates for pipelines, source repos, IAM roles, and CI/CD-style workflows
- SageMaker Catalog is the curated business catalog for approved ML assets such as pipelines, models, datasets, and project templates
- ML Lineage Tracking records the chain from datasets and code to training jobs, models, and endpoints, which makes it useful for reproducibility, impact analysis, auditability, and compliance
- The key exam trap is that "compliance" and "audit" can point to ML lineage, not only to logging or encryption features

**Quiz result**

- SageMaker Unified Studio / Catalog / ML Lineage Quiz: **14/15 — 93%**

**What the miss taught me**

The wrong-answer trap was confusing SageMaker Training Compiler with SageMaker ML Lineage Graph.
Training Compiler is a performance tool, while ML lineage is a governance and traceability tool.
If a question mentions reproducibility, audit, compliance, or tracing dataset-to-endpoint
relationships, the answer is lineage.

>**What I understood**
>- The real topic is not just SageMaker features, but knowing whether the question is about speed or about traceability
>- Lineage is the correct answer whenever the exam asks about auditability, reproducibility, or model history
>- This was another false gap: the topic is mostly solid, and the miss was a wording issue rather than a knowledge hole

**Next steps**

Move to the next remaining gap block instead of re-reading already known material. Keep
using active recall and short quizzes to separate performance tools from governance tools.
Continue closing the remaining DEA-C01 gaps one topic at a time.

---

## July 4, 2026

**AWS DEA-C01 Retake Prep 3.0 — Day 4: Bedrock KBs, Vector Indexes, and Iceberg**

Today focused on the first major remaining gap area: Amazon Bedrock Knowledge Bases,
vectorization, HNSW vs IVF, and Apache Iceberg. The plan is now cleaner because I’m no
longer repeating topics that are already solid, and I’m keeping this day centered on the
remaining exam-only gaps.

**What I learned**

- Vectorization in Bedrock Knowledge Bases turns unstructured text into dense embeddings for semantic similarity search
- HNSW is a graph-based approximate nearest-neighbor index with strong recall and low latency on moderate-sized datasets
- IVF partitions vectors into clusters and trades recall vs latency through centroid probing
- Apache Iceberg adds schema evolution, snapshot tracking, and structured table semantics on top of lake data, which makes it useful as a source for knowledge-base ingestion
- Chunking and metadata matter: each chunk gets embedded separately, and stable row identifiers should be kept as metadata for traceability

**Practice result**

- Bedrock KBs and Vector Index Quiz: **15/15 — 100%**

**What changed**

The remaining scope gaps are now being treated as separate exam-only topics instead of
mixing them into broad review. That makes the next days much more efficient, because the
plan can now focus only on the actual missing pieces instead of redoing material that is
already solid.

>**What I understood**
>- Vectorization, HNSW, IVF, and Iceberg are now in a good enough state to move forward
>- The quiz confirmed that the topic is strong enough to leave the first gap area behind
>- Active recall and short quizzes are the right way to verify each topic before moving on

**Next steps**

Move to the next remaining gap day instead of redoing already-solved material. Keep using
active recall and short quizzes to verify each topic before moving on.

---

## July 3, 2026

**AWS DEA-C01 Retake Prep 3.0 — Day 3: Highest-Priority Gap Mapping**

Today was about translating the corrected gap analysis into a clear action plan. The highest-priority gaps are now identified, and tomorrow the work begins to actively close them.

**Highest-priority gaps**

- **Vector search / vector index / vectorization**: questions around vector indexes, Bedrock Knowledge Base, and vectorization concepts were not anchored strongly enough yet
- **B-tree / index creation**: the exam exposed a gap around choosing the right index type with the least operational overhead
- **Watermark / streaming state**: the wording around adjusting only the watermark after ingestion is now flagged as a special trap
- **Blank table copy patterns**: `WHERE 1=0` style zero-row table copies need to be fully automatic, not a hesitation point
- **Level aggregation**: rollup / cube-style aggregations need to be recognized instantly
- **Apache Iceberg**: open table format behavior must be more solid, especially around schema evolution and table management

>**What I understood**
>- The exam is now narrowed down to precision gaps, not broad knowledge gaps
>- The highest-priority list is small enough to attack directly and thoroughly
>- Tomorrow starts the actual repair phase, beginning with these exact items


**Plan for tomorrow**

Tomorrow’s prep starts with fixing the highest-priority gaps 

---

## July 2, 2026

**AWS DEA-C01 Retake Prep 3.0 — Day 2: Domain 1 + 2 Re-Review and Flight Prep**

Today was about narrowing the focus even further. The plan is to review Domain 1 and
Domain 2 again in StackLessions today, and if needed continue on the flight. I also went
through the topics that felt new to me from the exam questions I saw after the exam, so
that there are no knowledge gaps left before the next retake.

**What was reviewed**

- Domain 1 and Domain 2 re-review in StackLessions
- The exam topics that felt unfamiliar after the last attempt
- The goal was not broad repetition, but closing the last small gaps that still existed

**Why this matters**

The first two domains are still the decisive ones, and reviewing them again in a calmer,
more deliberate way helps turn earlier recognition into real recall. Going back through the
post-exam unfamiliar topics also removes the chance of leaving a hidden gap behind.

>**What I understood**
>- The next retake needs zero ambiguity in Domain 1 and Domain 2
>- Re-reviewing the same material with a fresh mindset is more valuable now than adding new volume
>- Anything that felt new on the actual exam has to be made familiar before July 13

**Travel note**

If the review is not finished today, the flight is the backup study block. That keeps the
prep moving even while traveling and makes sure the next retake is approached with a clean
knowledge base.

---

## July 1, 2026

**AWS DEA-C01 Retake Prep 3.0 — Day 1: Material Gap Analysis**

Day 1 of a new prep cycle, and it started with an honest audit instead of jumping straight
back into studying. Actively searched for updated study material today, targeting
specifically the topics that felt unfamiliar on the real exam.

**Material gap analysis**

- StackLessons course structure and pedagogy are genuinely strong and still recommendable —
  the core teaching approach holds up well
- However, the content was not fully up to date with the current DEA-C01 exam scope, which
  cost real points on the actual exam
- Key takeaway: supplement any single course with additional, more current sources to close
  the gaps that naturally exist when AWS updates the exam faster than course providers can

**Seattle trip wrap-up**

Return flight booked for tomorrow: Seattle → Frankfurt → home to Cologne. Seattle was a
genuine experience, but realistically not the right long-term fit as a German-Romanian
without a strong existing connection to the city. On top of everything else, a fire alarm
went off at 1 AM in the accommodation — loud, triggered across all floors, with an actual
fire one floor below. A lot to process today, stacked directly on top of processing the
failed exam result.

**Mindset moving forward**

Setbacks noted, but confidence remains that the retake will go better with sharper, updated
preparation. Trusting the roadmap to sort itself out over time — no need to force
conclusions today. Closing this Seattle chapter on good terms: valuable experience, clear
decision to move on.

>**What I understood**
>- The exam gap was never a knowledge problem — it is a material-currency problem, and
  Prep 3.0 needs to actively correct for that by mixing in updated sources
>- StackLessons remains a good foundation; it just cannot be the only source going forward
>- A rough night and a hard result on the same day do not need to be processed into a
  final verdict immediately — some things are allowed to just settle

---

## June 30, 2026

**AWS DEA-C01 — Exam Result — Attempt 3**

Third attempt. Score: **698/1000** — Fail. Passing threshold: **720**. Missed by just 22 points.

**Domain breakdown**

| Domain | Weight | Result |
|---|---:|---|
| D1 — Data Ingestion & Transformation | 34% | Needs Improvement |
| D2 — Data Store Management | 26% | Needs Improvement |
| D3 — Data Operations & Support | 22% | Meets Competencies |
| D4 — Data Security & Governance | 18% | Meets Competencies |

Domain 3 and 4 are solid. The gap is isolated to Domain 1 and Domain 2, which together
make up 60% of the exam — that is exactly where the next round of effort needs to go.

**Honest reflection: study material vs real exam gap**

A frustrating mismatch became clear across seven different study sources, all advertised
as DEA-C01 exam content. On exam day, roughly 20 questions took a completely different
direction than anything covered across all of those sources. This is not a lack-of-effort
problem — it is a real misalignment between marketed prep content and the actual current
exam scope.

>**What I understood**
>- 22 points away from passing with Domain 3 and 4 already at Meets Competencies means
  the path forward is narrow and specific, not a full restart
>- Seven sources missing the same ~20 questions' worth of content is a structural signal,
  not bad luck — the next prep cycle needs sources closer to the live exam pool, not more volume
>- Pausing Domain 3 and 4 entirely and going all-in on Domain 1 and 2 is the correct,
  disciplined use of the next two weeks

**Next steps**

- Retake booked for **July 13, 2026** — the earliest date allowed under the mandatory 14-day wait
- Until then: focused grinding limited strictly to Domain 1 (Ingestion/Transformation) and Domain 2 (Data Store Management)
- Domain 3 and 4 paused — no need to re-review what is already solid

```
Progress | AWS DEA-C01
- Attempt 1 — Jun 1:  708/1000 ❌ (threshold: 720, delta: -12)
- Attempt 2 — Jun 15: 680/1000 ❌ (threshold: 720, delta: -40)
- Attempt 3 — Jun 29: 698/1000 ❌ (threshold: 720, delta: -22)
- D1 Ingestion & Transformation (34%): Needs Improvement
- D2 Data Store Management (26%): Needs Improvement
- D3 Data Operations & Support (22%): Meets Competencies ✅
- D4 Data Security & Governance (18%): Meets Competencies ✅
- Retake: July 13, 2026 — focused on D1 + D2 only
```

---

## June 29, 2026

**AWS DEA-C01 Retake Prep 2.0 — Exam Day**

Today was the exam day. Before the test, the keyword mapping list and the exam-trap notes
from the Master Battle Plan PDF were reviewed once more, and the feeling going in was
solid and calm. One last pass on the rules, one last pass on the traps, then straight into
the exam.

**Two last-minute clarifications**

- `CREATE TABLE ... AS SELECT ... WHERE 1=0` is the trick for creating a **zero-row copy**
  of a table structure without loading data
- EventBridge cannot directly target DataBrew; if orchestration is needed, Step Functions
  sits in between

**What stood out before the exam**

The last review was not about learning new material — it was about locking in the final
precision rules and trusting the work that had already been done over the previous 2.0
prep phase. The keyword map, the trap list, and the repeated recall passes all came together
in one final review session.

>**What I understood**
>- The final value now is not more volume, but calm recall and exact trigger mapping
>- The `WHERE 1=0` pattern is the right mental shortcut for a table-structure-only copy
>- EventBridge → DataBrew is not a direct path; orchestration belongs to Step Functions

---

## June 28, 2026

**AWS DEA-C01 Retake Prep 2.0 — Day 13: Trigger Phrases and Precision Mapping**

Today was a pure keyword-mastery day. Three quiz rounds tested trigger phrases under exam-like
pressure, and the main lesson was clear: the problem is not broad service knowledge — it is
the exact mapping from wording to the right AWS service.

**Quiz results**

- Quiz 1 at Madrona Park Beach: **17/20**
- Quiz 3A at Madrona Park Beach: **5/5**
- Quiz 3B at Madison Park Beach: **15/20**

Quiz 3A was a complete hit and confirmed that the trigger phrases from the first keyword block
are fully locked in. Quiz 3B was harder and more distracting, but that was useful because it
exposed the last precision gaps.

**Today’s key learning points**

- CloudTrail logs Management Events by default; Data Events like `S3 GetObject` must be enabled explicitly
- CloudTrail Lake is the right choice for long-term immutable audit history with SQL access across accounts and regions
- IAM Trust Policies define who can assume a role; Permission Policies define what the role can do
- Glue Job Bookmarks work with DynamicFrames, not cleanly with Spark DataFrames
- S3 Event Notifications do not support SQS FIFO directly; EventBridge is the correct workaround
- EMR Spot is only safe when Master and Core stay On-Demand and Spot is used only for Task nodes
- SSE-S3 is for simple, low-cost encryption; SSE-KMS is the choice for auditability and key control
- Lake Formation is for governance and fine-grained access, not for data prep
- DataBrew is for visual no-code data preparation, not governance
- Athena cost drops most through Parquet, partitioning, and Snappy compression
- Redshift Spectrum is read-only; writes belong in S3 or a regular Redshift table

**Quiz errors**

- Quiz 1: CloudTrail Data Events, Trust Policy vs Permission Policy, and Glue Job Bookmarks
- Quiz 3A: 5/5 correct, no errors
- Quiz 3B: S3 Event Notifications → SQS FIFO, EMR Spot rolling, SSE-S3 vs SSE-KMS, and CloudTrail Data Events

**Exam readiness**

No more quizzes today. Tomorrow should be a short review block with the error list, trigger
mappings, and the most important trap patterns. The focus is now on retrieval, not new material.

>**What I understood**
>- The remaining issue is not broad knowledge, but precision in trigger-word mapping
>- Quiz 3A confirmed the first keyword block is fully internalized
>- Quiz 3B exposed the last small gaps, which is exactly what the final prep day should do

---

## June 27, 2026

**AWS DEA-C01 Retake Prep 2.0 — Day 12: First Cold Quiz on untested Material**

Day 12 was about one thing: verifying that known material holds up under real quiz pressure.
The full study PDF had been worked through — today was the first time that exact content
got tested in a cold, unseen 20-question quiz format. Completed on a bench directly outside
**William H. Gates Hall at the University of Washington, Seattle**.

Result: **18/20**.

The distinction matters: this was not new material. This was a verification that what
was studied actually converted into reliable recall under exam conditions. It did.

**Topics verified under quiz pressure for the first time**

- SNS + SQS Fan-out pattern vs EventBridge Rules vs Pipes
- S3 Event Notifications — SQS FIFO trap via EventBridge
- LSI vs GSI — creation-time constraint, consistency difference
- DynamoDB Streams, DAX, TTL, and hot partition fixes
- OpenSearch UltraWarm vs Cold — Cold is not directly queryable
- AWS Batch, Neptune, Amazon Keyspaces, AppFlow
- Step Functions Standard vs Express — no `.sync` / `.waitForTaskToken` in Express
- Firehose Parquet compression — GZIP not supported for columnar formats in Athena
- Lake Formation LF-Tags, Cell-Level Security, IAMAllowedPrincipals
- Redshift Distribution Styles, COPY vs INSERT, Concurrency Scaling
- Glue Bookmark Pause Mode, `CRAWL_EVENT_MODE`, FLEX execution class

**Two misses — precision-level traps, not knowledge gaps**

**Q1 — SNS+SQS vs EventBridge:**
Knew both options. Chose the wrong one under pressure. Rule now locked:
fan-out with per-consumer DLQ and filter = SNS + SQS, not EventBridge Rule.

**Q15 — GZIP vs Snappy for Parquet in Athena:**
Knew Snappy was supported, got briefly confused by GZIP.
Rule now locked: GZIP is not supported for columnar formats (Parquet/ORC) in Athena.

Both errors were precision-level. Zero service confusion. Zero category mistakes.

**Full Quiz History**

| Session | Result |
|---|---|
| Checkpoint 1 | 12/12 ✅ |
| Checkpoint 2 | 15/15 ✅ |
| StackLessions Final Walkthrough | 18/20 ✅ |
| Standard Quiz (Jun 25, Pocket Beach) | 15/15 ✅ |
| Trap Quiz (Jun 25, MOHAI) | 13/15 ✅ |
| Trap Quiz 2.0 (Jun 26, Elliott Bay Park) | 13/13  ✅ | out of 15, two completely wrong questions were recognized and rejected logically |
| Cold Quiz (Jun 27, UW Gates Hall) | 18/20 ✅ |

>**What I understood**
>- 18/20 on a first-time cold quiz across all DEA-C01 domains is a clear green light for June 29
>- Both errors were pressure-level precision traps, not knowledge gaps — that is the
  best possible type of wrong answer two days before an exam
>- The remaining hours before the exam are spent enjoying Seattle sunshine —
  the city that is the end of the roadmap 🌤️

---

## June 26, 2026

**AWS DEA-C01 Retake Prep 2.0 — Day 11: Trap Training with Flashcards and Quiz Verification**

Today was fully about active knowledge testing instead of passive review. First the worst exam
traps were drilled with flashcards, then a hard quiz with new questions tested whether the
understanding really held up under pressure.

**What helped most today**

The combination of flashcards and quiz worked well because it covered two layers: first
clean recognition of traps, then recall under pressure. Some quiz questions were
intentionally or accidentally flawed, and that actually helped — it forced AWS rules to be
verified actively instead of being accepted blindly.

**Key lessons of the day**

- Redshift Spectrum can read Glacier Instant Retrieval, but not Glacier Flexible Retrieval
  or Deep Archive
- Step Functions Express does not accept `.sync` or `.waitForTaskToken`; that belongs to
  Standard workflows

**Why this matters**

Today was the real proof that DEA-C01 is not just about memorization, but about correctly
recognizing wording traps, service boundaries, and incorrect AWS language. That skill is
what decides whether an answer is only "kind of right" or truly the safe exam answer.

**Checkpoint status**

| Session | Result |
|---|---|
| Trap Quiz | 13/15, but the wrong questions were recognized and rejected logically |
| Overall takeaway | Exam-trap understanding confirmed |

---

## June 25, 2026

**AWS DEA-C01 Retake Prep 2.0 — Day 10: Quiz Training in Seattle**

First prep day in Seattle. Instead of structured reading, knowledge was
tested in two quiz rounds under real exam conditions — one at Pocket Beach on a log, one
on a bench at the Seattle Museum of History & Industry.

**Method of the day**

Active recall under real conditions: no looking things up, qualifier in the last sentence
read first, two options eliminated immediately, then answer. Environment: relaxed but
focused — exactly the combination that matters before an exam.

**Quiz Round 1 — Standard Quiz (Pocket Beach)**

- 15 questions across all 4 domains
- Result: **15/15 ✅** 

**Quiz Round 2 — Trap Quiz (Seattle Museum of History & Industry)**

- 15 pure trap questions from the hardest DEA-C01 pitfalls
- Result: **13/15 ✅**
- Wrong: GSI question + one additional trap question

**New insight today: GSI independent capacity**

GSIs have their own provisioned capacity, independent of the base table. That means:

- A GSI with a low-cardinality partition key (e.g. `order_status` with 4 values) creates hot partitions in the GSI
- GSI throttling propagates back to the base table
- The only real fix is redesigning the GSI partition key to a high-cardinality column
- Increasing base WCU, switching to On-Demand, or adding DAX do not fix the root cause

**Glue FLEX language precision**

Today's quiz had a misleading phrasing using "Spot Capacity" for Glue FLEX. The correct exam language is: Glue FLEX uses **spare capacity / flexible execution class**, not EC2 Spot Instances. Glue runs on DPUs, never on EC2 — this remains an absolute exam rule.

**All checkpoints and quiz results**

| Session | Result |
|---|---|
| Checkpoint 1 | 12/12 ✅ |
| Checkpoint 2 | 15/15 ✅ |
| StackLessions Final Walkthrough | 18/20 ✅ |
| Standard Quiz today | 15/15 ✅ |
| Trap Quiz today | 13/15 ✅ |

**Personal note**

Seattle has turned out to be the ideal study location. Pocket Beach and the Museum of
History & Industry as spontaneous study spots — relaxed, focused, productive. After the
unbearable heat in Germany, Seattle is exactly the right climate and mental environment
for the final days before the exam.

>**What I understood**
>- The GSI independent capacity rule is now fully anchored: hot partition on GSI propagates to base table, fix is always key redesign
>- Glue FLEX = spare capacity / flexible execution class — the phrase "Spot" in that context is the trap

---

## June 24, 2026

**AWS DEA-C01 Retake Prep 2.0 — Day 9: Flight to Seattle: 9 Hours of Airborne Active Recall**

Today was the flight from Germany to Seattle. Nine hours in the air — used every minute
of it. The Master Battle Plan PDF was read three times cover to cover, with the third
pass using the same active recall method from the last few days.

**What was done at 30,000 feet**

- Full PDF reviewed three complete passes
- Third pass: keyword tables covered, answers spoken aloud before revealing
- Every domain covered: D1, D2, D3, D4
- Any remaining gaps are so marginal they will be locked in before June 29

The method is working. Every domain sits. If there are still any errors, they are at
the precision edge — not structural gaps, not service confusion, not category mistakes.

**The bigger picture**

This day deserves to be noted for more than just study hours. After an operation, a
transatlantic flight, and now landing in the city where the L5 Data & Feature
Infrastructure job at the end of this roadmap actually lives — everything is running
in parallel and everything is moving forward.

Seattle is not just a destination. It is the preview of the life this roadmap is
building toward. The energy here is different. The motivation is at a level that has
not been felt in years.

>**What I understood**
>- Nine hours of focused review on a long-haul flight with no distractions is more
  valuable prep time than most full days at home — no phone, no interruptions, just
  the material
>- The happiness is earned, not accidental: this is the result of months of consistent
  daily effort, an operation in between, and the refusal to stop

---

## June 23, 2026

**AWS DEA-C01 Retake Prep 2.0 — Day 8: Domain 3 + 4 Deep Study, Active Recall Complete**

The third day of the 8-day battle plan was completed successfully. Domain 3 and Domain 4
were studied with the same method as the previous days: three passes, active recall on the
third pass, answers hidden, spoken out loud.

**Why the method works**

This is not a new discovery — it has already proven effective in school for vocabulary
tests in French and English, and in history for memorizing events. Active recall is one
of the strongest long-term learning methods because the brain is forced to retrieve
information rather than just recognize it. Doing three repetitions and speaking the
answer aloud adds a second sensory channel, which strengthens retention even more.

**Topics covered today**

**Domain 3 — Data Operations & Support (22%)**

- Kinesis monitoring: `GetRecords.IteratorAgeMilliseconds` with Statistic `Maximum`, not Average
- IteratorAge fixes: shards, Parallelization Factor, Enhanced Fan-Out — never Lambda concurrency
- Glue Bookmark silent failure: disabled bookmark reprocesses everything without an error
- EMR node strategy: Master + Core On-Demand, Task nodes on Spot
- Orchestration: MWAA only when existing Airflow DAGs exist, Glue Workflows for Glue-only chains, Step Functions for multi-service pipelines
- Step Functions Standard vs Express: fixed at creation, not changeable later

**VPC Endpoints — now fully anchored**

- Gateway Endpoint = only S3 and DynamoDB, free, added in the route table
- Interface Endpoint = all other services (KMS, Glue, Kinesis, Athena, SSM, CloudWatch…)
- Key realization: the Gateway Endpoint belongs to the target service, not the caller. Glue, Athena, and Lambda are callers; S3 and DynamoDB are the only Gateway targets
- Metaphor: one lighthouse per island — every service needs its own lighthouse, Gateway only for S3 and DynamoDB

**Domain 4 — Data Security & Governance (18%)**

- Lake Formation setup order: register S3 location → revoke `IAMAllowedPrincipals` → set grants
- LF-Tags: scales from n×n to n+n, new resources inherit automatically
- Column Filter on Partition Key is not allowed — use Row Filter instead
- Macie + DataBrew: canonical PII pattern, Macie discovers and DataBrew masks
- EMR PHI encryption: SSE-KMS at rest + TLS in transit via EMR Security Configuration

**Personal note**

Tomorrow morning is the flight to Seattle. The heat in Germany has been a real productivity
killer in the last few days, so Seattle will at least be better from a climate perspective.
The flight will be used for a light review of the marked gaps.

>**What I understood**
>- Active recall is working because it converts passive familiarity into real retrieval, which is much closer to the exam than rereading
>- Domain 3 and Domain 4 are now being anchored through repeated recall rather than quick recognition
>- The VPC Endpoint rule is now locked in: Gateway only for S3 and DynamoDB, everything else Interface

---

## June 22, 2026

**AWS DEA-C01 Retake Prep 2.0 — Day 7: Domain 1 + 2 Deep Study: Active Recall with the Master Battle Plan**

Today was a strong focus day in the DEA-C01 retake prep. Domain 1 and Domain 2 were
worked through three times from the Master Battle Plan PDF, and on the third pass the
keyword tables were used actively by hiding the answer and saying it out loud before
revealing it.

**Study method of the day**

This was not passive reading. The approach was stepwise active recall:
- first pass for structure,
- second pass for reinforcement,
- third pass for hidden-answer retrieval.

That third pass is much closer to real exam conditions because it forces the brain to
retrieve the answer instead of just recognizing it.

**Topics covered today**

**Domain 1 — Data Ingestion & Transformation (34%)**

- Glue Data Catalog, crawler modes, DynamicFrames vs DataFrames
- ResolveChoice strategies, job bookmarks, Glue FLEX, and DQDL
- Glue Schema Registry, FindMatches, and VPC setup
- Kinesis Data Streams vs Firehose, Enhanced Fan-Out, IteratorAge, Firehose format conversion
- S3 event notifications, storage classes, Parquet, Snappy, and streaming-to-Parquet paths

**Domain 2 — Data Store Management (26%)**

- Redshift distribution styles, sort keys, VACUUM/ANALYZE, and COPY with manifest
- Spectrum and its Glacier limits
- Athena Partition Projection, CTAS, Workgroups, and Federated Query
- DynamoDB capacity modes and the classic GSI throttling trap

**Why this worked**

Three passes plus active self-questioning is a very effective mix of repetition and
retrieval training. Hiding the solution and answering out loud turns trigger phrases into
real recall patterns instead of simple recognition.

>**What I understood**
>- The third pass is the important one, because it forces active memory retrieval rather than passive familiarity
>- Domain 1 and Domain 2 are now being re-anchored through structure, not just through volume
>- This method is better aligned with the exam than another round of pure reading or passive review

---

## June 21, 2026

**AWS DEA-C01 Retake Prep 2.0 — Day 6: Full Content Analysis + 8-Day Battle Plan**

The most intensive planning day of the entire retake prep. The complete 484-page DEA-C01
compendium was analyzed and distilled across three iterations into a structured premium
study document. This was not reading — this was surgical content mapping.

**Domain 1 — Data Ingestion & Transformation (34%)**

**Glue**
- Glue Data Catalog: exactly 1 per account per region, metadata only, shared with Athena/EMR/Spectrum
- Crawler modes: `CRAWL_EVERYTHING` vs `CRAWL_EVENT_MODE` (S3 Events → standard SQS, no FIFO, hard cap 100k messages)
- `DynamicFrame` vs Spark `DataFrame`: DynamicFrame for messy/semi-structured data with choice types, no fixed schema required
- 5 ResolveChoice strategies: `cast` (silent data loss), `make_cols`, `make_struct`, `project`, `match_catalog`
- Bookmark modes: Enable / Disable (default) / Pause — state only saved after `job.commit()`
- FLEX: ~34% cheaper, not Spot (Glue = DPUs, never EC2)
- DQDL: declarative quality rules on DeeQu basis directly in the job
- Schema Registry: BACKWARD is default — for streaming payload schemas (≠ Data Catalog = table metadata)
- FindMatches: fuzzy deduplication without a common key
- VPC trick: S3 Gateway Endpoint in Route Table + Self-Referencing SG Inbound Rule

**DataBrew vs Lake Formation — the #1 Trap**
- DataBrew = **modifies data** (no-code, 250+ transforms, PII masking recipes) — "the Sous-Chef"
- Lake Formation = **controls access** (fine-grained, row/column/cell, cross-account) — "the Maître d'"

**Kinesis**
- Hard rule: Real-time → KDS; Near-real-time → Firehose. No exceptions.
- Latency: KDS + EFO ~70ms / KDS classic ~200ms / Firehose zero-buffering ~5s / standard ~60s
- Enhanced Fan-Out: Data Streams only, dedicated 2MB/s per consumer per shard
- `IteratorAge` fix: Shards + ParallelizationFactor (1→10) + EFO — never Lambda concurrency
- Firehose Format Conversion: in-flight JSON→Parquet, requires Glue Catalog schema, min buffer 64MB, set `CompressionFormat` to UNCOMPRESSED
- Kinesis Data Analytics = Managed Service for Apache Flink (renamed August 2023)

**S3 & VPC**
- Glacier Deep Archive: NO Expedited, min 180 days, Standard ≤12h
- Gateway VPC Endpoint = S3 + DynamoDB only, free
- Interface VPC Endpoint = everything else (KMS, Glue, Kinesis, SSM…)

**Data Formats**
- Priority order: Parquet FIRST (10x win) → Partition → Compress
- Cost per 1 TB: CSV $5 → GZip $1.50 → Parquet+Snappy $0.50 → Parquet+Partitions+Projection $0.10
- Three paths JSON→Parquet: CTAS (one-shot, serverless) / Glue ETL (recurring, transformations) / Firehose Conversion (streaming, zero ETL)

**Domain 2 — Data Store Management (26%)**

**Redshift**
- Distribution styles: KEY (high-cardinality joins), ALL (small dims <3M rows), EVEN (no good key), AUTO (default)
- Sort keys: COMPOUND = default, 90% of cases; INTERLEAVED = ad-hoc multi-column, `VACUUM REINDEX` is expensive
- `VACUUM REINDEX` = interleaved keys only; `ANALYZE` = statistics only; `VACUUM FULL` = space + re-sort
- `COPY` > `INSERT`: COPY is parallel across all slices; INSERT is a Leader Node bottleneck
- Manifest + `mandatory:true` = deterministic, fails if file is missing
- Spectrum reads: Standard/IA/One Zone-IA/Intelligent-Tiering/Glacier Instant — NOT Glacier Flexible/Deep Archive
- Kinesis→Redshift: Materialized View + `AUTO REFRESH YES` = lowest latency without S3 staging
- Data Sharing: RA3 or Serverless only, zero copy, matching encryption required

**Athena**
- Partition Projection = #1 exam concept, eliminates `MSCK REPAIR TABLE`
- CTAS max 100 partitions, then batched `INSERT INTO`
- Workgroups: `BytesScannedCutoffPerQuery` = cost guardrail, not a cost lever

**DynamoDB**
- GSI Throttling Trap: low-cardinality GSI partition key → hot partition → base table throttling
- Fix: redesign the GSI key — not increase base WCU, not switch to On-Demand, not add DAX

**Domain 3 — Data Operations (22%)**

- `IteratorAge` metric: `GetRecords.IteratorAgeMilliseconds` uses **Maximum**, not Average
- Glue Bookmark silent failure: Disabled/Reset Bookmark reprocesses everything without throwing an error
- EMR node strategy: Master + Core = On-Demand; Task = Spot (no HDFS)
- MWAA: most expensive option, only choose when "existing Airflow DAGs" or "no refactoring" appears in the stem
- Step Functions Standard: exactly-once, up to 1 year, `.sync` and `.waitForTaskToken`
- Step Functions Express: at-least-once, max 5 min, Request-Response only — **fixed at creation**

**Domain 4 — Data Security & Governance (18%)**

- Lake Formation is built **on top of** Glue Data Catalog — both IAM and LF checks must pass
- LF-Tags: scales from n×n to n+n, new resources inherit tags automatically
- Setup gotchas: register S3 location, revoke `IAMAllowedPrincipals`, Column Filter on Partition Key is not allowed → use Row Filter instead
- Canonical PII pattern: Macie finds, DataBrew masks
- EMR PHI: SSE-KMS at rest + TLS in transit via EMR Security Configuration

>**What I understood**
>- The 484-page compendium surfaced depth that no practice tool or YouTube video covered
  fully — especially the Glue Bookmark silent failure, the GSI hot partition trap, and the
  LF-Tag scaling math
>- The canonical patterns (Macie + DataBrew for PII, Gateway = S3 + DynamoDB only,
  IteratorAge → shards not Lambda) are now internalized as absolute rules, not exam tips
>- The goal for June 29 is not 720 — it is the maximum possible score

---

## June 20, 2026

**AWS DEA-C01 Retake Prep 2.0 — Day 5: 20-Question Final Walkthrough — StackLessions Course Complete**

Day 5 and the last day of the StackLessions course. The final video was a 20-question
walkthrough across all four domains. Score: **18/20 ✅**. Course complete.
The two wrong answers are the most valuable content of the entire walkthrough.

**Score: 18/20 — Q4 and Q19 wrong**

**Q4 — Athena CTAS vs Firehose Record Format Conversion:**
The mistake was logical: CTAS also converts JSON→Parquet, so it seemed valid. The
critical distinction: CTAS is a downstream step that creates a second job with extra
DPU costs, while Firehose Record Format Conversion happens **in-flight** — directly
at delivery, on a stream that is already running, with no extra pipeline.
Keyword: "cheapest ongoing conversion" + "stream" → always Firehose, never CTAS.

**Q19 — Gateway VPC Endpoint vs Interface VPC Endpoint for KMS:**
The classic VPC Endpoint trap. **Gateway Endpoints exist only for S3 and DynamoDB** —
these are the only two services, no exceptions. Everything else (KMS, Glue, Kinesis,
Secrets Manager, STS) uses **Interface Endpoints via PrivateLink**. The rule is absolute.

| Keyword | Answer |
|---|---|
| "cheapest ongoing conversion" + "stream" | Firehose in-flight conversion, not CTAS |
| VPC Endpoint for KMS / Glue / Kinesis | Interface Endpoint (PrivateLink), never Gateway |
| Gateway Endpoint = free + only two services | Gateway → S3 + DynamoDB only |

**Exam-Day Rules — Locked In**

1. Read the last sentence of the stem first — the qualifier lives there
2. Eliminate "manually" immediately — the automated option almost always wins
3. Prefer serverless and managed: Athena, Glue, Firehose, Lambda, Redshift Serverless unless ruled out
4. Match retrieval SLA to tier: minutes = Expedited, hours = Standard; Deep Archive has no Expedited
5. Flag and move on — never burn 5 minutes on one question

**Keyword → Answer Final Map**

- "Real-time" → KDS; "Near-real-time / deliver to S3" → Firehose
- "Row/column/cell-level access" → Lake Formation; "Unknown access pattern" → Intelligent-Tiering
- "Audit who decrypted" → SSE-KMS; "Cheapest private S3 access" → Gateway VPC Endpoint
- "Existing Kafka producers" → MSK; "Python DAG / Airflow" → MWAA; "CQL / Cassandra" → Keyspaces
- "Schema evolution / time travel on S3" → Apache Iceberg; "Exactly-once + streaming" → Managed Flink

**Full Checkpoint History**

| Checkpoint | Score |
|---|---|
| Checkpoint 1 | 12/12 ✅ |
| Checkpoint 2 | 15/15 ✅ |
| Final Walkthrough | 18/20 ✅ |

Zero wrong answers in the first two checkpoints. Two precision-level errors in the final
walkthrough — both identified, both understood, both closed. The shift is from "pass"
to maximum score.

>**What I understood**
>- 18/20 with both errors being precision-level distinctions is not a knowledge problem —
  it is the gap between 720 and 850+, and closing it requires this exact level of detail
>- The Firehose in-flight conversion vs CTAS and the Gateway vs Interface VPC Endpoint
  rules are now absolute; no exam question can land these as traps anymore
>- After 12/12, 15/15, and 18/20 in the final walkthrough, the target for June 29 is
  not 720 — it is the maximum possible score

---

## June 19, 2026

**AWS DEA-C01 Retake Prep 2.0 — Day 4: Exam Traps, Cost Optimization & Pipeline Architectures**

Broadest content day so far with the StackLession YouTube course: six videos plus a second
checkpoint video across all domains. Result: **15/15 ✅**. The pattern is now undeniable —
Checkpoint 1 was 12/12, Checkpoint 2 was 15/15, and the new learning format is clearly working.

**Exam Traps**

- Macie identifies PII, never modifies it; redaction belongs to Glue transformations or S3 Object Lambda
- Real-time means `KDS + Managed Flink`; eliminate Firehose, S3-as-a-hop, and SPICE from choices
- Spectrum cannot read any Glacier class; restore/copy to Standard first
- Known access pattern → S3 Lifecycle; unknown or changing → Intelligent-Tiering
- Glue runs on DPUs, not EC2; Glue FLEX is the cost lever, never Spot
- High `IteratorAge` = more shards + higher ParallelizationFactor; Lambda concurrency alone does nothing
- DataBrew prepares/transforms, Lake Formation governs access
- "Manually" is usually a trap when AWS offers a managed or event-driven alternative

**Cost Optimization**

- Glue: FLEX execution class for cheaper runs with spare capacity
- Redshift: Serverless for intermittent workloads, Reserved Nodes for steady baselines
- Athena: Parquet first, then partitioning, then compression; `BytesScannedCutoffPerQuery` is a guardrail, not a cost lever
- S3: Lifecycle for known access, Intelligent-Tiering for unknown; beware per-object monitoring on tiny files
- EMR: Spot only on Task nodes; Master/Core stay On-Demand
- Lambda: tune memory first, then ARM/Graviton2, then Provisioned Concurrency only when utilization is high
- DynamoDB: On-Demand for spiky/unpredictable, Provisioned + Auto Scaling for sustained load

**Reference Architectures**

1. Batch analytics: `S3 → Glue Crawler → Glue Catalog → Glue ETL → S3 Parquet → Athena/Redshift`
2. Real-time streaming: `KDS → Managed Flink → DynamoDB + Firehose → S3`
3. Near-real-time: `Firehose → S3 Parquet → Athena + Partition Projection`
4. Database migration: `SCT → DMS full-load + CDC → S3 staging → Glue ETL → Redshift`
5. Governed data lake: `S3 zones → Lake Formation + Glue Catalog → Athena/Spectrum/EMR/Glue ETL`

**Secondary Services + Apache on AWS**

| Apache / Open-Source | AWS Service |
|---|---|
| Spark | EMR / Glue |
| Flink | Managed Service for Apache Flink |
| Kafka | Amazon MSK |
| Hive Metastore | Glue Data Catalog |
| Airflow DAGs | Amazon MWAA |
| Cassandra / CQL | Amazon Keyspaces |
| Ranger | Apache Ranger on EMR |
| Iceberg | S3 / Athena / EMR / Glue |

Additional mappings: AppFlow for SaaS ingestion, Neptune for graph workloads, EventBridge Pipes for filtered point-to-point flows, OpenSearch UltraWarm for queryable older logs, and AWS Batch for highly parallel jobs.

**Checkpoint 2: 15/15 ✅**

Two checkpoints, zero wrong answers. Keyword-to-answer recognition is now fully locked in.

>**What I understood**
>- The shift is no longer just about knowing services — it is about instantly matching the problem to the right AWS pattern under time pressure
>- The traps are becoming easier to eliminate because the learning material now focuses on boundaries, not memorized answers
>- 15/15 on a six-domain checkpoint is the strongest proof yet that the new learning approach is deeply embedding the architecture logic

---

## June 18, 2026

**AWS DEA-C01 Retake Prep 2.0 — Day 3: DynamoDB, DMS, EMR, Security, CloudWatch & Glue Data Quality**

Third deep-dive day with the StackLession YouTube course. Six service blocks covered,
each with exam traps and keyword maps. The pattern is clear: every video reveals exactly
the kind of nuance the real exam tests that practice questions never explain.

**DynamoDB**

- **Partition Key** = must be unique; **Sort Key** = optional, enables range queries
- `GetItem` = single item by PK; `Query` = items by PK + optional SK filter; `Scan` = full table, expensive
- **GSI** (Global Secondary Index): new PK + SK, eventually consistent, separate RCU/WCU
- **LSI** (Local Secondary Index): same PK, different SK — must be defined at table creation, strongly consistent
- DAX = in-memory cache, microsecond latency, write-through; for read-heavy workloads
- **On-Demand** vs **Provisioned**: on-demand for unpredictable traffic, provisioned for consistent load + cost control
- DynamoDB Streams + Lambda = event-driven triggers for downstream processing
- Keyword map: "millisecond → microsecond latency" → DAX; "flexible schema + massive scale" → DynamoDB; "cross-region replication" → Global Tables

**DMS & EMR**

- DMS = ongoing replication + one-time migration; source stays live during migration
- SCT (Schema Conversion Tool) = converts schema when source ≠ target engine
- DMS replication instance = separate EC2 running the migration engine — size it appropriately
- **EMR**: master node manages jobs, core nodes store HDFS + run tasks, task nodes compute only (no HDFS, spot-friendly)
- EMR on EC2 vs EMR Serverless: serverless for variable workloads, EC2 for persistent clusters with tuning control
- Bootstrap actions = run scripts at cluster launch before applications start
- Keyword map: "heterogeneous migration" → DMS + SCT; "Hadoop / Spark managed cluster" → EMR; "cost-optimized compute workers" → EMR task nodes on Spot

**Data Security: IAM, KMS & Encryption**

- IAM Policy evaluation order: explicit Deny → Explicit Allow → implicit Deny
- **KMS CMK**: AWS-managed key vs Customer-managed key — customer-managed = full rotation + audit control
- SSE-S3 = AWS manages keys; SSE-KMS = customer controls key policy + CloudTrail audit; SSE-C = customer provides key per request
- VPC Endpoint for S3 = data never leaves AWS network; no NAT gateway needed
- Macie = detects PII and sensitive data in S3 automatically — not a firewall, not an encryptor
- Exam trap: **Macie identifies only** — it does not block or encrypt; action must come from separate policy/workflow

**CloudWatch, CloudTrail & Monitoring**

- CloudWatch Logs = collect; CloudWatch Metrics = measure; CloudWatch Alarms = react
- CloudWatch Logs Insights = ad-hoc query over log data with its own query syntax
- CloudTrail = API call audit log, every AWS action recorded; not real-time monitoring
- `IteratorAge` high → consumer is falling behind → increase shards or Parallelization Factor, not Lambda concurrency
- Exam trap: CloudTrail is **not** for real-time monitoring — use CloudWatch Events / EventBridge for that

**Glue Data Quality — DQDL Rules**

- DQDL = Data Quality Definition Language — declarative rules inside Glue ETL jobs
- Rule types: `Completeness`, `Uniqueness`, `ColumnValues`, `RowCount`, `Freshness`
- Results can be written to S3 or sent to CloudWatch for alerting
- Exam trap: DataBrew = visual profiling + transformation; Glue Data Quality = programmatic rule enforcement

**Amazon Macie — PII Detection**

- Macie scans S3 for PII: names, SSNs, credit card numbers, passport data
- Generates findings → EventBridge → SNS or Lambda for automated response
- Does **not** encrypt, does **not** block — detection only
- Keyword map: "find sensitive data in S3" → Macie; "automatically classify S3 objects" → Macie; "respond to PII finding" → EventBridge + Lambda

>**What I understood**
>- Every StackLession video delivers the exact layer that the real exam tests: not what a service does, but when it does it and what the trap is when you confuse it with the next closest option
>- The DynamoDB LSI vs GSI distinction, Macie's detection-only role, and CloudTrail vs CloudWatch confusion are all high-probability exam traps that were never explained at this depth in any practice tool

---

## June 17, 2026

**AWS DEA-C01 Retake Prep 2.0 — Day 2: Redshift, Athena, Lake Formation, S3 & Data Formats**

Second day with the StackLession YouTube course. Today covered the two heaviest blocks —
Redshift and Athena — not as a recap, but at real architectural exam depth.
First checkpoint result: **12/12 ✅** — every question correct.

**Redshift**

- `COPY` uses every slice in parallel — `INSERT` goes through the Leader Node row by row;
  never use `INSERT` for bulk loading
- Multiple concurrent `COPY`s into the same table force serialized load + `VACUUM` after —
  one `COPY` with many files is always the better pattern
- Manifest files are idempotent and deterministic; `mandatory: true` prevents silent partial loads
- `UNLOAD` with Parquet: every slice writes in parallel — Parquet is ~2x faster and ~6x smaller than CSV
- **Distribution styles**: KEY for large table joins on high-cardinality columns, ALL for
  small dimension tables (<3M rows), EVEN when no join key exists, AUTO as default
- `COMPOUND SORTKEY` = 90% of cases, cheap `VACUUM`; `INTERLEAVED` = brutally expensive
  `VACUUM REINDEX`, never for frequent loads
- Spectrum **cannot** read Glacier Flexible Retrieval or Deep Archive — restore to Standard first, then query
- **Streaming Ingestion**: `CREATE EXTERNAL SCHEMA FROM KINESIS` + Materialized View with
  `AUTO REFRESH YES` — no S3 staging, no Firehose, lowest latency path

**Athena**

- Price = $5 per TB scanned — every optimization saves money directly; Parquet + Snappy +
  Partition Projection brings the same query to ~$0.10
- `CTAS` = cheapest CSV→Parquet conversion without Glue or EMR, but max 100 partitions —
  larger jobs need batched `INSERT INTO`
- **Partition Projection** eliminates `MSCK REPAIR TABLE` entirely — Athena computes
  partitions at query time, zero Catalog lookups
- **Workgroups**: team isolation, `BytesScannedCutoffPerQuery` as cost guardrail, dedicated CloudWatch metrics
- **Federated Query**: Lambda Connectors connect Athena SQL to DynamoDB, RDS, Redshift — no ETL needed
- Keyword map:
  - "Avoid MSCK REPAIR TABLE" → Partition Projection
  - "Cheapest CSV→Parquet" → CTAS
  - "Isolate teams + cap cost" → Workgroups + `BytesScannedCutoffPerQuery`

**Lake Formation, S3 Storage Classes & Data Formats**

- Lake Formation = fine-grained access control at column and row level; not DataBrew (transforms), not Glue (catalogs)
- **Readable by Spectrum**: Standard, Standard-IA, One Zone-IA, Intelligent-Tiering, Glacier Instant Retrieval
- **NOT readable without restore**: Glacier Flexible Retrieval, Deep Archive
- Parquet vs CSV: columnar → reads only needed columns + predicate pushdown;
  strong compression (Snappy/GZIP); 1 TB CSV = $5, 1 TB Parquet ≈ $0.50

**Checkpoint 1: 12/12 ✅**

First objective proof that the new learning approach is working. The StackLession format
translates service mechanics directly into exam-ready decision patterns.

>**What I understood**
>- The difference between the current approach and all previous prep is architectural
  framing — understanding why Redshift distributes data a certain way makes the exam
  questions lose their trick entirely
>- Partition Projection and `CTAS` are the kind of specifics that third-party practice
  tools rarely explain at this depth — this is exactly the layer that the real exam tests
>- 12/12 on day 2 is an early signal, not a guarantee, but it confirms the direction is right

---

## June 16, 2026

**AWS DEA-C01 Retake Prep 2.0 — Day 1**

Today marked the shift from question volume to deep service understanding. The official DEA-C01
results made the real gap obvious: Domain 2 and Domain 3 still need the most work, while
Domain 1 and Domain 4 are already at **Meets Competencies**. That changed the prep strategy
immediately.

**What changed today**

The focus moved away from endless practice exams and into a structured YouTube deep-dive
series with service explanations, keyword mapping, and real exam traps. That format is
finally making the AWS services click in the right context instead of just being recognized
from memorized answer patterns.

Key DEA-C01 traps reinforced today:

- Crawler modes: `CRAWL_EVERYTHING` vs. `CRAWL_EVENT_MODE`
- `DynamicFrame` vs. `DataFrame`
- `DataBrew` vs. `Lake Formation`
- `Kinesis Data Streams` vs. `Firehose` vs. `MSK`

>**What I understood**
>- The main problem was not lack of volume — it was not enough deep knowledge in the
  deciding topics
>- Lambda is only the right fit for short, event-driven Glue work; longer jobs belong to
  Glue or EMR
>- Step Functions Standard and Express are fundamentally different and fixed at creation
>- High `IteratorAge` needs more throughput, not more Lambda concurrency
>- For sub-second or millisecond latency, Data Streams is the correct choice, not Firehose

**New exam date**

The next exam is already booked: **June 29, 2026 at 20:15 Seattle local time**.
The trip to Seattle from **June 24 to July 5** also makes the timing useful for getting a
first real look at the future relocation area.

---

## June 15, 2026

**AWS DEA-C01 Retake: Attempt 2 — Result**

Second attempt. Score: **680/1000** — Fail. Passing threshold: 720.

**What the result says**

Two attempts, two fails. The scores tell a clear story: the preparation methods used so
far — TutorialsDojo, Nex Arc, Neal Davis — do not sufficiently reflect the current
DEA-C01 exam pool. Both times, high practice scores did not translate to the real exam.
That is not a knowledge problem. That is a preparation alignment problem.

The exam pool for DEA-C01 is still evolving and the third-party providers are lagging
behind. This is a documented pattern with newer AWS certifications, and it means the
strategy needs to change more fundamentally before the next attempt.

>**What I understood**
>- A drop from 708 to 680 on a second attempt with significantly more preparation is
  the clearest possible signal that the practice material does not mirror the real
  question pool closely enough — more practice volume on the same sources will not fix this
>- This result does not change the direction — it changes the method. The goal is the same.

**What comes next**

Retake after the mandatory 14-day waiting period. The next preparation cycle will be
built differently: less question volume, more conceptual depth from official AWS sources.

The conviction is still there. This gets solved.

---

## June 14, 2026

**AWS DEA-C01 Retake Prep — Day 12: Final Day Before the Retake**

The day before the exam was not a rest day — it was a clean, confident confirmation pass.
All six Neal Davis practice tests completed, TutorialsDojo missed questions cleared.
Tomorrow at 10:45 CET the cert gets earned.

**What happened today**

- **Neal Davis PT1–PT6** — all six sets completed — **~90% correct across the board**
- **TutorialsDojo missed questions** — 23 flagged questions reviewed and cleared
- No new material, no pressure — just activating the patterns that are already there

>**What I understood**
>- ~90% across all six Neal Davis sets in a single day is the cleanest possible signal
  that the knowledge is not tied to one provider's style — it is genuinely internalized
>- The 23 missed questions from TutorialsDojo were the last remaining rough edges;
  clearing them the day before the exam removes every identified weak spot
>- The feeling of being ready is not wishful thinking — it is backed by two weeks of
  consistent scores above 80% on the hardest available material

---

## June 13, 2026

**AWS DEA-C01 Retake Prep — Day 11: Final Mixed Practice Day**

Today was the last major practice day before the retake on Monday, and the numbers are
still strong across multiple providers. The real takeaway is bigger than the scores: the
amount of AWS knowledge absorbed in a very short time is now showing up as real decision
making, not just memorized patterns.

**Practice Results**

| Source | Questions | Result |
|---|---:|---:|
| Nex Arc PT2 | 65 | **82%** |
| Neal Davis PT3 | 25 | **92%** |
| Neal Davis PT4 | 25 | **86%** |
| Neal Davis PT5 | 25 | **95%** |

Rotating across providers again confirmed the same thing: the service distinctions are
staying sharp even when the question style changes.

**System Design Reflection**

Just for fun, a typical L5 Data & Feature Infrastructure ML Platform system design prompt was generated and discussed. 
The core requirement was a platform for high-volume feature ingestion, low-latency serving, training/serving consistency, and versioned feature access. 
The answer was a real L5-level hit: **Kinesis Data Streams** for streaming ingestion and replay, **Firehose** for managed delivery where no replay was needed, a clear **offline/online feature store split** for training and serving consistency, and **observability** through metrics like CTR, lineage, and skew detection. 
That structure matched the platform problem exactly and made the whole answer feel like a true end-to-end architecture, not a buzzword list.

>**What I understood**
>- DEA-C01 prep has done more than prepare for one certification — it has built the mental model needed to reason about real platform tradeoffs under uncertainty
>- The answer structure for the L5-style question was already strong because the AWS services were used as system components with explicit responsibilities, not just exam options
>- Claude Sonnet being impressed by the reasoning is a side effect of something more important: the conceptual foundation is now broad enough to transfer beyond the exam

---

## June 12, 2026

**AWS DEA-C01 Retake Prep — Day 10: Mixed Practice Day**

Today was about variety and deeper anchoring. Different practice sources, different wording,
same result: the core AWS service patterns are holding up under pressure.

**Practice Results**

| Source | Questions | Result |
|---|---:|---:|
| Nex Arc PT3 | 65 | **87%** |
| Neal Davis PT1 | 25 | **95%** |
| Neal Davis PT2 | 25 | **91%** |

Mixing sources before the June 15 retake is doing exactly what it should: reinforcing the
same concepts through different phrasing so the services are anchored more deeply, not
just recognized from one provider's style.

>**What I understood**
>- Rotating between Nex Arc, TutorialsDojo, and Neal Davis is strengthening the same service patterns from multiple angles, which makes recall more durable
>- 87% on Nex Arc PT3 confirms that the hardest-style questions are still being solved cleanly even without repeating the same provider format every day
>- 95% and 91% on Neal Davis sets show that the fundamentals are stable enough to survive a different question style entirely

---

## June 11, 2026

**AWS DEA-C01 Retake Prep — Day 9: Nex Arc PT4: 91% ✅ + Exam Booked for June 15**

**91% on 65 questions.** Three consecutive Nex Arc sets: 84% → 81% → 91%.
The retake is no longer booked for June 16 — it was moved up to **June 15, 2026 at 10:45 CET**.

**Nex Arc PT4 — 65 Questions — 91% Correct**

Nex Arc practice questions are known to be harder and more complex than the real DEA-C01
exam, and the material is not always fully up to date with the current question pool.
That context matters — and it makes 91% an even stronger signal. This was not a test of
memorized answers. This was a test of whether the underlying AWS reasoning is solid
enough to solve questions that go beyond the scope of the actual exam. It is.

>**What I understood**
>- Three Nex Arc sets in a row above 80%, peaking at 91%, confirms that the knowledge is
  not only stable but actively improving across the hardest available practice material
>- The Nex Arc pool is deliberately harder and partially outdated relative to the real
  DEA-C01 — 91% on that benchmark means the real exam has a comfortable margin built in
>- Booking the exam one day earlier than planned is the right call: the preparation is
  ready, and there is no benefit in waiting

**Exam Booking**

- **Retake exam: June 15, 2026 — 10:45 CET**
- Booked today — one day earlier than originally planned
- 4 days of focused final consolidation remain

---

## June 10, 2026

**AWS DEA-C01 Retake Prep — Day 8: Nex Arc PT5 81% + Full TD Bank 97%**

Two full practice sessions today — one hard, one familiar. Both passed with authority.
6 days until the retake.

**Session Results**

| Source | Questions | Correct |
|---|---:|---:|
| Nex Arc Practice Test 5/6 | 65 | 81% |
| TutorialsDojo full bank (all domains) | 204 | 97% |
| **Total today** | **269** | — |

**What these numbers mean**

- **Nex Arc PT5 at 81%** — back-to-back Nex Arc sets above 80% confirms that the
  hardest available practice material is now consistently solvable, not just occasionally
- **TutorialsDojo 204 questions at 97%** — every single question in the TD catalog
  answered in one session with near-perfect correctness; the domain knowledge is fully
  saturated at this provider's level
- The two sources together cover both extremes: the hardest available questions and the
  broadest available coverage — both at a high level on the same day

>**What I understood**
>- Two consecutive Nex Arc exams above 80% (PT6: 84%, PT5: 81%) is a stronger signal
  than any single result — it proves the performance is stable, not fluked
>- 97% on 204 TD questions in one session means the entire provider question pool is
  now effectively solved; no question in that bank can surprise the retake
>- At this point the retake on June 16 is not a gamble — it is the confirmation of work
  that has already been done

---

## June 9, 2026

**AWS DEA-C01 Retake Prep — Day 7: Nex Arc Practice Exam 6/6: 84%**

The final Nex Arc practice exam — the one that was too complex to finish before the first
real attempt back in May — completed today with **84% correct on 65 questions**.
This is the clearest confidence signal of the entire retake prep phase.

**Context that makes this result significant**

Before the first exam attempt, Nex Arc PT6 was briefly attempted and immediately
abandoned. The question complexity was the direct trigger for purchasing the TutorialsDojo
subscription at the time. Coming back to that exact same test today and scoring 84%
is a measurable, concrete demonstration of how much the knowledge has grown.

**Why Nex Arc PT6 is a strong signal**

- Nex Arc practice questions are noticeably harder and more complex than the real DEA-C01 exam
- The actual exam uses more straightforward framing — Nex Arc deliberately tests deeper
  edge cases and service nuances that go beyond what the exam typically covers
- Scoring **84% on a harder-than-real-exam set** means the buffer going into the retake
  is substantial

>**What I understood**
>- The test that was too difficult to finish before the first attempt is now a clean 84% —
  that is not a coincidence, that is 3 weeks of targeted retake preparation making itself visible
>- If the hardest available practice set yields 84%, the real exam — which is less complex —
  should be well within passing range with comfortable margin
>- The retake on June 16 is no longer a question of whether the knowledge is there;
  it is a formality that the preparation has earned

---

## June 8, 2026

**AWS DEA-C01 Retake Prep — Day 6: Full TutorialsDojo Question Bank Completed**

Today was a milestone session: **204 questions** completed in one push, covering the
remaining TutorialsDojo catalog until every single question in the bank had been answered
at least once. It took nearly **3 hours**, but the result says everything — **85% correct**
on the day, with the latest weighted score now at **81%**.

**What happened today**

- Completed **204 TutorialsDojo questions**
- Finished the **entire TutorialsDojo question catalog**
- Study activity since the reset now shows **5 active study days** and **554 total questions**
- Score trend remains above the pass line and is currently marked **stable**

This is the strongest possible confirmation that the preparation is no longer partial.
There are no more untouched TutorialsDojo questions left.

**Why this matters**

- Finishing every TD question means the full provider coverage has now been exhausted
- **85%** across 204 questions is not a lucky burst — it reflects real endurance,
  pattern recognition, and domain familiarity over a large sample
- From tomorrow onward, a **Nex Arc 65-question practice exam** will be the cleanest
  external benchmark to measure the most honest current level before the retake

>**What I understood**
>- Completing the full TutorialsDojo bank removes uncertainty about whether any major
  practice topic was still untouched — now the focus shifts from coverage to validation
>- An 85% result over 204 questions shows that the knowledge holds not only in short
  bursts, but across long-form fatigue and repetition
>- Tomorrow's Nex Arc set matters because it is the best way to test how much of this
  progress transfers outside the question style that has now become fully familiar

---

## June 7, 2026

**AWS DEA-C01 Retake Prep — Day 5: Domain 3 & 4 Deep Review Day**

54 questions across the two remaining domains — 94% correct. Score trend now at **81%**.
All four domains have now completed at least one dedicated deep review pass since the retake strategy began.

**Session Breakdown**

| Domain | Status |
|---|---|
| D3 Data Operations & Support | ✅ Deep review complete |
| D4 Data Security & Governance | ✅ Deep review complete |
| **Total questions** | **54** |
| **Correctness** | **94%** |

**Score Trend**

- Latest weighted score (last 30d): **81%** — comfortably above the pass threshold
- 4 active study days since reset · all 4 domains reviewed

>**What I understood**
>- D3 and D4 completing at 94% confirms that the weakest domains from the first exam
  attempt are no longer the weak spots — the targeted review strategy closed exactly
  the gaps that cost points on June 1
>- With all four domains deep-reviewed, the remaining prep work before June 16 is
  consolidation and full-exam simulation, not gap-filling
>- 81% trend score on domain-specific practice — where questions are harder to game by
  context — is the strongest signal yet that the retake will land above 720

---

## June 6, 2026

**AWS DEA-C01 Retake Prep — Day 4: Domain 2 Deep Dive Day**

60 questions today across two domains — 97% correct. The score trend is now clearly
above the pass line and marked as **improving**. Latest weighted score: **79%**.

**Session Breakdown**

| Domain | Questions | Result |
|---|---:|---|
| D1 Data Ingestion & Transformation | 7 | ✅ Reinforcement pass |
| D2 Data Store Management | 53 | ✅ Deep dive complete |
| **Total** | **60** | **97% correct** |

**Score Trend**

- Latest weighted score (last 30d): **79%** — above the pass threshold
- Trend: **Improving**
- 3 active study days tracked since reseting TutorialDojos statistics · 250 total questions completed

>**What I understood**
>- 97% on 60 domain questions is not a fluked result — it reflects that core AWS service
  decision patterns are now genuinely stable and accessible under realistic practice conditions
>- Domain 2 at 53 questions deep means data store concepts — Redshift node types, DynamoDB
  partitioning, S3 lifecycle, Aurora vs RDS — are now in a reliable state for exam day
>- The retake on June 16 is not a gamble; the preparation is doing exactly what it was
  designed to do

---

## June 5, 2026

**AWS DEA-C01 Retake Prep — Day 3: Domain 1 Reinforcement Day**

Today was a pure reinforcement session. All **Domain 1** TutorialsDojo practice questions
were answered again, and every wrong answer was reviewed by reading the explanation
**twice**. The result was clear: the knowledge is getting sharper, the patterns are
sticking faster, and the retake is moving in the right direction.

**What I did today**

- Reworked all **Domain 1** TutorialsDojo practice questions
- Reviewed every missed answer with **two full explanation passes**
- Focused on locking in the decision patterns instead of just checking whether an answer was right

The strongest signal from today is not just repetition volume, but the feeling of
progressive clarity. More and more questions are being solved from understanding,
not hesitation.

**Performance signal**

- **95 questions** completed today
- **80% correct** on the day
- Score trend now marked as **improving**
- Latest weighted score shown in the app: **74%**

>**What I understood**
>- Domain 1 is becoming more stable because repeated exposure plus deep explanation review is reducing confusion between similar AWS service patterns
>- Reading the wrong-answer explanations twice forces the difference between “almost knew it” and “actually know it”
>- The retake attempt no longer feels like a hope-based try — it feels like the version that will earn the DEA-C01 certification

---

## June 4, 2026

**AWS DEA-C01 Retake Prep — Day 2: Deep Practice Day**

Today was about refinement, not fundamentals. Two TutorialsDojo 65-question runs and one official Skill Builder practice exam confirmed that the core AWS knowledge is already in place — the remaining gap is sharper decision-making between very similar service patterns.

**Practice Results**

- TutorialsDojo first cold run: **83%**
- TutorialsDojo second cold run: **87%**
- AWS Skill Builder practice exam: **100%** on 20 questions

The wrong answers were not random guesses. In most cases, the correct option had already been considered, which shows that the knowledge is stable but still needs tighter elimination under exam pressure.

>**What I understood**
>- The exam is now less about learning new basics and more about distinguishing close AWS service patterns quickly and accurately
>- The knowledge is already strong enough to eliminate distractors consistently; the remaining work is polishing the small differences that matter most
>- Taking the exam later in Month 4, as planned in my roadmap, would likely have made me even more comfortable. But today already showed that the foundation is in place

---

## June 3, 2026

**AWS DEA-C01 Retake Prep — Day 1: Domain 1 Review + Official Practice + TutorialsDojo Sprint**

First full retake prep day. Three sources, three signals. AWS Skill Builder confirmed
as the right primary strategy — the official framing alone improved answer precision
measurably by end of day.

**AWS Skill Builder | Domain 1 Review — Videos**

- **Lesson 1 — Perform data ingestion**: Kinesis Data Streams vs. Firehose, batch vs.
  streaming patterns, ingestion source types
- **Lesson 2 — Transform and process data**: Glue ETL, Lambda transformations, data
  format conversion (Parquet, ORC)

Key distinction locked in:
- **Firehose** = managed delivery + optional Lambda transformation, least operational
  overhead for streaming-to-S3 pipelines, no replay
- **Kinesis Data Streams** = control + replay + fan-out — use when consumers need
  independent read positions or reprocessing

**AWS Skill Builder | Official Practice Question Set DEA-C01 v2 — 20 Questions**

Score: **13/20 — 65%** · Duration: 18:08 min · Avg. answer time: 54s

| Topic | Mistake | Correct Pattern |
|---|---|---|
| IAM Policy S3 + Lambda | Chose to append `s3:GetObject` to existing policy | Replace `s3:*` with `s3:GetObject` + specific ARN `/prefix/*` — Least Privilege |
| Metadata store + fine-grained permissions | Chose Glue Data Catalog | Lake Formation = DB / Table / Column / Row / Cell level control |
| Redshift + S3 cost-effective 3/12-month retention | Chose wrong tiering | Redshift Spectrum for yearly analysis on S3 + Glacier Deep Archive for >12 months |
| Kinesis + Lambda IteratorAgeMilliseconds high | Chose provisioned concurrency | Reshard + Parallelization Factor + Enhanced Fan-Out — all three together |
| Streaming logs → Parquet → S3 least overhead | Chose Kinesis + EC2 + KCL | Firehose + Lambda transformation → S3 directly |
| Scanned documents full-text search performance | Chose Athena + Parquet | OpenSearch Service = most performance-optimized for full-text search |
| SQS downtime data loss (Select TWO) | Chose delay queue | Increase retention period (up to 14 days) + attach DLQ |

**3 core error patterns from this session:**

- **IAM Least Privilege**: `s3:*` is always wrong when only `s3:GetObject` is needed
- **Service differentiation**: Lake Formation vs. Glue Catalog, OpenSearch vs. Athena, Firehose vs. Kinesis+EC2
- **Multi-select questions**: first instinct lands one correct answer but misses the second

**TutorialsDojo | 40 Questions Sprint**

Score: **86%** — strongest single-session result since retake prep began.

>**What I understood**
>- Official Skill Builder questions use AWS-native framing that is less forgiving;
  TD questions are more pattern-recognizable — both are needed
>- 86% on TD after a focused Skill Builder session confirms the official material
  transfers directly to question performance — strategy working on Day 1
>- Skill Builder doesn't just teach facts; it trains the specific reasoning language
  AWS uses when writing exam questions — that is the retake edge

---

## June 2, 2026

Received the DEA-C01 exam result today: **708/1000** — 12 points below the passing threshold of 720. The retake was booked at the earliest possible date: **June 16, 2026**.

**AWS | DEA-C01 Exam Result Analysis**

- Score: **708** — fail by 12 points.
- Context: the exam was attempted **one full month ahead of roadmap schedule**, originally planned for Month 4 and taken in Month 3.
- The biggest lesson from this result is that the major third-party prep tools used so far — TutorialsDojo, NexArc, and Neal Davis — did not reflect the current exam pool well enough.
- Conclusion: for a newer AWS certification, **official AWS Skill Builder** is now the primary and most trustworthy prep source.

**Domain Breakdown**

| Domain | Weight | Status |
|---|---:|---|
| D1: Data Ingestion & Transformation | 34% | Needs Improvement |
| D2: Data Store Management | 26% | Needs Improvement |
| D3: Data Operations & Support | 22% | Needs Improvement |
| D4: Data Security & Governance | 18% | Needs Improvement |

**Retake Strategy — started immediately**

No cooldown, no self-pity, no wasted day. The recovery plan started the same day the score arrived.

- Switched fully to **AWS Skill Builder** as the only prep source for the retake.
- Started **Domain 1 Review: AWS Certified Data Engineer – Associate (DEA-C01)**.
- Covered:
  - Lesson 1: **Perform data ingestion**
  - Lesson 2: **Transform and process data**

The signal is clear: the miss was small, the gap is fixable, and the strategy is now cleaner than before.

**SQL | Exam Reflection — Copy Schema Without Data**

A useful SQL concept from today's exam reflection:

```sql
CREATE TABLE new_table AS
SELECT *
FROM old_table
WHERE 1 = 0;
```

---

## June 1, 2026

**AWS DEA-C01 | Exam Day ✓ — Result Pending**

The exam is done. 65 questions, real conditions, no practice buffer.
Result pending — AWS takes up to 5 business days for scoring.
Everything that could be prepared has been prepared. Now it waits.

**Pre-Exam Last-Minute Review**

Final session focused on the highest-density differentiation patterns:

- **Kinesis Streams** = control + replay; **Firehose** = managed delivery, no replay
- Sliding and tumbling windows → always **Managed Flink (Kinesis Data Analytics)**,
  never Firehose or Lambda alone
- **MSK** when the requirement mentions Kafka compatibility or existing Kafka ecosystem
- **Glue Schema Registry** for schema management and evolution in streaming pipelines
- Passing threshold: approximately 36 of 50 scored questions correct
  (15 of 65 are unscored pilot questions and do not count toward the result)

**What the Real Exam Taught**

Several questions covered topics that appeared in none of the major practice tools —
not NexArc, not TutorialsDojo, not Neal Davis.

>**What I understood**
>- DEA-C01 has been live since 2024 and its question pool evolves faster than
  third-party prep providers can update their material — recycled questions with
  surface-level rewording are not a reliable map of the current exam
>- Providers have no insider access to the active pool; their coverage reflects
  what was documented at launch, not what AWS has added since
>- The questions that were unfamiliar today were solvable through first-principles
  reasoning — knowing *why* a service exists and what problem it solves beats
  memorizing which answer a practice tool marks correct

The clearest takeaway from today: conceptual understanding is the only prep strategy
that transfers to questions no practice set has ever seen. Memorization has a ceiling.
Understanding does not.

**Sprint — Complete**

| Date | Activity | Result |
|---|---|---|
| May 22 | Set 1 Cold | 51% |
| May 24 | Set 2 Cold | 63% |
| May 27 | Set 3 | 75% ✅ |
| May 29 | Set 4 Cold | 68% |
| May 30–31 | 52 + 52 Missed Questions | Consolidated |
| **Jun 1** | **DEA-C01 Real Exam** | **⏳ Result pending** |

---

## May 31, 2026

**AWS DEA-C01 | Practice Exam Sprint — Day 21: Final Repetition — Exam Tomorrow**

Last day before the real exam. Same 52 missed questions from yesterday — repeated in
full. Exam booked for June 1, 2026. Tomorrow it counts.

**What today was about**

This was not a new session — it was a deliberate second pass over the exact same 52
questions reviewed yesterday. The goal was not discovery but consolidation: confirm that
the patterns locked in yesterday are still accessible today without re-reading
explanations. Repetition on the day before an exam is not cramming — it is making sure
the right mental pathways are the last ones activated before the real thing.

>**What I understood**
>- Repeating the same missed questions on back-to-back days targets active recall
  over passive re-reading — the brain retrieves the reasoning rather than just
  recognizing it, which is exactly the mechanism the real exam will test
>- The 90-minute TutorialsDojo timer created artificial pressure that does not exist
  in the real 130-minute DEA-C01 — tomorrow's exam gives roughly 2 minutes per
  question, enough space to apply the elimination patterns that were compressed in
  the practice sets
>- The sprint covered every major domain gap across 21 days: D1 Ingestion stabilized,
  D3 Operations reviewed twice, D4 Security consolidated — the knowledge is there

**Full Sprint — Final State**

| Date | Activity | Result |
|---|---|---|
| May 22 | Set 1 Cold | 51% |
| May 24 | Set 2 Cold | 63% |
| May 27 | Set 3 | 75% ✅ |
| May 29 | Set 4 Cold | 68% |
| May 30 | 52 Missed Questions review | Exam booked |
| **May 31** | **52 Missed Questions — second pass** | **Ready ✅** |

---

## May 30, 2026

**AWS DEA-C01 | Practice Exam Sprint — Day 20: Final Review Before Exam**

Last prep day before the real thing. 52 missed questions reviewed in full.
Confidence reading: at least 70% of the errors were recognized as known material on
re-attempt — not knowledge gaps, but pressure-induced mistakes. Exam booking confirmed
for tomorrow.

**What the missed questions review revealed**

The majority of errors across the TutorialsDojo sets trace back to one structural factor:
TutorialsDojo's default timer runs at 90 minutes for 65 questions — significantly tighter
than the real DEA-C01 format of 130 minutes for 65 questions. That gap created artificial
time pressure that pushed snap decisions on questions where the correct reasoning was
already available. Under real exam conditions, that pressure disappears.

>**What I understood**
>- 70%+ of the reviewed missed questions were answered correctly on re-attempt without
  hints — the knowledge is there; the errors were execution errors under compressed time,
  not conceptual gaps
>- The real DEA-C01 gives 2 minutes per question vs. roughly 83 seconds on TutorialsDojo
  default — that extra time per question is the exact buffer needed for the Kinesis stack
  and IAM role elimination patterns that caused the most damage
>- D3 Operations, D2 Store, and D4 Security were today's focus; after this review cycle
  all four domains have now had at least one dedicated consolidation pass

**Full Sprint — Final Snapshot**

| Date | Activity | Result |
|---|---|---|
| May 22 | Set 1 Cold | 51% |
| May 24 | Set 2 Cold | 63% |
| May 27 | Set 3 | 75% ✅ |
| May 29 | Set 4 Cold | 68% |
| **May 30** | **52 Missed Questions — final review** | **Exam booked ✅** |

---

## May 29, 2026

**AWS DEA-C01 | Practice Exam Sprint — Day 19: TutorialsDojo Set 4 Cold — 68%**

Fourth complete TutorialsDojo exam — no pauses, full exam conditions, 90 minutes timer.
68% — two points below the passing threshold. D1 Ingestion is now stable.
D3 Operations is the remaining main blocker. Exam moved to May 31, review day tomorrow.

**TutorialsDojo Set 4 — Cold Results**

| Domain | Score |
|---|---|
| D1 Data Ingestion & Transformation | 77% ✅ |
| D4 Data Security & Governance | 67% ⚠️ |
| D2 Data Store Management | 65% ⚠️ |
| D3 Data Operations & Support | 57% |
| **Total** | **68%** |

**Full TutorialsDojo Progression**

| Date | Set | Score |
|---|---|---|
| May 22 | Set 1 Cold | 51% |
| May 24 | Set 2 Cold | 63% |
| May 27 | Set 3 | 75% ✅ |
| May 29 | Set 4 Cold | 68% |

>**What I understood**
>- D1 Ingestion at 77% is now stable — the Kinesis stack, Glue triggers, and DMS
  nuances that were the main gap two days ago have consolidated after the missed
  questions review
>- D3 Operations at 57% is the clearest remaining blocker — CloudWatch alarms,
  Glue job monitoring, EMR troubleshooting, and Redshift WLM are the specific gaps
>- The 68% under full uninterrupted exam conditions is a more honest signal than
  any previous result — two points from threshold with one targeted review day
  remaining is a realistic and closeable gap

**Decision: Exam on May 31**

68% under real conditions is close but not stable enough to walk in without one more
consolidation pass. A review-only day tomorrow targeting D3, D2, and D4 specifically
is the right call. One extra day of precision review is better than an unnecessary
risk on an exam that is clearly within reach.

Tomorrow: D3 Operations (CloudWatch, Glue Monitoring, EMR), D2 Store (RA3 vs DC2,
DynamoDB partitioning, Aurora vs RDS vs Redshift), D4 Security (KMS key types,
Lake Formation, Glue IAM roles).

---

## May 28, 2026

**AWS DEA-C01 | Practice Exam Sprint — Day 18: TutorialsDojo Missed Questions Review**

No new exam today — targeted work on the weakest points only.
TutorialsDojo automatically tracks all questions answered incorrectly across every set.
54 of those flagged questions re-attempted and reviewed in full today.

**Why this review format is the most precise available**

After three complete sets, TutorialsDojo has automatically built a profile of the real
gaps — not a random sample, but the exact questions where the decision pattern is not
yet stable. Reviewing only these 54 questions removes all noise from already-known
material and targets exclusively the concepts that have cost points across multiple sessions.

This is the difference between practicing a lot and practicing correctly.

>**What I understood**
>- Missed Questions mode is more efficient than a full set at this stage —
  every minute goes toward a confirmed gap, not toward questions that are already solid
>- The questions that appear in the missed list across multiple sets are the ones the
  real exam will most likely test in a similar form; locking them in now removes
  the highest-probability error sources before Set 4
>- Tomorrow's Set 4 cold (130 minutes uninterrupted) will be the cleanest readiness
  signal of the entire sprint — no review boost, no warm-up, just stable knowledge

**Full TutorialsDojo Progression**

| Date | Activity | Result |
|---|---|---|
| May 22 | Set 1 Cold | 51% |
| May 22–23 | Set 1 deep review (32 questions) | Error pattern analysis |
| May 24 | Set 2 Cold | 63% |
| May 25 | 71 questions deep review | Framework depth built |
| May 26 | 96 questions mixed | 73% ✅ |
| May 27 | 47 warm-up + Set 3 | 75% ✅ PASSED |
| **May 28** | **54 Missed Questions deep review** | **Gaps targeted directly** |

---

## May 27, 2026

**AWS DEA-C01 | Practice Exam Sprint — Day 17: TutorialsDojo Set 3 — 75% PASSED ✅**

Third complete TutorialsDojo exam — 75% on 65 questions. Three domains above 79%.
+24 percentage points across three cold sets in 5 days of active work.

**TutorialsDojo Set 3 — Results**

| Domain | Score |
|---|---|
| D4 Data Security & Governance | 83% ✅ |
| D2 Data Store Management | 82% ✅ |
| D3 Data Operations & Support | 79% ✅ |
| D1 Data Ingestion & Transformation | 64% ⚠️ |
| **Total** | **75% ✅** |

**Full TutorialsDojo Progression**

| Date | Set | Score | Delta |
|---|---|---|---|
| May 22 | Set 1 Cold | 51% | — |
| May 24 | Set 2 Cold | 63% | +12% |
| May 27 | Set 3 | 75% ✅ | +12% |

>**What I understood**
>- D4 Security at 83% and D2 Store at 82% are the clearest proof that deep review
  works — both were the main blockers in Set 1 and are now the two strongest domains
>- D1 Ingestion dropped back to 64% after briefly hitting 73% in Set 2 — it is not
  stably anchored yet; Kinesis Streams vs. Firehose vs. Analytics, Glue trigger logic,
  and DMS nuances need one more targeted review cycle
>- The warm-up session of 47 questions before the exam activated the keyword
  elimination pattern — mental operating temperature matters under exam conditions

**Booking Status**

Booking trigger was: 2 consecutive cold sets above 70%.
Set 2 came in at 63% — below threshold. Set 3 at 75% — passed.
That is not yet two consecutive results above 70%. Set 4 is the decision point:
70%+ on Set 4 with D1 above 65% means the exam gets booked immediately.

---

## May 26, 2026

**AWS DEA-C01 | Practice Exam Sprint — Day 16: TutorialsDojo 73% — First Pass Threshold Hit**

96 questions from the TutorialsDojo pool completed today — 73% correct.
First time crossing the 70% TutorialsDojo pass threshold. 51% → 63% → 73% in 5 days.

**TutorialsDojo Full Progression**

| Date | Questions | Result | Type |
|---|---|---|---|
| May 22 | 65 | 51% | Set 1 Cold |
| May 23 | — | Deep Review | Set 1 full explanation review |
| May 24 | 65 | 63% | Set 2 Cold |
| May 25 | 71 | Deep Review | TD question bank full review |
| **May 26** | **96** | **73% ✅** | **Mixed / review-supported** |
| **Cumulative** | **204** | | |

>**What I understood**
>- 73% is meaningful but not yet the booking signal — it is review-supported,
  meaning previous exposure to overlapping questions contributed to the score;
  Set 3 cold (130 minutes, no pause, no prior exposure) is the real readiness test
>- The 51% → 63% → 73% progression in 5 days is a direct result of three things:
  understanding every mistake instead of just marking it, reading TD explanations
  in full for why wrong options fail, and applying keyword elimination before clicking
>- If Set 3 cold holds above 70% with no domain below 65%, the exam gets booked

Two consecutive cold sets above 70%, no domain below 65%.
Set 3 cold is the next test — 130 minutes uninterrupted, no review boost.
That result will determine whether the exam gets booked immediately.

---

## May 25, 2026

**AWS DEA-C01 | Practice Exam Sprint — Day 15: TutorialsDojo Deep Review — 71 Questions**

No new cold exam today — 71 questions from the TutorialsDojo DEA-C01 question bank
reviewed in full. Every explanation read completely. No question skipped.

**What today built**

- 71 questions across the full TutorialsDojo DEA-C01 pool (204 total questions)
  re-attempted and reviewed end to end
- Every explanation read in full — not just what is correct, but why every
  other option fails to meet all constraints simultaneously
- Tangible improvement in decision-framework clarity across all four domains

>**What I understood**
>- TutorialsDojo explanations are more valuable than the score — they explain the
  single constraint that makes exactly one answer correct and all others almost-correct;
  that is the precise skill DEA-C01 tests on every question
>- Active error context builds faster retention than passive reading — reviewing a
  question where the wrong choice was made creates a stronger memory trace than
  reading the same material without a concrete mistake attached to it
>- The review-to-cold-transfer proved on Set 2 (51% → 63%); working through the
  broader question bank today should produce the same lift on the next cold attempt

**TutorialsDojo Sprint — Full Progression**

| Date | Activity | Result |
|---|---|---|
| May 22 | Set 1 Cold | 51% |
| May 22 | Set 1 wrong-answer review | 32 questions analyzed |
| May 23 | Set 1 re-attempt + flashcards | Keyword pattern confirmed |
| May 24 | Set 2 Cold | 63% (+12%) |
| May 25 | 71 questions from TD question bank — full review | Framework depth built |

---

## May 24, 2026

**AWS DEA-C01 | Practice Exam Sprint — Day 14: TutorialsDojo Set 2 Cold 63%**

Second cold TutorialsDojo exam completed — 63% on 65 fresh questions.
+12 points from Set 1. D1 Ingestion is now stable above threshold.
D2, D3, and D4 are the remaining three domains to close before booking.

**TutorialsDojo Set 2 — Cold Results**

| Domain | Score |
|---|---|
| D1 Data Ingestion & Transformation | 73% ✅ |
| D2 Data Store Management | 59% |
| D3 Data Operations & Support | 57% |
| D4 Data Security & Governance | 58% |
| **Total** | **63%** |

**TutorialsDojo Progression**

| Set | Score | Delta |
|---|---|---|
| Set 1 — Cold | 51% | — |
| Set 2 — Cold | 63% | +12% |

>**What I understood**
>- The +12 point jump is a direct result of the Set 1 deep review and flashcards —
  D1 went from 55% cold to 73% cold; the review-to-next-set transfer is working
>- D2, D3, and D4 all sitting between 57–59% means no single domain is collapsing —
  they are all close to threshold and all need the same precision work, not new topics
>- The 30-minute pause during today's session means the 63% is solid but not yet
  tested under full 130-minute continuous exam pressure; that stamina needs to be
  built before exam day

**Honest Assessment**

63% is not "almost there" and not "a problem" — it is an honest intermediate level.
The last 7 points to the 70% TutorialsDojo pass threshold are not a volume problem.
They are a precision problem: D2, D3, and D4 each have specific sub-topics where its 
crucial to have deep knowledge about the DEA-C01 relevant topics.

DEA-C01 is a 65-question, 130-minute exam with a passing score of 720/1000.
TutorialsDojo is generally considered exam-representative at a 70–72% pass level.
The gap between today's result and exam readiness is measurable and closeable —
Set 2 deep review, flashcards for D2/D3/D4, and one full uninterrupted 130-minute
session are the three concrete next steps.

>**What I understood**
>- Fine tuning is the correct description of where the prep is right now — the
  foundation is solid across all four domains, the variance is in edge cases and
  multi-service decision points that require one more deliberate review pass
>- Continuous 130-minute exam stamina is a separate skill from knowing the content —
  it needs to be practiced explicitly before sitting the real exam

---

## May 23, 2026

**AWS DEA-C01 | Practice Exam Sprint — Day 13: TutorialsDojo Set 1 Deep Review**

No new exam today — full deep review instead. All 32 wrong answers from Set 1
re-attempted, fully read with explanations, and the hardest ones converted to flashcards.
Not moving forward until the mistakes are understood.

**Two Concepts Locked In Today**

**EKS + EC2 Nodes — Lowest Latency Storage**
- Question: containers on EKS EC2 nodes process distinct datasets, no sharing between
  containers — which storage has the LOWEST latency?
- Answer: ephemeral RAM-backed volume (emptyDir with `medium: Memory` in Kubernetes)
- Why: RAM storage has zero network hops and no disk I/O — it is physically on the node;
  since no sharing or persistence is required, EBS, EFS, and S3 are all overkill
- Keyword map: `"LOWEST latency"` + `"no sharing"` + `"EKS on EC2"` → ephemeral RAM volume;
  as soon as "sharing" or "persistence" appears, the answer changes

**SageMaker Canvas — Least Operational Overhead for Churn Prediction**
- Question: video streaming company has a dataset with nulls, duplicates, and irrelevant
  data; needs binary classification model with LEAST operational overhead
- Answer: SageMaker Canvas automated data cleansing + built-in binary classification
- Why: Canvas is a no-code ML tool — no infrastructure management, no Glue jobs,
  no custom training pipelines; it handles data prep and model training in one place
- Keyword map: `"LEAST overhead"` + `"data cleaning"` + `"binary classification"` → SageMaker Canvas;
  as soon as "custom model" or "existing pipeline" appears, Canvas is wrong

>**What I understood**
>- Both questions follow the exact same pattern identified yesterday — one keyword in
  the question eliminates every other answer if actively searched for before clicking
>- The keyword-elimination step is not automatic yet — it has to be a deliberate conscious
  check before locking in any answer; today's review confirmed this is the last gap

**Keyword Elimination Pattern — Confirmed Across 4 Questions**

| Question | Decisive Keyword | Eliminates |
|---|---|---|
| EKS Storage | `"LOWEST latency"` + `"no sharing"` | EBS, EFS, S3 — all have network latency |
| SageMaker Churn | `"LEAST operational overhead"` | Glue jobs, custom training, manual pipelines |
| Redshift KMS | `"compliance"` | Default and AWS-managed keys |
| DynamoDB Hot Partition | `"hot partition"` | LSI and GSI — indexes do not fix partition distribution |

>**What I understood**
>- DEA-C01 is a different exam category from CLF-C02 — CLF tests concepts,
  DEA tests architecture decisions under constraints; every question has 2–4 plausible
  answers and the exam systematically penalizes half-knowledge
>- Flashcards for hard questions are the correct next step — multi-service AWS
  combinations are not retained through reading, only through repeated retrieval with context
>- The method is confirmed: deep review before moving to the next set produces more
  durable knowledge than stacking new cold attempts on unreviewed mistakes

---

## May 22, 2026

**AWS DEA-C01 | Practice Exam Sprint — Day 12: TutorialsDojo Set 1 Cold 51%**

First complete TutorialsDojo exam — 65 questions cold. Closest source to the real
DEA-C01 difficulty and style. 51% is the honest baseline on the most representative
material available.

**TutorialsDojo Set 1 — Cold Results**

| Domain | Score |
|---|---|
| D3 Data Operations & Support | 71% ✅ |
| D1 Data Ingestion & Transformation | 55% |
| D4 Data Security & Governance | 42% |
| D2 Data Store Management | 35% |
| **Total** | **51%** |

**Exam Source Comparison**

| Source | Score | Exam Proximity |
|---|---|---|
| Nex Arc (best) | 81% | Harder than real exam |
| Nikolai Schuler V1 | 70% cold | Easier than real exam |
| TutorialsDojo Set 1 | 51% cold | Closest to real exam |
| Booking target | 75%+ (twice in a row) | — |

>**What I understood**
>- 51% cold on the most exam-representative source available is a clear and honest
  signal — the foundation is there but precision on AWS-specific decision points is not
>- The pattern across 32 wrong answers is not a knowledge gap — it is a reading
  precision problem; the right area gets identified, then the most similar answer gets
  chosen instead of the most precise one
>- D2 and D4 are the same consistent blockers: DynamoDB partitioning logic, Redshift
  node types, KMS key type distinctions, and Lake Formation governance

**Two Concepts Locked In From Review**

**Redshift KMS Encryption — Compliance always means CMK**
- Chose: default Redshift KMS key with periodic rotation via console
- Correct: Customer-managed KMS key (CMK)
- Why: the default Redshift key is AWS-managed — the customer does not control rotation;
  compliance requirements always require CMK because only CMK puts control in the customer's hands
- Keyword map: `"compliance"` + `"encryption"` → always CMK, never AWS-managed or default key

**DynamoDB Hot Partitions — Index is not the fix**
- Chose: LSI on PRODUCT_ID
- Correct: new DynamoDB table with PRODUCT_ID as partition key
- Why: LSI and GSI provide alternative query paths but use the same physical partitions —
  hot partitions stay hot regardless of indexes; only a higher-cardinality partition key
  distributes load across more physical partitions
- Keyword map: `"hot partition"` → better partition key, not an index

>**What I understood**
>- Both mistakes follow the same pattern: the correct domain was identified but the
  most similar answer was chosen instead of the most precise one — one extra step
  is needed before clicking: *"which keyword in the question eliminates my answer?"*
>- Compliance + encryption is a one-answer scenario on DEA-C01 — CMK every time;
  AWS-managed keys exist for convenience, not compliance control
>- DynamoDB indexes solve query patterns, not partition pressure — this distinction
  is tested in multiple forms across every practice set

---

## May 21, 2026

**AWS DEA-C01 | Practice Exam Sprint — Day 11: Nikolai Schuler 70% + TutorialsDojo 57%**

Two new exam sources added to the prep stack today. First contact with TutorialsDojo —
widely considered the closest match to the real DEA-C01 difficulty and question style.

**Nikolai Schuler Course-Internal Exam + TutorialsDojo — Results**

| Source | Score | D1 Ingestion | D2 Store | D3 Ops | D4 Security |
|---|---|---|---|---|---|
| Nikolai Schuler — Cold | 70% | 58% | 86% | 76% | 71% |
| TutorialsDojo — First 23 questions | 57% | — | — | — | — |

**What Each Source Is Worth**

| Source | Difficulty | Exam Proximity | Current Score |
|---|---|---|---|
| Nex Arc | Very Hard | Harder than real exam | 73–81% best |
| Nikolai Schuler (course-internal) | Medium | Easier than real exam | 70% cold |
| TutorialsDojo | Hard | Closest to real exam | 57% Day 1 |
| Real DEA-C01 | Hard | — | — |

>**What I understood**
>- 70% cold on Nikolai Schuler is a positive signal but not a reliable readiness
  indicator — the community consensus is that it is more conceptual and less
  trap-heavy than the actual exam; it confirms foundation, not exam readiness
>- 57% on first TutorialsDojo contact is not a step back — it is the most honest
  calibration available; new question style, new trap patterns, first attempt
>- TutorialsDojo + Nex Arc in parallel is the correct final stack — one mirrors
  real exam style, the other builds depth beyond what the exam requires

**Plan to Exam Day**

Both stacks run in parallel from here — TutorialsDojo for realistic calibration,
Nex Arc for depth. The review loop stays the same: cold attempt, full wrong-answer
review, repeat. At this pace the exam gets booked by end of May.

---

## May 20, 2026

**AWS DEA-C01 | Practice Exam Sprint — Day 10: PT5 V1 + PT4 V2**

Two tests today — a cold start on a brand new set and a review attempt on PT4.
D2 Data Store hit 82% cold for the first time. D4 Security remains the consistent gap.

**Nex Arc PT5 V1 — Cold + PT4 V2 Results**

| Test | Score | D1 Ingestion | D2 Store | D3 Ops | D4 Security |
|---|---|---|---|---|---|
| PT5 V1 — Cold | 60% | 59% | 82% | 43% | 50% |
| PT4 V2 — Review | 70% | 73% | 71% | 73% | 64% |

>**What I understood**
>- D2 Data Store at 82% cold is the clearest sign yet that Redshift, DynamoDB,
  and OpenSearch concepts have consolidated — this domain was at 29% cold on Day 4
>- D3 Operations dropping to 43% on a fresh set is a reminder that Nex Arc rotates
  traps across domains — stability on one set does not guarantee stability on another
>- D4 Security at 50% cold and 64% after review is the last consistent blocker;
  Lake Formation, KMS, and S3 Object Lock edge cases are the remaining precision gaps

---

## May 19, 2026

**AWS DEA-C01 | Practice Exam Sprint — Day 9: PT4 Cold Start 64%**

One full attempt today — PT4 V1 cold. Strongest cold baseline of the entire sprint.
The review day on May 18 had a direct and measurable impact on today's score.

**Nex Arc PT4 V1 — Cold Results**

| Domain | Score |
|---|---|
| D1 Data Ingestion and Transformation (22 questions) | 68% |
| D2 Data Store Management (17 questions) | 59% |
| D3 Data Operations and Support (15 questions) | 73% |
| D4 Data Security and Governance (11 questions) | 55% |
| **Total** | **64%** |

**Cold-Start Progression — All Practice Tests**

| Test | V1 Cold | Delta vs PT1 |
|---|---|---|
| PT1 | 43% | — |
| PT2 | 41% | -2% |
| PT3 | 47% | +4% |
| PT4 | **64%** | **+21%** |

>**What I understood**
>- The +21% jump from PT1 to PT4 cold is entirely attributable to the May 18 review day —
  systematic wrong-answer review across three test sets transferred directly into
  a stronger cold baseline on brand new questions
>- D2 Data Store Management went from 29–35% cold across PT1–PT3 to 59% cold today —
  that is the review system working exactly as intended
>- D4 Security at 55% is the only domain consistently below the pass line;
  Lake Formation fine-grained access, KMS key policies, and S3 Object Lock modes
  are the three remaining concrete gaps

**Reading Precision — Confirmed as the Highest Lever**

Slowing down and reading every keyword before selecting an answer made a bigger
difference today than any single new topic studied. The cold score improvement from
41% to 64% is not only new knowledge — it is more deliberate reading under exam conditions.

At 64% cold, the pass threshold of 75% is 11 points away — and PT4 V2 after full
wrong-answer review should push into the 78–82% range based on the consistent
V1 → V2 delta across every previous test.

>**What I understood**
>- Precision reading is now the single highest-leverage skill remaining before exam day —
  the knowledge is largely there, the margin is in reading every question completely
  before locking in an answer
>- 64% cold on the hardest available practice material is not a gap — it is a confirmation
  that the exam is ready to be booked; PT4 V2 will confirm the final readiness level

---

## May 18, 2026

**AWS DEA-C01 | PT1 / PT2 / PT3 Review Day**

Today focused on reviewing all wrong answers from the V2 attempts of PT1, PT2,
and PT3. The main takeaway was not a new topic gap, but a pattern of small,
exam-critical details getting overlooked.

**What I learned**

- **Keyword sensitivity:** a single word in the question or answer choice can change
  the correct answer completely
- **Reading speed vs. precision:** rushing through practice exams is costing points;
  slower reading is producing better results than trying to finish fast
- **Decision words:** terms like maximum, least cost, best, most efficient,
  within a partition, across all partitions, incremental, and full crawl
  are often the entire exam signal

>**What I understood**
>- The biggest mistakes right now are not knowledge gaps — they are careless reading
  errors caused by moving too quickly through the question
>- DEA-C01 is deliberately designed around small wording differences, so the real skill
  is not just knowing AWS services but spotting the exact phrase that changes the answer
>- Slowing down is currently more productive than pushing for speed;
  precision is the highest-leverage improvement for the next practice exams

**Current focus**

- Read every question twice!
- Check every answer option for the one decisive word
- Do not jump to the first plausible answer under time pressure
- Prioritize precision over speed

---

## May 17, 2026

**AWS DEA-C01 | Practice Exam Sprint — Day 7: Nex Arc PT3 47% → 73%**

Two full attempts on Nex Arc PT3 today — completely fresh questions again.
Cold baseline at 47% (already above PT1 and PT2 cold starts), closed at 73% after review.
The review loop is compressing faster with every new test set.

**Nex Arc PT3 — Full Progression**

| Attempt | Score | D1 Ingestion | D2 Store | D3 Ops | D4 Security |
|---|---|---|---|---|---|
| V1 — Cold | 47% | 64% | 35% | 47% | 36% |
| V2 — After Review | 73% | 77% | 65% | 87% | 64% |

**Delta V1 → V2**

| Domain | V1 | V2 | Delta |
|---|---|---|---|
| D1 Ingestion | 64% | 77% | +13% |
| D2 Store | 35% | 65% | +30% |
| D3 Ops | 47% | 87% | +40% |
| D4 Security | 36% | 64% | +28% |

>**What I understood**
>- PT3 cold start at 47% is already above PT1 and PT2 (both 41% cold) — knowledge
  from previous sets is transferring across test sessions, not just within them
>- D3 Operations & Support from 47% to 87% in one day confirms the review loop works
  even on domains that felt unstable — the pattern is consistent across every session
>- D2 and D4 are the only remaining blockers before the 75% passing threshold;
  both need one more targeted review session before PT3 V3 tomorrow

**Concept Locked In — DynamoDB GSI vs. LSI**

Scenario from PT3: gaming company stores session data with SessionID as Partition Key
and Timestamp as Sort Key. Only 2% of sessions are ACTIVE. How to query active sessions
efficiently with minimal cost?

- **Wrong answer:** LSI with SessionID as Partition Key and Status as Sort Key
- **Why wrong:** an LSI uses the same Partition Key as the base table — querying by
  Status across all SessionIDs is impossible because you would need to know the
  SessionID first; LSI only enables alternative sort key patterns *within* a partition
- **Correct answer:** GSI with Status as Partition Key — enables a direct table-wide
  query for Status = 'ACTIVE' without knowing SessionID; since only 2% of items have
  Status = 'ACTIVE', the index is small and cost-efficient (Sparse Index principle)

Keyword map:
- `"query across all partitions"` → always **GSI**
- `"alternative sort key within a partition"` → **LSI**
- `"sparse index on low-cardinality attribute"` → **GSI** (cost-efficient when few items carry the attribute)

>**What I understood**
>- The GSI vs. LSI trap is one of the most common wrong answers on DEA-C01 —
  the key is whether the query needs to cross partition boundaries; if yes, LSI cannot help
>- Sparse Index is a cost optimization pattern, not just a data model concept —
  when only a small percentage of items carry an attribute, a GSI on that attribute
  stays small and cheap; this is the correct framing for the exam scenario
>- This concept maps directly to Feature Store design: sparse feature attributes
  should use selective indexes, not full-table scans

**Full Sprint Progression — All Practice Tests**

| Test | V1 Cold | V2 | V3 | Best |
|---|---|---|---|---|
| PT1 | 43% | 64% | 81% | **81%** |
| PT2 | 41% | 73% | — | 73% |
| PT3 | 47% | 73% | — | **73%** |

The plateau at 73% across PT2 V2 and PT3 V2 is a clear signal — D2 Store Management
and D4 Security are the two remaining gaps before consistent 80%+ on fresh material.

---

## May 16, 2026

**AWS DEA-C01 | Practice Exam Sprint — Day 6: Nex Arc PT2 41% → 73%**

Two full attempts on Nex Arc PT2 today — completely new questions, no overlap with PT1.
Cold start at 41%, closed the day at 73% after the review loop. +32 percentage points
in one day, consistent with every previous session in this sprint.

**Nex Arc PT2 — Full Progression**

| Attempt | Score | D1 Ingestion | D2 Store | D3 Ops | D4 Security |
|---|---|---|---|---|---|
| V1 — Cold | 41% | 55% | 29% | 27% | 55% |
| V2 — After Review | 73% | 95% | 65% | 60% | 64% |

**Delta V1 → V2**

| Domain | V1 | V2 | Delta |
|---|---|---|---|
| D1 Ingestion | 55% | 95% | +40% |
| D2 Store | 29% | 65% | +36% |
| D3 Ops | 27% | 60% | +33% |
| D4 Security | 55% | 64% | +9% |

>**What I understood**
>- PT2 is a completely different question set from PT1 — knowledge does not transfer
  automatically between sets; it has to be locked in domain by domain through review
>- D3 Operations & Support at 27% in V1 was the new weak point — different from PT1
  where D3 was the most stable domain; Nex Arc deliberately rotates the hard questions
  across domains to prevent pattern-matching without real understanding
>- D1 Ingestion hitting 95% in V2 confirms that Kinesis, Glue ETL, and DMS are now
  fully solid — the same domain that caused the most variance in the early sprint days

**Concept Locked In — CloudTrail Log File Integrity Validation**

Scenario from PT2: a financial company must cryptographically verify that CloudTrail
logs stored in S3 have not been tampered with.

- **Solution:** enable Log File Integrity Validation on the trail
- **Mechanism:** SHA-256 hashing + SHA-256 with RSA digital signature on every log file
- AWS delivers hourly **Digest Files** to the S3 bucket — each digest covers all
  log files delivered in that hour
- **Verification:** `aws cloudtrail validate-logs --trail-arn <arn> --start-time <time>`
- Detects deletion, modification, and forgery of log files

Keyword map:
- `"cryptographically verify logs"` → CloudTrail log file integrity validation
- `"tamper-evident logs"` → CloudTrail log file integrity validation
- `"regulatory audit log files"` → `validate-logs` CLI command

>**What I understood**
>- Log File Integrity Validation is a D4 scenario question that appears in multiple
  forms — the keyword triggers are always around cryptographic proof and tamper detection
>- The digest file mechanism is what makes this different from simply storing logs in S3 —
  S3 alone does not prove the logs were not modified; the digest + signature chain does
>- This concept maps directly to data integrity requirements in production ML pipelines —
  audit trails for feature data transformations follow the same tamper-evidence principle

---

## May 15, 2026

**AWS DEA-C01 | Practice Exam Sprint — Day 5: Nex Arc 41% → 81% in One Day**

Three attempts on Nex Arc PT1 today with full wrong-answer review between each session.
+40 percentage points in a single day on material harder than the real exam.

**Nex Arc PT1 — Full Progression**

| Attempt | Score | D1 Ingestion | D2 Store | D3 Ops | D4 Security |
|---|---|---|---|---|---|
| V1 (May 14) | 43% | 59% | 29% | 40% | 27% |
| V2 (May 15) | 64% | 77% | 41% | 73% | 64% |
| V3 (May 15) | 81% | 95% | 71% | 73% | 82% |

>**What I understood**
>- D4 Security went from 27% to 82% in two review sessions — the review loop
  converts wrong answers into locked knowledge faster than any passive study method
>- D1 Ingestion hit 95% by V3 — Kinesis, Glue Streaming ETL, and MSK decision logic
  are now fully internalized after being the main gap on Day 1
>- D2 Data Store at 71% on Nex Arc translates to well above passing on the real exam —
  it is the last remaining variable but no longer a blocker

**Key Concepts Locked In Today**

- **OpenSearch Serverless collection types:** search = full-text, millisecond response;
  time-series = log analytics, metrics, time-based data; vector-search = ML embeddings,
  semantic similarity, RAG pipelines — got this wrong in V1, will never miss it again
- **Lake Formation fine-grained access:** column-level security via LF-Tags applied
  at the table level; row-level filtering through data filters — operates at the catalog
  layer, not at S3 storage; entirely different from bucket policies
- **DynamoDB Streams vs. Kinesis Data Streams for CDC:** DynamoDB Streams = 24h
  retention, native integration, free; Kinesis = up to 365 days, more consumers,
  costs extra — choose Kinesis when downstream consumers need extended replay or fan-out
- **Step Functions error handling:** Retry = same state, exponential backoff with
  MaxAttempts and IntervalSeconds; Catch = different fallback state when all retries
  exhausted; ResultPath preserves error info — never confuse the two
- **Redshift WLM:** Automatic WLM lets Redshift allocate memory dynamically;
  Manual WLM uses fixed queues and concurrency slots; Short Query Acceleration (SQA)
  separates short queries from long-running ones to prevent queue blocking

>**What I understood**
>- Every concept above was a wrong answer in V1 — the review loop does not just
  improve the score on the next attempt, it builds the exact knowledge the real exam tests
>- OpenSearch collection types and Lake Formation access control are the two most
  commonly missed DEA-C01 topics; locking them in now means zero hesitation on exam day
>- Redshift WLM is a scenario question on almost every DEA-C01 practice set —
  the distinction between Automatic, Manual, and SQA is now fully clear

**Score Translation — Nex Arc vs. Real Exam**

81% on Nex Arc after full review loop. 88% on Neal Davis. Real exam passing score: 72%.
Nex Arc is harder by design — people scoring 65–75% on Nex Arc routinely pass the real
DEA-C01 comfortably. At 81% on the hardest available material, exam readiness is high.

>**What I understood**
>- The review loop is the method: take cold, accept the score, review every wrong answer,
  repeat — it compounds fast and it works on any difficulty level of material

---

## May 14, 2026

**AWS DEA-C01 | Practice Exam Sprint — Day 4: The Real Challenge**

First Nex Arc practice exam completed. 43% on the surface — best learning signal
of the entire sprint underneath. Nex Arc is intentionally harder than the real DEA-C01
and the gaps it exposes are exactly what L5-level preparation requires.

**Nex Arc PT1 Results**

| Domain | Score | Questions |
|---|---|---|
| D1 Data Ingestion & Transformation | 59% | 22 |
| D2 Data Store Management | 29% | 17 |
| D3 Data Operations & Support | 40% | 15 |
| D4 Data Security & Governance | 27% | 11 |

**Overall: 43%** — on the hardest available DEA-C01 prep material.
Multiple people report 40–50% on Nex Arc then passing the real exam comfortably.

>**What I understood**
>- 43% on Nex Arc is not a score — it is a precise gap map; every wrong answer is
  a concept the real exam will test at a shallower level, which means understanding
  it deeply removes any hesitation on exam day
>- D2 and D4 are the priority targets: OpenSearch Serverless collection types,
  Redshift Spectrum vs. Athena decision logic, Lake Formation fine-grained access,
  and KMS key policies are the concrete gaps
>- The OpenSearch collection type question (search vs. time-series vs. vector-search)
  is a perfect example of Nex Arc's depth — got it wrong once, will never get it wrong again

**Practice Provider Comparison — Final Assessment**

| Provider | Questions | Difficulty | Best Use |
|---|---|---|---|
| Neal Davis | 25/test, 6 sets | Moderate | Early sprint, daily gap-finding |
| Maarek | 65/test, 4 sets | Exam-realistic | Full-length simulation before booking |
| Nex Arc | 65/test, 6 sets | Harder than real exam | Deep knowledge building, L5-level prep |

>**What I understood**
>- Neal Davis builds momentum, Maarek measures readiness, Nex Arc builds depth —
  all three serve a different purpose in the sprint
>- This is not about passing the DEA-C01 at minimum score — the target is to think like a L5 Data
  and Feature Infrastructure Engineer; Nex Arc aligns with that ambition better
  than any other available prep material

---

## May 13, 2026

**AWS DEA-C01 | Practice Exam Sprint — Day 3: 88% Stable**

Three tests today — all above 84%. Last day of Neal Davis practice sets.
Tomorrow: Maarek practice exams (65 questions, closest format to the real exam).

**Practice Test Results — May 13**

| Test | Score | D1 Ingestion | D2 Store | D3 Ops | D4 Security |
|---|---|---|---|---|---|
| PT 4 — Attempt 2 | 88% ✅ | 100% | 86% | 83% | 83% |
| PT 5 — Attempt 2 | 84% ✅ | 100% | 100% | 83% | 50% |
| PT 6 — Attempt 1 | 88% ✅ | 67% | 100% | 100% | 100% |

**Full Sprint Progression — May 11–13**

| Day | Tests | Score Range | Highlight |
|---|---|---|---|
| Day 1 — May 11 | 4 tests | 48% → 56% | Cold start, first orientation |
| Day 2 — May 12 | 4 tests | 64% → 72% | Passing score hit for the first time |
| Day 3 — May 13 | 3 tests | 84% → 88% | Stable above 84%, three times in a row |

48% → 88% in 3 days. Identical pattern to CLF-C02 (42% → 88%).

>**What I understood**
>- Domain 2 was the most persistent blocker of the entire sprint — today it hit 100%
  twice; Redshift, S3 Storage Classes, DynamoDB, and Glue Catalog are now solid
>- Domain 3 and Domain 4 each hit 100% once today — CloudWatch, IAM Policies,
  and Lake Formation are reproducible at a high level
>- Domain 1 remains the only variable: at larger sample sizes (9 questions) it dropped
  to 67% — Kinesis Sharding, Glue Streaming ETL, and MSK vs. Kinesis decision logic
  need one targeted review before Maarek PT1 tomorrow

**Neal Davis vs. Maarek | What Changes Tomorrow**

Neal Davis runs 25 questions per test across 6 sets — useful for daily gap-finding
but statistically limited; a domain with 2 questions can read 0% or 100% without
saying much. Maarek runs 65 questions per test across 4 sets — that is the actual
exam length, and the first real picture of exam readiness.

The Neal Davis scores are genuine, but Maarek is the honest benchmark.
Tomorrow is the first real readiness check.

>**What I understood**
>- Small sample sizes in domain scoring are noise — the 67% in D1 today with 3 questions
  is less meaningful than a 67% across 15 questions; Maarek removes that ambiguity
>- The sprint method is confirmed for the second time: same feedback loop, same progression
  curve as CLF-C02 — the only difference is the DEA-C01 took 3 days to reach 88%
  where CLF-C02 took 11; the material is harder, the method is faster

---

## May 12, 2026

**AWS DEA-C01 | Practice Exam Sprint — Day 2: Passing Score Hit**

2 cold tests today and 2 second trys, 8 tests across 2 days. First cold test hit 72%! —
the official DEA-C01 passing score.
That is 1.5 days from a 48% cold start to passing-level performance.

**Practice Test Results — May 12**

| Test | Score | D1 Ingestion | D2 Store | D3 Ops | D4 Security |
|---|---|---|---|---|---|
| PT 2 — Attempt 2 | 68% | 83% | 88% | 40% | 50% |
| PT 3 — Attempt 2 | 64% | 60% | 45% | 86% | 100% |
| PT 4 — Attempt 1 | **72% ✅** | 67% | 71% | 67% | 83% |
| PT 5 — Attempt 1 | 68% | — * | 64% | 100% | 67% |

*D1 had only 2 questions in PT5, i had both false.

>**What I understood**
>- 72% on PT4 is not a warm-up score — it is a fresh set, first attempt, no prior
  exposure to those questions; passing-level performance confirmed in 1.5 days
>- Domain 3 went from 40% to 86% and 100% in one day — targeted gap study after
  a practice test converts directly and immediately into correct answers;
  CloudWatch, Glue Job Monitoring, and Step Functions Error Handling are now solid
>- Domain 4 hit 100% once today — IAM, KMS, and Lake Formation clicked after
  deliberate review yesterday evening; the method works exactly as expected

**Why This Exam Is Actually Enjoyable**

The DEA-C01 is genuinely interesting in a way CLF-C02 was not. Every question is a real
data engineering decision. These are not abstract
AWS service facts. They are the concepts that will be applied directly on this roadmap
when building Feature Stores and streaming pipelines. Learning them under exam pressure
makes them stick faster than any course could.

The prediction: this exam gets passed significantly faster than CLF-C02 did —
and CLF-C02 only took 11 days from zero to certified.

>**What I understood**
>- Depth of interest accelerates learning — when the material connects directly to what
  comes next on the roadmap, every correct answer feels like progress on two fronts at once
>- The practice-first method is confirmed again: 48% → 72% in 1.5 days with no linear
  course consumption; the same loop that worked for CLF-C02 is working faster here
>- Passing the DEA-C01 without 2 to 3 years of Data Engineering experience is the point —
  the right method compresses that timeline; this is the second proof after CLF-C02

---

## May 11, 2026

**AWS DEA-C01 | Practice Exam Sprint — Day 1**

First real DEA-C01 practice exam day. 3 cold full tests back to back!
No prior exam-format preparation. Same method as CLF-C02: practice first, analyze errors,
study gaps. That approach took CLF-C02 from 42% to 88% in 11 days.

**Practice Test Results**

| Test | Score | Domain 1 | Domain 2 | Domain 3 | Domain 4 |
|---|---|---|---|---|---|
| PT 1 | 48% | 40% | 60% | 50% | 33% |
| PT 2 | 56% | 67% | 75% | 40% | 33% |
| PT 3 | 48% | 40% | 45% | 57% | 50% |
| PT 1 V2 | 64% | 80% | 40% | 75% | 83% |

>**What I understood**
>- Three cold tests in one day gives the most honest baseline possible — no score
  inflation from familiarity, just raw knowledge mapped against the actual exam domains
>- Domain 4 (Security & Governance) is the consistent weak point across all three tests —
  IAM Policies, KMS, Lake Formation, Macie, and CloudTrail need targeted study
>- Domain 3 (Data Operations & Support) is the most stable domain — monitoring and
  troubleshooting questions land consistently across all three tests

**DEA-C01 vs. CLF-C02 — First Impressions**

The DEA-C01 is a different class of exam. Questions are longer, scenario-based, and
frequently present multiple technically correct answers that must be weighed against
each other. There is no obviously wrong option to eliminate — these are real data
engineering decisions in concrete AWS scenarios.

What helped immediately: the CLF-C02 foundation means S3, IAM, Kinesis, Glue, and
Redshift are not unknown — the baseline is already there. SQL-based questions were
clearly the strongest area across all three tests: JOINs, aggregations, Window Functions,
GROUP BY, PARTITION BY — all handled confidently. PostgreSQL study from Month 1
is paying off directly right now.

>**What I understood**
>- Practically oriented questions sit better than purely theoretical ones 
>- The DEA-C01 does not test service recognition the way CLF-C02 did —
  it tests the ability to choose the right architecture for a specific engineering constraint
>- SQL fluency is a direct advantage on this exam — every hour spent on LeetCode SQL 50
  and PostgreSQL is converting into correct answers today

**Gap Analysis — 3 Tests**

- **Domain 4 — Security & Governance (33–50%):** IAM Policies, KMS encryption,
  Lake Formation permissions, S3 Bucket Policies, Macie, CloudTrail — Priority #1
- **Domain 1 — Ingestion & Transformation (40–67%):** Glue, Kinesis, DMS,
  Step Functions need more depth — high variance across tests
- **Domain 2 — Data Store Management (45–75%):** S3 Storage Classes and
  Redshift concepts still inconsistent depending on question framing
- **Domain 3 — Data Operations & Support (40–57%):** most stable domain —
  monitoring and troubleshooting questions are the strongest area

**Mindset | Course vs. Practice-First**

Paused the Maarek video course deliberately today. Consuming hours of video content
passively is not the most efficient way to learn — being confronted with real exam
questions, failing, and understanding why is. The feedback loop from a practice test
is faster and more honest than any lecture.

The DEA-C01 officially assumes 2 to 3 years of Data Engineering experience to pass.
That is the expectation. The goal here is to prove the opposite — that the right
learning method, applied with enough intensity, beats years of passive experience.
CLF-C02 in 11 days was the first proof. DEA-C01 is next.

>**What I understood**
>- Video courses are a reference, not a method — they work best when used to fill
  specific gaps identified by practice tests, not as a linear watch-through
>- The DEA-C01 experience requirement exists because most people learn slowly and
  passively; deliberate practice with immediate feedback compresses that timeline significantly
>- This is the same approach that worked for CLF-C02 — there is no reason to change
  a method that already delivered results

---

## May 10, 2026

**AWS DEA-C01 | Month 3 Started — Data Engineering Fundamentals + S3 Storage**

Month 3 of the L5 Roadmap begins! 
Sections 1 and 2 of the AWS DEA-C01 course completed in full, Section 3 (Storage) started
and worked through to S3 Event Notifications.

**AWS DEA-C01 | Section 2 — Data Engineering Fundamentals**

- **Types of Data:** Structured (tables, schemas), Semi-Structured (JSON, XML),
  Unstructured (images, logs, free text) — each requires a different storage and
  processing strategy
- **The 3 Vs:** Volume (how much), Velocity (how fast), Variety (what shape) —
  the three dimensions that define every data engineering problem
- **Data Warehouse vs. Data Lake vs. Lakehouse:** Warehouse = structured, query-optimized;
  Lake = raw, schema-on-read, cheap storage; Lakehouse = combines both — structured
  query performance on top of raw lake storage
- **Data Mesh:** decentralized data ownership at scale — domain teams own and serve
  their own data products instead of a central team owning everything
- **ETL Pipeline Orchestration:** managing dependencies, scheduling, and failure
  recovery across multi-step data pipelines — foundational for Airflow and Spark
- **Schema Evolution:** how pipelines handle changes to data structure over time
  without breaking downstream consumers — critical for long-running ML feature pipelines
- **Data Skew:** imbalanced data distribution across partitions in distributed systems —
  directly relevant to Spark optimization later in Month 3
- **SQL Review:** aggregations, GROUP BY, sorting, pivoting, all JOIN types,
  and intro to Regular Expressions — reinforced across multiple lectures and Quiz 1 ✅

>**What I understood**
>- The Lakehouse pattern is the architecture that Feature Stores are built on —
  raw feature data lives in a lake, served features are query-optimized like a warehouse;
  understanding this distinction now makes Feature Store design intuitive later
>- Schema Evolution and Data Skew are not theoretical topics — they are the two most
  common sources of silent failures in production ML pipelines at scale
>- Data Mesh directly maps to how Netflix organizes data ownership — domain teams
  owning their feature pipelines is the L5 organizational pattern, not a central data team

**AWS DEA-C01 | Section 3 — Storage (S3)**

- **Amazon S3 fundamentals:** object storage with buckets and keys — the backbone
  of every ML data storage pattern on AWS; everything in the stack eventually touches S3
- **S3 Security:** Bucket Policies control access at the bucket and object level —
  the primary mechanism for cross-account and public access management
- **S3 Versioning:** every object write creates a new version — delete markers preserve
  history; maps directly to feature data immutability concepts from Month 2
- **S3 Replication:** Cross-Region Replication (CRR) for disaster recovery and
  compliance; Same-Region Replication (SRR) for log aggregation and environment sync
- **S3 Storage Classes:** Standard for frequent access; Intelligent-Tiering for
  unpredictable access patterns; Glacier for archival — choosing the right class
  is direct cost optimization for large feature datasets
- **S3 Lifecycle Rules:** automatically transition objects between storage classes
  or expire them after a defined period — essential for managing feature dataset costs at scale
- **S3 Express One Zone:** single-AZ, ultra-low latency storage class for
  performance-sensitive workloads — trades availability for speed
- **S3 Event Notifications:** trigger Lambda, SQS, or SNS on object-level events
  (PUT, DELETE) — the entry point for event-driven pipeline architectures on AWS

>**What I understood**
>- S3 Versioning is feature immutability at the infrastructure level — every write
  creates a new version, nothing is ever silently overwritten; this is the storage
  primitive that makes reproducible ML pipelines possible
>- S3 Event Notifications + Lambda is the serverless trigger pattern for data pipelines —
  a file lands in S3 and the entire downstream processing chain starts automatically
>- Storage class selection is not a detail — for petabyte-scale feature datasets,
  the difference between Standard and Intelligent-Tiering is a significant cost lever

---

## May 9, 2026

**Python | Functional Programming + Pure Functions + Jikan Refactor + ML Platform Concept**

Two Python concepts locked in today! Functional programming patterns and pure functions,
both applied directly to the Jikan pipeline, plus the first real ML Platform concept:
feature immutability.

**Python | Functional Programming — map(), filter(), reduce()**

- **`map()`:** applies a function to every element of an iterable — replaces a manual
  `for` loop with a single declarative expression
- **`filter()`:** selects elements matching a condition — replaces `for` + `if` + `.append()`
  with a clean one-liner
- **`reduce()`:** from `functools` — accumulates an iterable down to a single value;
  useful for aggregations like total episode count across a dataset
- **Imperative vs. Functional:** imperative code describes *how* to do something
  (loop, append, mutate); functional code describes *what* to produce — less state,
  less room for bugs

>**What I understood**
>- `map()` + `filter()` together replace the most common data transformation pattern
  in pipelines — iterate, validate, transform — in a single composable line
>- `reduce()` is less common in day-to-day pipeline code but explains the mental model
  behind aggregations that collapse a collection into one value
>- Functional style does not mean lambdas everywhere — complex branching logic belongs
  in named functions; `map()` and `filter()` just call them more cleanly

**Python | Pure Functions**

- A Pure Function follows exactly two rules:
  1. Same input → always same output (deterministic, no randomness, no external dependency)
  2. No side effects — nothing outside the function is changed (no global mutation,
     no file writes, no API calls, no `print()`)
- `build_feature_record()` and `validate_anime()` in the Jikan pipeline are already
  Pure Functions — same anime dict in, always same feature record out, nothing mutated outside
- Pure Functions are trivial to unit test because the output is always predictable —
  no mocks, no setup, just input → assert output
- Netflix requires this explicitly: ML pipelines must guarantee that the same input data
  always produces the same features — determinism at scale is non-negotiable

>**What I understood**
>- Purity is not an abstract concept — it is what makes a function safe to run in parallel,
  safe to cache, and safe to test without infrastructure
>- The Jikan pipeline functions were already pure without explicitly naming them as such —
  understanding the principle now means it gets applied consciously going forward
>- Side effects do not disappear — they get pushed to the edges of the pipeline
  (API fetch, file write) so the transformation core stays pure and predictable

**Python | Jikan Feature Pipeline — Functional Refactor**

Refactored the validation and feature engineering loops in the Jikan pipeline
from imperative to functional style:

*Before:*
```python
validated_anime = []
for anime in anime_list:
    cleaned = validate_anime(anime)
    if cleaned is not None:
        validated_anime.append(cleaned)

feature_records = []
for anime in validated_anime:
    feature_records.append(build_feature_record(anime))
```

*After:*
```python
validated_anime = list(filter(lambda x: x is not None, map(validate_anime, anime_list)))
feature_records = list(map(build_feature_record, validated_anime))
```

>**What I understood**
>- The refactor does not change what the pipeline does — it changes how it reads;
  declarative code communicates intent immediately without tracing loop state
>- `validate_anime()` and `build_feature_record()` stay as named functions —
  they contain branching logic that does not belong in a lambda
>- This is exactly the kind of incremental improvement that separates a script
  from production-quality pipeline code

**ML Platform Concept | Immutable Features**

- The pipeline has two distinct phases:
  - **Phase 1 — Mutable:** raw data → cleaning → validation → feature engineering
  - **Phase 2 — Immutable:** validated features are written to storage and never overwritten
- Immutability enables full reproducibility — a model trained on Feature Version 42
  can always be debugged with the exact same data, even months later
- This is a core principle of production ML Platform engineering at L5 —
  without immutable features, model debugging and experiment tracking become unreliable

>**What I understood**
>- The boundary between mutable and immutable is the moment features enter the Feature Store —
  everything before that point can be changed; everything after is frozen by design
>- Immutability is not a constraint, it is a guarantee — it is what makes
  large-scale ML systems reproducible and trustworthy at any point in time
>- The Jikan pipeline output is already immutable by design via timestamped filenames —
  understanding the principle now makes that an intentional architectural decision

---

## May 8, 2026

**Docker | Sections 3–6 completed — Volumes, Networking, Multi-Container & Compose**

Four sections completed in a single day!!
Volumes, networking, multi-container architecture, and Docker Compose are all done.
Applied Docker Compose immediately to the Jikan pipeline.

**Section 3 — Volumes & Bind Mounts**

- **Bind Mounts:** mount a local folder directly into a container (`-v $(pwd):/app`) —
  code changes reflect instantly without rebuilding the image; development standard
- **Read-Only Volumes:** `:ro` flag prevents the container from writing back to the
  mounted folder — used when the container should only read, never modify
- **COPY vs. Bind Mount:** COPY bakes files into the image at build time for production;
  Bind Mount shares live files from the host at runtime for development
- **Environment Variables & ARG:** `ENV` sets runtime variables; `ARG` is build-time only —
  both can be injected via `--env-file .env` or `--build-arg` without hardcoding values
- **.dockerignore:** prevents `node_modules`, `.git`, and other noise from being
  copied into the image — as essential as `.gitignore` is for Git

>**What I understood**
>- The mental model is simple: Bind Mount = live connection to host; Named Volume =
  persistent storage managed by Docker; Anonymous Volume = temporary, never rely on it
>- `.dockerignore` is not optional in real projects — copying `node_modules` into an
  image bloats it and overrides the clean dependency install from `RUN npm install`
>- ARG vs. ENV is a build-time vs. runtime distinction — ARG values do not exist
  inside the running container, only during `docker build`

**Section 4 — Networking & Container Communication**

- **Three communication cases:** Container → WWW works out of the box;
  Container → Host requires `host.docker.internal` instead of `localhost`;
  Container → Container requires a Docker Network
- **Docker Networks:** containers on the same network communicate using container
  names as hostnames — Docker resolves them automatically, no IP management needed
- **Network Drivers:** `bridge` is the default for single-host setups; `host` removes
  network isolation; `overlay` connects containers across multiple hosts

>**What I understood**
>- `host.docker.internal` is the fix for every "connection refused" error when a
  containerized app tries to reach a service running on the host machine
>- Container names as DNS hostnames inside a network is one of Docker's most
  practically useful features — it makes service discovery in multi-container
  setups completely configuration-free

**Section 5 — Multi-Container Apps**

- Separated MongoDB, Node API, and React frontend into three independent containers —
  each with a single responsibility, each replaceable without touching the others
- Named Volume for MongoDB ensures data persists across container restarts
- Bind Mounts on Node and React containers enable live code updates during development
- All three containers connected via a shared Docker Network — communication by name

>**What I understood**
>- Single Responsibility per container is not just good practice — it is what makes
  the entire architecture testable, scalable, and replaceable piece by piece
>- A multi-container setup without a shared network is just isolated processes;
  the network is what makes them a system

**Section 6 — Docker Compose**

- **Docker Compose** orchestrates multiple containers from a single `docker-compose.yml` —
  one file replaces every long `docker run` command with flags
- `docker compose up` builds images if needed and starts all services;
  `docker compose down` stops and removes containers and networks cleanly
- Compose automatically creates a shared network for all defined services —
  container names become DNS hostnames within that network by default

>**What I understood**
>- Docker Compose is the production-ready way to manage multi-container setups —
  everything that was done manually with `docker run` flags is now declarative and
  version-controlled in a single file
>- `docker compose up --build` is the correct habit during development — it ensures
  the image always reflects the latest code, not a cached layer from hours ago

**Project | Jikan Pipeline — Docker Compose Applied**

Converted the Jikan Feature Pipeline from a manual `docker run` command to a
full Docker Compose setup:

```yaml
version: "3.8"
services:
  jikan-pipeline:
    build: .
    volumes:
      - ./output:/app/output
```

```bash
docker compose up
```

One command replaces the full `docker run -v ...` string — cleaner, reproducible,
and ready to extend with additional services when the pipeline grows.

---

## May 7, 2026

**Docker | Sections 2 & 3 + Jikan Feature Pipeline Containerized**

First day of Docker. Completed Section 2 fully and worked
through Section 3 up to Lecture 50, then immediately applied everything by containerizing
the Jikan Feature Pipeline built in Month 1.

**Section 2 — Docker Images & Containers**

- **Images vs. Containers:** images are read-only blueprints; containers are running
  instances — you never modify an image, you run a container from it
- **Dockerfile basics:** `FROM`, `WORKDIR`, `COPY`, `RUN`, `CMD` — the full build
  sequence to go from source code to a runnable image
- **Image Layers & Caching:** each Dockerfile instruction creates a layer — Docker
  caches unchanged layers on rebuild; layer order directly impacts build speed
- **Container lifecycle:** pull, run, stop, restart, delete — plus attached vs.
  detached mode (`-d`) and interactive mode (`-it`) for debugging
- **Naming & Tagging:** `--name` for containers, `-t name:tag` for images —
  essential for managing multiple versions and pushing to DockerHub
- **DockerHub:** `docker push` and `docker pull` — images are portable artifacts
  that run identically on any machine with Docker installed

>**What I understood**
>- Layer caching is the first real performance concept in Docker — putting `COPY requirements.txt`
  before `COPY . .` means dependency installation only reruns when requirements change,
  not on every code change
>- The difference between attached and detached mode matters immediately in practice —
  detached is the production default, attached is for debugging
>- DockerHub is to Docker images what GitHub is to code — same mental model, same workflow

**Section 3 — Managing Data & Volumes**

- **Data categories:** Application Data (baked into the image), Temporary Data
  (in-memory during runtime), Persistent Data (must survive container stop)
- **The core problem:** by default all container data is lost when the container stops —
  volumes are the solution
- **Anonymous vs. Named Volumes:** anonymous volumes are managed by Docker and not
  reusable; named volumes (`-v name:/app/path`) persist across container runs
  and are the standard approach for persistent data

>**What I understood**
>- Every container is ephemeral by default — this is a feature, not a bug;
  volumes are the explicit decision to make specific data persistent
>- Named volumes are the correct default for any data that needs to outlive a container —
  anonymous volumes exist but should not be relied on for anything important

**Project | Jikan Feature Pipeline — Containerized**

Took the Jikan REST API pipeline from Month 1 and fully containerized it today —
applying every concept from Sections 2 & 3 immediately in a real project.

- **Dockerfile:** Python 3.11-slim base, `requirements.txt` install, pipeline execution via `CMD`
- **Pipeline:** fetches Top Anime from the Jikan API, validates all records with
  None-protection, applies feature engineering — score flags, popularity buckets, genre metrics
- **Timestamped output:** every `docker run` produces a new JSON file
  (`feature_records_20260507_140022.json`) — no overwrites, full run history
- **Volume mount:** output lands directly in the local `output/` folder via `-v`

```bash
docker build -t jikan-feature-pipeline .
docker run -v "/Users/nicoostermann/Documents/Professional Projekte/jikan-feature-pipeline/output":/app/output jikan-feature-pipeline
```

>**What I understood**
>- `requirements.txt` contains only external libraries (`requests`) — `json`, `pathlib`,
  and `datetime` are Python built-ins and do not belong there
>- Colons in folder names break `$(pwd)` in Docker volume mounts — absolute path
  is the reliable workaround when `$(pwd)` fails
>- Building and running a real pipeline in Docker on Day 1 of the Docker section
  is exactly the right pace — theory without immediate application does not stick

**GitHub**

Pipeline pushed to `github.com/oster-dev/projects` under `jikan-feature-pipeline/`.
README updated with full Docker documentation. `.gitignore` configured for
`output/`, `.venv/`, and `__pycache__/`.

---

## May 6, 2026

**AWS | CLF-C02 — PASSED ✅ Certified Cloud Practitioner**

Unexpected end to the sprint... in the best possible way!!
After 11 days from course start to exam day, the AWS Certified Cloud Practitioner
CLF-C02 exam was passed today at 08:56pm, completed in 40 minutes.

**The Final Day**

After days of Maarek practice simulations, today brought a different move:
discovered **[EXAM REVIEWER] AWS Certified Cloud Practitioner CLF-C02 by Neal Davis on Udemy**
— a focused, clean review of all CLF-C02 topics that covered the full scope in exactly
the right format for a final pass before exam day, spontainiously booked the exam today. Full shoutout to Neal Davis —
it was the perfect capstone review resource.

The decision to stop simulating and just sit the exam came from a simple feeling:
the material was solid, the patterns were locked in, and another practice test
would not have added anything. That instinct was right.

>**What I understood**
>- Knowing when to stop preparing and just go is a skill — more repetition past a
  certain point adds anxiety, not knowledge; today was the right moment to pull the trigger
>- The CLF-C02 is broad by design — it maps the entire AWS ecosystem at a conceptual level;
  it was the necessary foundation for everything that comes next on this roadmap,
  even if the content felt general rather than deeply technical
>- 40 minutes for a 65-question exam that allows 90 minutes confirms what the
  practice tests showed all along — time was never the variable, knowledge depth was

**Roadmap Context**

April 25 → May 6: **11 days from zero to AWS Certified.**
The roadmap originally allocated significantly more time for this certification.
That buffer now flows forward into the Data & Feature Infrastructure work —
the parts of the roadmap that actually matter for the L5 target.

The pace on this roadmap is insane. That does not change... it accelerates!


---

## May 5, 2026

**AWS | CLF-C02 — Exam Sprint Day 5: Peak Scores + Language Decision**

Three practice tests completed today — all three above 80%, with Test 1 hitting 93%.
Two days out from the exam, scores are at their highest point of the entire sprint.
The exam will be taken in English.

**Practice Simulations — Maarek**

| Test | Score | Note |
|---|---|---|
| Practice Test 1 — Attempt 4 | **93%** ✅ | Highest score of the sprint |
| Practice Test 2 — Attempt 4 | **88%** ✅ | Consistent above threshold |
| Practice Test 3 — Attempt 3 | **84%** ✅ | Third run, solidly above passing |

>**What I understood**
>- 93%, 88%, and 84% across three tests in a single day is the clearest signal yet
  that the patterns are locked in — not just for familiar questions but for the
  reasoning process behind them
>- All three scores are well above the 70% passing threshold; the keyword-to-service
  mapping that was built on Day 1 of the sprint is now running automatically
>- Two days of consistent practice remain before May 7 — the goal is maintenance,
  not cramming

**Language Decision: Exam in English**

The German exam slots are only available between 00:00 and 05:00 — not a viable option.
The exam will be taken in English, and all remaining practice tests will be done in English.

Beyond scheduling, English is genuinely the better choice for this exam:
German AWS terminology makes questions visually dense and harder to parse quickly —
long compound words create the same readability problem as deeply nested SQL subqueries.
English keeps each question clean and scannable, which matters under exam conditions.

>**What I understood**
>- Language affects cognitive load under time pressure — even as a native German speaker,
  English reads faster for technical content because the terms are shorter and unambiguous
>- Switching practice tests to English two days before the exam is the right call;
  consistency between practice format and exam format removes one variable on test day
```
Progress | AWS CLF-C02
- Course: René Fürst AWS CLF-C02 — COMPLETED ✅
- Practice Test 1 (Maarek, Attempt 2): 64% (42/65)
- Practice Test 2 (Maarek, Attempt 1): 40% (26/65)
- Practice Test 3 (Maarek, Attempt 1): 67%
- Practice Test 4 (Maarek, Attempt 1): 62%
- Practice Test 5 (Maarek, Attempt 1): 59%
- Practice Test 6 (Maarek, Attempt 1): 71%
- Practice Test 1 (Maarek, Attempt 3): 88% ✅
- Practice Test 2 (Maarek, Attempt 3): 85% ✅
- Practice Test 1 (Maarek, Attempt 4): 93% ✅
- Practice Test 2 (Maarek, Attempt 4): 88% ✅
- Practice Test 3 (Maarek, Attempt 3): 84% ✅
- Exam language: English
- Next: final practice runs May 6 → sit the exam May 7
- Target exam date: May 7, 2026 (free retake secured)
```
---


---

## May 4, 2026

**AWS | CLF-C02 — Exam Sprint Day 4: Tests 1 & 2 Repeated**

Three full runs each through Practice Tests 1 and 2 today — focusing on locking in
the patterns behind previously missed questions before exam day on May 7.

**Practice Simulations — Maarek (Tests 1 & 2 Repeated)**

| Test | Best Score | Note |
|---|---|---|
| Practice Test 1 — Attempt 3 | **88%** | Best result to date |
| Practice Test 2 — Attempt 3 | **85%** | Consistent above passing threshold |

>**What I understood**
>- Repeating tests with known questions is a valid method when the goal is pattern
  reinforcement — the CLF-C02 draws from a finite service set and similar scenario
  framings appear on the real exam; recognizing the pattern matters as much as
  knowing the answer cold
>- 88% and 85% on repeated runs show that the keyword-to-service mapping is now
  instinctive for the majority of question types — the remaining gaps are edge cases,
  not foundational blind spots
>- The Udemy CLF-C02 exam purchase includes a 'free' second attempt — that removes pressure completely;
  the goal is to pass on May 7, but if not, the backup attempt is already paid for

**Mindset Going Into May 7**

The priority is simple: pass the exam and move forward on the roadmap.
With a free retake already secured, May 7 is an attempt with no downside.
Passing CLF-C02 ahead of schedule extends the roadmap buffer significantly —
more time for the AWS Solutions Architect Associate and the production-grade
projects that matter most for the L5 target.
```
Progress | AWS CLF-C02
- Course: René Fürst AWS CLF-C02 — COMPLETED ✅
- Practice Test 1 (Maarek, Attempt 2): 64% (42/65)
- Practice Test 2 (Maarek, Attempt 1): 40% (26/65)
- Practice Test 3 (Maarek, Attempt 1): 67%
- Practice Test 4 (Maarek, Attempt 1): 62%
- Practice Test 5 (Maarek, Attempt 1): 59%
- Practice Test 6 (Maarek, Attempt 1): 71%
- Practice Test 1 (Maarek, Attempt 3): 88% ✅
- Practice Test 2 (Maarek, Attempt 3): 85% ✅
- Next: final practice runs May 5–6 → sit the exam May 7
- Target exam date: May 7, 2026 (free retake secured)
```

---

## May 3, 2026

**AWS | CLF-C02 — Exam Sprint Day 3: Practice Tests 5 & 6**

Two more Maarek practice tests completed today. Test 6 crossed the 70% passing
threshold for the first time — a meaningful milestone four days out from the exam.

**Practice Simulations — Maarek (Practice Test 5 & 6)**

| Test | Score | Note |
|---|---|---|
| Practice Test 5 — Attempt 1 | **59%** | Dip — new service clusters exposed |
| Practice Test 6 — Attempt 1 | **71%** ✅ | First test above passing threshold |

>**What I understood**
>- Test 5 dipping to 59% before Test 6 hitting 71% is not a contradiction —
  each test covers a different service distribution; the overall trend is upward
>- With each additional test it becomes clearer how outdated the René Fürst course was —
  a fair estimate is that it covers roughly 60% of what the current CLF-C02 actually tests;
  it cannot be recommended as a standalone prep resource for this exam
>- 71% above the 70% passing line confirms the keyword strategy and feedback-driven
  approach are working — the remaining days are about consistency, not new methods

**Plan to May 7**

Continuous practice tests from here until exam day — no new theory, no re-reading notes.
Every remaining session is a full 65-question simulation, reviewed for gaps immediately after.
The exam gets attempted when the pattern feels consistent, not when every service is memorized.
```
Progress | AWS CLF-C02
- Course: René Fürst AWS CLF-C02 — COMPLETED ✅
- Practice Test 1 (Maarek, Attempt 2): 64% (42/65)
- Practice Test 2 (Maarek, Attempt 1): 40% (26/65)
- Practice Test 3 (Maarek, Attempt 1): 67% 
- Practice Test 4 (Maarek, Attempt 1): 62%
- Practice Test 5 (Maarek, Attempt 1): 59%
- Practice Test 6 (Maarek, Attempt 1): 71%
- Next: continuous practice tests until May 7 → consistent 80%+ → sit the exam
- Target exam date: May 7, 2026
```


---

## May 2, 2026

**AWS | CLF-C02 — Exam Sprint Day 2: Practice Tests 3 & 4**

Two more full Maarek practice tests completed today — both first attempts on fresh
question sets. Scores are trending in the right direction heading into exam week.

**Practice Simulations — Maarek (Practice Test 3 & 4)**

| Test | Score | Note |
|---|---|---|
| Practice Test 3 — Attempt 1 | **67%** | First attempt, new questions |
| Practice Test 4 — Attempt 1 | **62%** | First attempt, new questions |

>**What I understood**
>- The upward trend from 40% → 62–67% on first attempts reflects real consolidation,
  not score inflation from re-exposure to the same questions
>- Being confronted with unseen questions and immediate feedback is deliberately harder
  than re-reading material — but it is the only method that gives an honest picture
  of what is actually retained; from experience with theory exams, this approach
  consistently outperforms passive review
>- The AWS service scope is broader than expected — but each test surfaces fewer
  new unknowns than the one before, which means the gaps are closing

**Exam Date: Personal Challenge**

The roadmap allows until May 30 for CLF-C02. The exam is booked for May 7 —
under two weeks from course start to certified. May 30 is the backup, May 7 is the target.
```
Progress | AWS CLF-C02
- Course: René Fürst AWS CLF-C02 — COMPLETED ✅
- Practice Test 1 (Maarek, Attempt 2): 64% (42/65)
- Practice Test 2 (Maarek, Attempt 1): 40% (26/65)
- Practice Test 3 (Maarek, Attempt 1): 67% 
- Practice Test 4 (Maarek, Attempt 1): 62%
- Strategy: keyword mapping + unseen question exposure for honest feedback
- Next: Practice Tests 5 & 6 → close remaining gaps → exam May 7
- Target exam date: May 7, 2026
```

---

## May 1, 2026

**AWS | CLF-C02 — Exam Sprint Day 1: Patterns Recognized, Strategy Built**

Today was Day 1 of the final 7-day sprint toward the AWS Certified Cloud Practitioner
exam on May 7, 2026. The day consisted of two full practice exams from the Stéphane Maarek
course format and the development of a concrete study strategy for the remaining days.

**Practice Simulations — Maarek (Practice Test 1 & 2)**

Both tests were completed in full. Time was not a limiting factor on either simulation —
both were finished well under the 90-minute limit.

| Test | Score | Note |
|---|---|---|
| Practice Test 1 — Attempt 2 | **64%** (42/65) | Previously seen questions — time no issue |
| Practice Test 2 — Attempt 1 | **40%** (26/65) | New services not covered in the René Fürst course |

The weak result on the second test had a concrete cause: the René Fürst course used to start
CLF-C02 prep is outdated and does not cover many of the services currently tested on the exam.
It consumed more time than it delivered knowledge. Switching to Maarek simulations and
an independent keyword-based strategy was the right call.

>**What I understood**
>- The René Fürst course built a foundation but left real gaps — the exam tests services
  the course never mentioned; Maarek simulations are the correct benchmark
>- 64% on a repeat test and 40% on a fresh test is not a contradiction — it shows
  that familiarity with questions inflates scores, and new material exposes real gaps
>- Time is not the problem at this exam — finishing well under 90 minutes on both tests
  confirms that the only variable left to optimize is knowledge depth

**Core Problem Identified: CLF-C02 Is Not Rushable**

The exam does not test memorized facts. Nearly all answer options are technically correct —
what is evaluated is which answer best fits the described use case.

- Almost every question has multiple plausible answers — the difference is always in the detail
- Example: SQS, SNS, and EventBridge all do "messaging" — but for entirely different scenarios
- Classical memorization is ineffective; the exam demands conceptual understanding
  of where each service ends and the next one begins

>**What I understood**
>- "Which service does X?" is never the real question — "Which service fits this specific
  scenario best?" is; that distinction changes how every study session should be structured
>- Recognizing the boundary conditions between similar services is the skill the exam tests —
  not the ability to list what a service does in isolation
>- This is actually good news: once the keyword patterns click, the same logic applies
  to every question category across the entire exam

**Strategy Built: Keyword Mapping**

The most effective pattern identified today: every exam question contains one or more
**keywords** that point directly to the correct service.

| Keyword in the question | Service |
|---|---|
| `"decouple"`, `"queue"`, `"async"`, `"one receiver"` | **Amazon SQS** |
| `"broadcast"`, `"many receivers"`, `"push"`, `"fan-out"` | **Amazon SNS** |
| `"event-driven"`, `"trigger between services"` | **Amazon EventBridge** |
| `"who did what?"`, `"audit log"`, `"API calls"` | **AWS CloudTrail** |
| `"suspicious activity"`, `"threat detection"` | **Amazon GuardDuty** |
| `"scan vulnerabilities"`, `"CVE"`, `"vulnerability"` | **Amazon Inspector** |
| `"PII in S3"`, `"GDPR"`, `"detect sensitive data"` | **Amazon Macie** |
| `"TAM"`, `"Technical Account Manager"` | **Enterprise Support only** |
| `"budget alert"`, `"cost limit"` | **AWS Budgets** (not Cost Explorer) |
| `"analyze costs"`, `"spending over last months"` | **AWS Cost Explorer** |

The same keyword logic resolves the most common service confusions:

- **CloudTrail vs. CloudWatch vs. Config:** "Who did what?" → CloudTrail · "Metrics/performance?" → CloudWatch · "Configuration changes?" → Config
- **Shield vs. WAF:** "DDoS Layer 3/4?" → Shield · "SQL injection / XSS / HTTP attacks?" → WAF
- **Direct Connect vs. VPN:** "Dedicated physical line?" → Direct Connect · "Secure internet tunnel?" → VPN

>**What I understood**
>- Keyword mapping converts ambiguous multi-choice questions into pattern recognition —
  once the signal words are internalized, the correct answer surfaces before finishing the question
>- Managed services are patched by AWS (RDS); EC2 OS is patched by the customer —
  this is the Shared Responsibility Model applied to the most common exam scenario
>- TAM exists exclusively in the Enterprise Support Plan — Business Support has no TAM;
  this distinction appears on almost every Support Plan question

**Roadmap Context**

The CLF-C02 exam was originally planned for the end of May.
The course started April 25, 2026 — the exam is May 7, 2026.
That is under two weeks from zero to certified.

This puts me significantly ahead of the original roadmap schedule. With the right
approach — keyword signals, use-case differentiation, error review over blind clicking —
passing on May 7 is realistic, and the next step toward AWS Certified Data Engineer – Associate
can begin earlier than planned.
```
Progress | AWS CLF-C02
- Course: René Fürst AWS CLF-C02 — COMPLETED ✅
- Practice Test 1 (Maarek, Attempt 2): 64% (42/65)
- Practice Test 2 (Maarek, Attempt 1): 40% (26/65) — new services, gaps mapped
- Strategy: keyword mapping per service category — cheat sheet built
- Next: Practice Test 3 + Billing & Pricing deep dive
- Target exam date: May 7, 2026
```

---

## April 30, 2026

**AWS | CLF-C02 — Day 6: Storage, Databases & First Full Mock Test**

Continued CLF-C02 exam prep with category quizzes on Storage and Databases,
then completed the first official 65-question AWS practice test — not to pass,
but to map exactly where the gaps are before the exam on May 7.

**CLF-C02 | Exam Prep — Storage & Database Category**

- **Storage & Database Basics quiz:** 85% on first attempt — same threshold as Compute,
  confirming that core storage and database concepts from the course have landed
- **S3 Object Lock (WORM):** Write Once Read Many — objects cannot be modified or deleted
  for a defined retention period; used for compliance and regulatory data protection
- **CRR vs. SRR:** Cross-Region Replication copies S3 objects to a bucket in a different
  AWS region; Same-Region Replication copies within the same region — different use cases,
  same mechanism
- **Aurora vs. RDS:** both are relational managed databases — Aurora is re-architected
  for higher performance and availability; RDS is the standard managed SQL option
- **Snow Family:** Snowcone = small, portable, 8TB; Snowball Edge = mid-range with
  compute capability; Snowmobile = truck-scale, exabyte migration — size determines choice
- **ElastiCache vs. RDS Read Replicas:** ElastiCache is an in-memory cache for
  microsecond reads; RDS Read Replicas distribute SQL query load — different layers,
  both reduce primary database pressure

>**What I understood**
>- The Snow Family size ladder is a guaranteed exam question — memorize Snowcone →
  Snowball Edge → Snowmobile as small → medium → massive
>- ElastiCache and RDS Read Replicas both improve read performance but at different
  layers — ElastiCache bypasses the database entirely, Read Replicas scale within it
>- Quiz tool errors on the Details round exposed a real lesson: when the tool contradicts
  known correct answers, switch methods — manual chat-based Q&A is more reliable

**CLF-C02 | First Full Mock Test — 65 Questions**

- **Result: 35% (23/65) in 50 minutes** — first full official practice test,
  taken before all topic areas were reviewed; the score is a diagnostic, not a grade
- **Billing & Pricing: 9%** — Priority #1; almost no correct answers,
  this is the biggest lever before the exam
- **Security & Compliance: 33%** — Priority #2; IAM fundamentals are solid
  but compliance-specific services need targeted study
- **Technology: 41%** — mid-range; service-level details need sharpening
- **Cloud Concepts: 47%** — closest to passing threshold; foundational knowledge
  from the course is present, execution needs refinement under exam conditions

>**What I understood**
>- 35% on a full mock test is not a failure — it is the most honest map of exactly
  where time should go between now and May 7; without this test, those gaps stay hidden
>- Billing & Pricing at 9% means it needs to be treated as a standalone subject, not an afterthought
>- 50 minutes for 65 questions is on pace — time management is not the issue;
  knowledge gaps in Billing and Compliance are the only thing to fix
```
Progress | AWS CLF-C02
- Course: René Fürst AWS CLF-C02 — COMPLETED ✅
- Compute quiz: 85% ✅
- Storage & Database Basics quiz: 85% ✅
- First full mock test: 35% (23/65) — gaps mapped
- Priority #1: Billing & Pricing (9%) → tonight: 40 questions
- Priority #2: Security & Compliance (33%) → tomorrow: 40  questions → next mock test 65 questions for new gap mapping. 
- Target exam date: May 7, 2026
```

---

## April 29, 2026

**AWS | CLF-C02 — Day 5: Sections 15–17 completed — René Fürst Course Finished ✅**

Completed the final three sections of the René Fürst AWS CLF-C02 course today.
Sections 15–17 covered Developer Tools, AWS Migration, and AWS Analytics —
the last building blocks before moving into full exam practice mode.
The full course curriculum is now done. Next step: practice tests to 80%+ and book the exam.

**Developer Tools**

- **AWS CodeStar:** unified interface to manage software development activities —
  brings together CodeCommit, CodeBuild, CodeDeploy, and CodePipeline in one place
- **AWS CodeCommit:** managed Git-based source control repository on AWS —
  the AWS-native alternative to GitHub for storing and versioning code
- **AWS CodeBuild:** fully managed build service — compiles source code, runs tests,
  and produces deployable artifacts without managing build servers
- **AWS CodeDeploy:** automated deployment service — deploys applications to EC2,
  Lambda, or on-premise servers with rollback support on failure
- **AWS CodePipeline:** continuous delivery service — orchestrates the full
  build → test → deploy pipeline end to end, triggered on every code change
- **AWS X-Ray:** distributed tracing service — visualizes requests as they travel
  through microservices and identifies performance bottlenecks and errors

>**What I understood**
>- CodePipeline is the orchestrator — it calls CodeBuild to build and CodeDeploy to deploy;
  understanding which tool does what in the CI/CD chain is a guaranteed exam question
>- X-Ray is the answer whenever an exam question asks about tracing, debugging, or
  performance visibility across microservices — it maps the full request path
>- These tools together form the complete AWS-native DevOps stack — relevant not just
  for the exam but directly applicable to pipeline work on this roadmap

**AWS Migration**

- **AWS Application Discovery Service:** scans on-premise infrastructure to collect
  server configurations, usage data, and dependencies — maps what needs to migrate
  before the migration starts
- **AWS Server Migration Service (SMS):** automates the migration of on-premise
  virtual machines to AWS — incremental replication minimizes downtime
- **AWS Snowball:** physical data transfer device — ships petabyte-scale data
  to AWS when network transfer is too slow or expensive; Snowball Edge adds
  compute capability on the device itself
- **AWS Migration Hub:** central dashboard to track the status of all migrations
  across multiple AWS and partner tools in one place

>**What I understood**
>- Snowball is the answer whenever an exam question mentions large data volumes and
  slow or limited network connectivity — physical transfer beats network transfer at scale
>- Application Discovery Service comes before migration; SMS and Migration Hub manage
  the migration itself — the sequence matters for exam questions
>- Migration is a real roadmap topic: understanding how data moves into AWS is
  foundational for any data engineering pipeline that starts from on-premise sources

**AWS Analytics**

- **Amazon Athena:** serverless interactive query service — runs SQL queries directly
  on data stored in S3; no infrastructure to manage, pay per query
- **Amazon EMR (Elastic MapReduce):** managed big data platform — runs Apache Spark,
  Hadoop, and Hive on scalable EC2 clusters for large-scale data processing
- **Amazon Elasticsearch (OpenSearch):** managed search and analytics engine —
  indexes and queries log data, metrics, and full-text content in near real time
- **Amazon Kinesis:** real-time data streaming — ingest, process, and analyze
  streaming data from IoT devices, application logs, and clickstreams at scale
- **Amazon QuickSight:** cloud-native business intelligence tool — creates
  interactive dashboards and visualizations from data stored in AWS services
- **AWS Data Pipeline:** managed ETL service — moves and transforms data between
  AWS compute and storage services on a defined schedule
- **AWS Kinesis — Deep Dive:** Kinesis Data Streams for custom real-time processing,
  Kinesis Data Firehose for zero-code delivery to S3, Redshift, or Elasticsearch

>**What I understood**
>- Athena + S3 is the serverless analytics pattern — no cluster to spin up,
  no database to load; query raw files in S3 directly with SQL; critical for this roadmap
>- Kinesis is the AWS answer for real-time streaming data — Kinesis Data Streams
  for processing, Kinesis Firehose for delivery; know the difference for the exam
>- EMR is for large-scale batch processing with Spark or Hadoop — heavier than Athena
  but necessary when transformation logic is complex or data volumes are extreme

**CLF-C02 | Exam Prep — Compute Category**

- Built a complete CLF-C02 cheat sheet covering 85 AWS services — one memory sentence
  per service, organized by category; the single reference doc for final exam review
- Scored 85% on the Compute category quiz first attempt! — 3 rounds of 20 questions each,
  generated with Perplexity Pro (Claude)
- Rule established: 80%+ = category cleared, move on; below 70% = repeat the category
- Exam target date locked in: May 7–10, 2026

>**What I understood**
>- 85% on Compute on the first quiz attempt confirms the course content landed —
  EC2 pricing models, instance types, and the serverless distinctions are solid
>- The cheat sheet with one sentence per service is the most efficient recall tool —
  it forces distillation of each service down to its single defining characteristic
>- Tomorrow: Storage + Database category — 3 x 20 questions to validate or expose gaps
```
Progress | AWS CLF-C02
- Course: René Fürst AWS CLF-C02 — COMPLETED ✅ (All 17 Sections, Lectures 1–83)
- Course completed: April 29, 2026
- Next: Full practice exam sessions → push to 80%+ consistently → book exam
- Target exam date: May 7–10, 2026
```

---

## April 28, 2026

**AWS | CLF-C02 — Day 4: Sections 12–14 completed**

Continued the René Fürst AWS CLF-C02 course. Worked through Sections 12–14 covering
Amazon Databases, Networking & Content Delivery, and Application Integration —
three sections that are heavily represented in real-world cloud architectures
and on the CLF-C02 exam.

**AWS Databases**

- **Amazon RDS:** managed relational database service — supports MySQL, PostgreSQL,
  MariaDB, Oracle, and SQL Server; AWS handles backups, patching, and failover
- **Amazon Aurora:** AWS-native relational database — up to 5x faster than MySQL,
  fully managed, with automatic replication across multiple AZs
- **SQL vs. NoSQL:** SQL = structured, schema-based, relational (RDS, Aurora);
  NoSQL = flexible, schema-less, for high-scale unstructured data (DynamoDB)
- **Backup & Replicas:** automated backups and read replicas in RDS reduce
  recovery time and distribute read traffic across instances
- **Amazon DynamoDB:** fully managed NoSQL key-value and document database —
  single-digit millisecond latency at any scale, serverless and auto-scaling
- **Amazon Redshift & Redshift Spectrum:** columnar data warehouse for analytics
  at petabyte scale; Spectrum extends queries directly to S3 data
- **Amazon Neptune:** managed graph database — optimized for highly connected
  datasets like social networks, fraud detection, and knowledge graphs
- **ElastiCache:** in-memory caching layer — Redis or Memcached; used to reduce
  database load and serve frequently accessed data in microseconds
- **AWS Database Migration Service (DMS):** migrates databases to AWS with minimal
  downtime — supports homogeneous and heterogeneous migrations

>**What I understood**
>- RDS vs. DynamoDB is a guaranteed CLF-C02 question: RDS = relational, structured,
  SQL; DynamoDB = NoSQL, flexible schema, built for massive scale
>- Aurora is not just RDS with a different name — it is a re-architected database
  with higher performance and availability, still using SQL
>- Redshift is not a transactional database — it is an analytical warehouse;
  knowing when to use Redshift vs. RDS separates exam-ready answers from guesses

**Networking & Content Delivery**

- **Amazon VPC (Virtual Private Cloud):** logically isolated network within AWS —
  you define subnets, routing tables, internet gateways, and security groups;
  every AWS deployment lives inside a VPC
- **Amazon VPC — Deep Dive:** public vs. private subnets, NAT Gateway for outbound
  internet access from private subnets, VPC Peering for cross-VPC communication
- **Amazon Route 53:** managed DNS service — translates domain names to IP addresses;
  supports routing policies like latency-based, failover, and geolocation
- **Route 53 Hands-On — Domain Registration:** practical walkthrough of registering
  a domain and configuring DNS records — connects networking theory to real deployment
- **Amazon CloudFront:** global Content Delivery Network — caches content at Edge
  Locations worldwide to reduce latency and serve users from the nearest location

>**What I understood**
>- VPC is not optional — every resource on AWS lives inside one; understanding
  public vs. private subnets and security groups is foundational for any architecture
>- Route 53 + CloudFront is the standard pattern for globally distributed, low-latency
  web applications — know this pairing for both the exam and real projects
>- CloudFront is the answer whenever an exam question mentions "reduce latency for
  global users" — it pulls content to the edge, not from the origin on every request

**Application Integration**

- **Amazon SNS (Simple Notification Service):** managed pub/sub messaging —
  one message published to a topic fans out to multiple subscribers
  (email, Lambda, SQS, HTTP endpoints) simultaneously
- **Amazon SQS (Simple Queue Service):** managed message queue — decouples
  producers and consumers; messages wait in the queue until a consumer processes them;
  guarantees at-least-once delivery

>**What I understood**
>- SNS vs. SQS is a classic exam question: SNS = fan-out to many subscribers at once;
  SQS = one consumer processes each message from a queue — different patterns,
  different use cases
>- SNS + SQS together is the standard decoupled architecture pattern on AWS —
  SNS fans out, SQS buffers; combining both enables resilient, scalable pipelines
```
Progress | AWS CLF-C02
- Course: René Fürst AWS CLF-C02
- Today: Sections 12–14 completed (Lectures 69–79)
- Sections remaining: 15–17
- Next: Sections 15–17 → final practice tests → book exam
- Target exam date: mid-May 2026
```

---

## April 27, 2026

**AWS | CLF-C02 — Day 3: Sections 8–11 completed + LeetCode SQL 50**

Continued the René Fürst AWS CLF-C02 course. Worked through Sections 8–11 covering
Serverless, Security & IAM, Management & Governance, and Storage Services — the most
exam-heavy blocks of the entire CLF-C02 curriculum. Supplemented the day with LeetCode
SQL 50 problems to keep SQL fundamentals sharp alongside AWS prep.

**AWS Serverless**

- **AWS Lambda:** event-driven compute — functions trigger on events (API calls, S3 uploads,
  DynamoDB streams) and you pay only per execution, not for idle time
- **AWS Fargate (Serverless):** serverless compute engine for containers — revisited here
  to confirm that Fargate bridges the container and serverless worlds
- **Serverless Pricing Model:** Lambda is billed per number of requests and execution
  duration in milliseconds — scales to zero when idle, no minimum fee

>**What I understood**
>- Lambda is the core of AWS serverless — almost every event-driven architecture on AWS
  connects through Lambda at some point
>- Serverless does not mean "no servers" — it means AWS manages them invisibly;
  the CLF-C02 exam tests whether you understand this distinction
>- Lambda + Fargate cover two serverless paths: code-only (Lambda) vs. container-based (Fargate)

**AWS Security, Identität & Compliance**

- **Amazon IAM:** users, groups, roles, and policies — the permission model that enforces
  least privilege across every AWS service; the most important security layer on AWS
- **IAM Inspector, Certificate Manager, Directory Service:** Inspector scans for
  vulnerabilities; ACM manages SSL/TLS certificates; Directory Service connects AWS
  to Microsoft Active Directory
- **IAM Setup & User Creation (Hands-On):** practical walkthrough of creating users,
  assigning policies, and enabling MFA — the operational side of access control
- **IAM Cost Control:** using IAM policies and AWS Budgets to prevent unauthorized
  or accidental spending — cost governance starts with access governance

>**What I understood**
>- IAM is the single most important security service on AWS — every exam question about
  "who can access what" routes through IAM
>- The difference between IAM users (humans), roles (services), and groups (permission sets)
  is a guaranteed multi-question topic on CLF-C02
>- Inspector and Certificate Manager are supporting security services — know what they do
  but do not confuse them with IAM's core access control function

**Management & Governance**

- **CloudWatch:** monitoring and observability — metrics, logs, and alarms for every
  AWS resource; the operational dashboard of an AWS account
- **CloudTrail:** records every API call made in an AWS account — the forensic audit log
  for "who did what and when"
- **CloudFormation:** infrastructure as code on AWS — define resources in templates,
  deploy repeatable and version-controlled environments automatically
- **Trusted Advisor:** automated recommendations across cost, security, performance,
  and fault tolerance — the built-in best practice checker
- **API Gateway + Step Functions:** API Gateway exposes Lambda and backends as REST or
  WebSocket APIs; Step Functions orchestrates multi-step serverless workflows

>**What I understood**
>- CloudTrail is the standard CLF-C02 answer for any question about auditing or accountability —
  it logs every action taken in the account
>- CloudFormation is the AWS-native equivalent of Terraform — infrastructure as code is
  foundational for every production-grade deployment on this roadmap
>- API Gateway + Lambda is the default serverless API pattern — understanding this pairing
  matters for both the exam and real-world architecture

**Amazon Storage Services**

- **Amazon S3:** object storage — the default storage layer for files, backups, static
  websites, and data lakes; globally accessible via HTTP
- **Amazon Glacier:** long-term archival storage — significantly cheaper than S3 Standard
  but with retrieval times ranging from minutes to hours
- **Amazon EBS:** persistent block storage attached to a single EC2 instance — survives
  instance stops, scoped to one Availability Zone
- **Amazon EFS:** shared file storage accessible across multiple EC2 instances —
  scales automatically, no capacity planning required
- **Storage Gateway:** connects on-premise infrastructure to AWS storage — the bridge
  for hybrid cloud storage without full cloud migration
- **S3 Storage Classes & Cost Awareness:** Standard, Intelligent-Tiering, Glacier —
  choosing the right class based on access frequency is a direct cost optimization lever

>**What I understood**
>- S3 is the backbone of AWS storage — almost every AWS service reads from or writes
  to S3 at some point; storage classes and pricing are guaranteed exam topics
>- EBS vs. EFS vs. S3 is a classic CLF-C02 question: EBS = one EC2 one AZ;
  EFS = shared across many EC2; S3 = object storage globally accessible via HTTP
>- Storage Gateway is the answer whenever an exam question mentions "hybrid cloud + storage" —
  it is the dedicated bridge between on-premise and AWS

**LeetCode | SQL 50 — Continued SQL Practice**

- Completed a set of LeetCode SQL 50 problems to maintain SQL fluency alongside AWS prep
- Problem types: SELECT with filtering, GROUP BY with aggregation, JOIN across multiple
  tables, subqueries and nested SELECT
- Goal: keep query writing instinctive so SQL feels automatic when data engineering
  projects begin in Month 2
```
Progress | AWS CLF-C02
- Course: René Fürst AWS CLF-C02
- Today: Sections 8–11 completed (Lectures 52–68)
- Sections remaining: 12–17
- Next: Section 12 onwards → push practice tests to 80%+ → book exam
- Target exam date: mid-May 2026
```

---

## April 26, 2026

**AWS | CLF-C02 — Day 2: Sections 6–7 completed**

Continued the René Fürst AWS CLF-C02 course. Finished Section 6 (AWS Products & Services)
and Section 7 (AWS Container) — covering Compute services in depth, all major EC2 concepts,
and the full container ecosystem on AWS.

**AWS Products & Services**

- **EC2 deep dive:** instance types, pricing models (On-Demand, Reserved, Spot, Dedicated),
  and core EC2 features — the foundation of IaaS on AWS
- **AWS Elastic Beanstalk:** PaaS layer on top of EC2 — you deploy code, AWS manages
  the underlying infrastructure automatically
- **AWS Outposts:** AWS infrastructure physically installed in your own data center —
  extends AWS into on-premise environments
- **AWS Lightsail:** simplified compute for small workloads and beginners —
  fixed pricing, no need to configure VPCs or EC2 manually
- **AWS Batch:** fully managed batch processing — runs large-scale compute jobs
  without managing the underlying servers
- **AWS Wavelength:** brings AWS compute and storage to the edge of 5G networks —
  ultra-low latency for mobile and IoT use cases

>**What I understood**
>- EC2 pricing models are a guaranteed exam topic — On-Demand is flexible but expensive,
  Reserved saves up to 72% for predictable workloads, Spot is cheapest but can be interrupted
>- Elastic Beanstalk, Lightsail, and Outposts all sit on top of EC2 — understanding EC2 first
  makes every other compute service easier to classify
>- Wavelength and Outposts exist for edge and hybrid scenarios — not standard cloud deployments,
  but the exam tests whether you can distinguish them

**AWS Container**

- **Container vs. VM:** containers share the host OS kernel and are lightweight;
  VMs include a full OS per instance — containers start faster and consume fewer resources
- **Amazon ECS (Elastic Container Service):** AWS-native container orchestration —
  run and manage Docker containers at scale without managing the control plane
- **Amazon EKS (Elastic Kubernetes Service):** managed Kubernetes on AWS —
  for teams already using Kubernetes who want AWS to manage the control plane
- **AWS Fargate:** serverless compute engine for containers — no EC2 instances to manage,
  you only define CPU and memory and AWS runs the container
- **Amazon ECR (Elastic Container Registry):** private Docker image registry on AWS —
  stores, versions, and secures container images before deployment
- **AWS App2Container (A2C):** tool to containerize existing Java and .NET applications
  without rewriting code — lift-and-shift to containers
- **AWS Copilot:** CLI tool to deploy and operate containerized apps on ECS and Fargate —
  simplifies the full container deployment workflow

>**What I understood**
>- ECS vs. EKS is a classic exam question: ECS = AWS-native, EKS = Kubernetes — choose EKS
  when the team already has Kubernetes expertise, ECS when starting fresh on AWS
>- Fargate removes the need to think about EC2 at all for containers — it is the serverless
  path for container workloads and pairs with both ECS and EKS
>- ECR is to container images what S3 is to files — a managed, secure storage layer
  that sits before every container deployment
```
Progress | AWS CLF-C02
- Course: René Fürst AWS CLF-C02
- Today: Sections 6–7 of 17 completed (Lectures 34–51)
- Sections remaining: 8–17
- Next: Section 8 — AWS Serverless
- Target exam date: mid-May 2026
```

---

## April 25, 2026

**AWS | CLF-C02 Course Started**


Today I officially started AWS CLF-C02 preparation. Worked through Sections 1–6 of 17
in a single day and completed a first practice exam with 65% — a solid baseline for
Day 1 with no prior AWS knowledge.

**What I covered today**
- Core cloud concepts: what Cloud Computing is, why companies migrate, and the advantages over On-Premise
- The three cloud deployment models: Public Cloud, Private Cloud, and Hybrid Cloud
- The three service models: IaaS, PaaS, and SaaS — the difference and when each is used
- AWS Global Infrastructure: Regions, Availability Zones, and Edge Locations and why they matter for resilience and latency
- Shared Responsibility Model: what AWS owns (Security **of** the Cloud) vs. what the customer owns (Security **in** the Cloud)
- First overview of core AWS services: EC2, S3, RDS, Lambda, VPC, IAM, CloudWatch

>**What I understood**
>- The Shared Responsibility Model is the single most important concept for the exam — almost every security question revolves around it
>- Regions and AZs are not academic concepts — they are the foundation of every cloud architecture I will build later on this roadmap
>- IaaS = EC2 (you manage everything), PaaS = Elastic Beanstalk (AWS manages infrastructure), SaaS = ready-to-use software — this model helps classify every AWS service instantly

**First AWS CLF-C02 Practice Exam | Result: 65%**
- Completed a full CLF-C02 practice simulation with 20 questions on Day 1
- Result: 65% with no prior AWS study — shows that existing cloud and API context already provides a baseline
- Gaps are expected in service-specific details, pricing logic, and compliance topics
- Target: consistently 80%+ on practice tests before booking the real exam

>**What I understood**
>- 65% on Day 1 means the foundation is there — the details come with the remaining course sections
>- Pricing and Billing is its own learning block and the most common source of errors for beginners
>- The exam tests recognition and classification, not deep engineering knowledge
```
Progress so far | AWS CLF-C02
- Course: René Fürst AWS CLF-C02
- Today: Sections 1–6 of 17 completed
- Practice exam baseline: 65%
- Next: Complete Sections 7–17 → push practice tests to 80%+ → book the exam
- Target exam date: mid-May 2026
```

---

## April 24, 2026

**Advanced SQL | Theory + Final Project Complete: Personal Reflection**

At the start, Subqueries and CTEs felt genuinely complicated. The syntax is long,
the nesting can be hard to read at first, and the mental model takes time to build.
After completing the full theory section however, the concepts feel significantly
more logical and approachable than initially expected.

The theoretical foundation is now set. What remains is consolidating this through
practice — LeetCode SQL problems and other hands-on platforms will be the focus
going forward to make SQL truly job-ready. Query performance decisions, meaning
choosing the most efficient method for a given problem to avoid unnecessary
computation, is also an area I plan to deepen over time.

I also completed the final course project, which helped connect all the covered
concepts in one practical exercise. Some gaps remain, particularly around writing
complex queries independently from scratch, but I am confident these will close
over the coming weeks through consistent practice and real-world application.

The [Maven Advanced SQL](https://www.udemy.com/course/sql-advanced-queries/) course was an excellent choice for building this foundation.
It covered every relevant concept clearly, and I would fully recommend it for anyone
targeting a similar career path. The practical side will continue to develop throughout the roadmap, especially once
Spark SQL begins in Month 3.



**SQL | Data Analysis Applications — Section 8 Completed ✓**

Today I started and fully completed Section 8 — the final practical chapter of the
Maven Advanced SQL course. These are real data analysis workflow patterns, directly
transferable to Feature Engineering and data infrastructure work.

**Duplicate Detection & Removal**
- Identified and removed duplicates using `ROW_NUMBER()` — the cleanest pattern in production
- `GROUP BY` + `HAVING COUNT(*) > 1` surfaces duplicates — `ROW_NUMBER()` removes them
- Completed the assignment and solution

```sql
WITH ranked AS (
  SELECT *,
    ROW_NUMBER() OVER (
      PARTITION BY customer_id, order_date, product_id
      ORDER BY transaction_id
    ) AS rn
  FROM orders
)
SELECT * FROM ranked WHERE rn = 1;
```

**Min / Max Value Filtering**
- Filtered rows containing the min or max value per group using both subquery and window function patterns
- Window Functions are more efficient when filtering across multiple groups simultaneously
- Completed the assignment and solution

**Pivoting**
- Learned how to reshape data from rows to columns using pivot logic in SQL
- Completed the assignment and solution

**Rolling Calculations**
- Covered rolling calculations including running totals and moving averages using window frames
- Completed the full demo, assignment, and solution

**Imputing NULL Values**
- Learned how to handle and replace NULL values in analytical datasets using `COALESCE` and window-based imputation
- Completed the full demo

---

## April 23, 2026

**SQL | Functions by Data Type — Section 7 Completed ✓**
- Covered Function Basics and Numeric Functions
- Learned `CAST()` and `CONVERT()` for explicit type conversion
- Completed the Numeric Functions assignment and solution
- Covered DateTime Functions and completed the assignment and solution
- Covered String Functions and completed the assignment and solution
- Covered Pattern Matching, including a full demo, assignment, and solution
- Covered NULL Functions and completed the assignment and solution
- Reviewed Key Takeaways and passed Quiz 5: Functions by Data Type

>Numeric, DateTime, String, Pattern Matching, and NULL handling are all directly
relevant for cleaning and transforming real-world structured data in pipelines.
These are the functions that appear daily in Feature Engineering and ETL work.

**SQL | Window Functions — Section 6 Completed ✓**

**FIRST_VALUE, LAST_VALUE & NTH_VALUE**
- `FIRST_VALUE()` grabs the first value within a partition — e.g. cheapest product per category
- `LAST_VALUE()` requires an explicit frame — without it, the window only runs up to the current row, not the end of the partition
- Correct frame definition for `LAST_VALUE()`:

```sql
LAST_VALUE(unit_price) OVER (
  PARTITION BY factory
  ORDER BY unit_price
  ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
)
```

- `NTH_VALUE(column, n)` retrieves the nth value within a partition — e.g. second most expensive item
- Key distinction: `FIRST_VALUE` is frame-safe, `LAST_VALUE` and `NTH_VALUE` always require an explicit frame

**What I understood**
- `LAST_VALUE()` without a frame almost always returns wrong results — one of the most common Window Function bugs in production
- `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` means the entire partition, regardless of current row position

**LEAD & LAG — L5 Critical**
- `LAG(column, offset, default)` accesses the value n rows before the current row
- `LEAD(column, offset, default)` accesses the value n rows after the current row
- Default offset is 1 if not specified — `LAG(revenue)` = previous row
- The optional default value prevents `NULL` for the first or last row:

```sql
LAG(revenue, 1, 0) OVER (ORDER BY order_date)
```

- Period-over-Period is the most used Feature Engineering pattern with `LAG`:

```sql
SELECT
  user_id,
  event_date,
  session_count,
  LAG(session_count) OVER (PARTITION BY user_id ORDER BY event_date) AS prev_session_count
FROM sessions;
```

>Today I completed Section 6 in full. All Window Function types are done — from Value Functions to LEAD & LAG, NTILE, Statistical Functions, and Moving Averages. Passed Quiz 4.


**Why this matters for my L5 path**
- `LAG` and `LEAD` are Non-Negotiable for time-based Feature Engineering in production ML pipelines
- Period-over-Period comparisons are used daily in Feature Stores, event tracking, and user behaviour analysis - more Data Analysis on Section 8!
- Correct frame definitions are critical — `LAST_VALUE` without a frame is a silent bug that produces wrong output

---

## April 22, 2026

**SQL | Subqueries & CTEs — Completed ✓**
- Completed Recursive CTEs — anchor member defines the start, recursive part loops until the stop condition is met
- Completed Subqueries vs CTEs vs Temp Tables vs Views, understood when each pattern is appropriate
- Reviewed Key Takeaways and passed Quiz 3: Subqueries & CTEs

>By the end of today, the concepts behind Subqueries and CTEs are fully understood and clear.
>Writing them from scratch is still developing, but the logic and structure already make complete sense.

**SQL | Window Functions — Section 6 started**
- Covered Window Function Basics — the core rule: rows are never collapsed, every row is preserved
- Broke down the full anatomy of a Window Function with `OVER (PARTITION BY ... ORDER BY ...)`
- Completed the Window Functions assignment
- Covered the available function types for Window Functions
- Learned `ROW_NUMBER()`, `RANK()`, and `DENSE_RANK()` — and the key difference between them
- Completed the Row Numbering assignment
- Learned `FIRST_VALUE()` to capture the first value in a partition
- Learned `LAST_VALUE()` to capture the last value in a partition, with careful attention to the window frame
- Learned `NTH_VALUE()` to retrieve the nth row value from within a partition

>Window Functions felt immediately more intuitive at first glance.
>`PARTITION BY` is just grouping without losing rows. `ORDER BY` inside `OVER` controls rank, not output order.

---

## April 21, 2026

**SQL | Hands-on Practice — Subqueries, CTEs & LeetCode**
- Practiced writing SQL queries independently for the first time without following a course
- Applied CTEs hands-on to solve real query problems — not just watching, but writing
- Practiced LeetCode SQL problems to validate understanding outside of course material
- Understood the concepts behind Subqueries and CTEs clearly — the logic makes sense
- Noticed that translating the concept into actual written SQL is still challenging at this stage — which is completely normal for day 2 of advanced SQL

> Writing SQL from scratch is harder than understanding it — and that gap closes only through repetition and use. This is exactly where I am right now, and it is the right place to be.

**SQL | Subqueries & CTEs**

**Subqueries**
- A subquery is a query inside another query — the inner query always runs first
- Scalar Subquery in `SELECT`: returns exactly one value, used to compare each row against a global aggregate
- Derived Table in `FROM`: treats a subquery result as a temporary table — always needs an alias
- Subquery in `WHERE` / `HAVING`: filters rows based on a dynamically calculated value
- `HAVING` cannot reference `SELECT` aliases — always repeat the aggregate function directly
- `ANY`: condition must be true for at least one value — equivalent to `> MIN()`
- `ALL`: condition must be true for every value — equivalent to `< MIN()`
- `EXISTS`: returns `TRUE` or `FALSE` based on whether a subquery returns any rows at all
- Correlated Subquery: inner query references the outer row — runs once per row, important for performance awareness

**CTEs**
- A CTE is a named temporary result set defined with `WITH name AS (...)` before the main query
- The CTE block is evaluated first — the outer query reads from it like a real table
- Direct equivalent of a Derived Table but far more readable and modular
- A single CTE can be referenced multiple times in the same query — avoids repeating logic
- Multiple CTEs can be chained with commas — each one can build on the previous

```sql
WITH step_one AS (
  SELECT factory, COUNT(*) AS product_count
  FROM products
  GROUP BY factory
),
step_two AS (
  SELECT factory, product_count
  FROM step_one
  WHERE product_count > 2
)
SELECT * FROM step_two
ORDER BY product_count DESC;
```

**Subqueries vs CTEs**
- Subqueries: inline, one-time use, harder to read when nested
- CTEs: named, reusable, easy to debug step by step
- Performance is similar — CTEs win on readability and maintainability
- Rule of thumb: subquery for simple one-liners, CTE for anything more complex

**Why this matters for my L5 path**
- CTEs are the standard query pattern in Spark SQL, dbt, Feast Feature Store, and every modern data pipeline
- Multiple CTEs map directly to pipeline stages — each CTE is one transformation step
- This is not just SQL theory — this is how production Feature Engineering queries are written

>Today I completed the most conceptually challenging chapter of the Maven Advanced SQL course. Subqueries and CTEs are the foundation of every real-world data engineering query pattern.

---

## April 20, 2026

**Advanced SQL | Month 2 Started**
- Officially started Month 2 of the L5 roadmap today
- Chose Maven Advanced SQL Querying as the main SQL course for this month
- Confirmed that Maven is the better fit for my L5 goal because it focuses on advanced querying, data analysis, subqueries, CTEs, window functions, and core SQL syntax
- The course being in MySQL is not a problem, because the concepts transfer directly to PostgreSQL and other relational databases

**SQL | Multi-Table Analysis — Review**
- Reviewed all JOIN types as a knowledge refresh: `INNER JOIN` and `LEFT JOIN` are the most practical, while `RIGHT JOIN` and `FULL JOIN` are less common in day-to-day work
- Revisited joining on multiple columns and joining more than two tables in a single query
- Revisited Self Joins and Cross Joins
- Reviewed `UNION` vs `UNION ALL`
- Completed Quiz 2 to validate the full section
>This was a deliberate review session, not new material.
Tomorrow: Subqueries and CTEs — which I already applied today to fix the `HAVING` alias issue.

**Why this matters for my L5 path**
- JOINs are Non-Negotiable for Spark SQL, Feature Stores, ETL pipelines, and any real multi-table data work
- `UNION` and `UNION ALL` are used constantly when merging data sources in pipelines
- Multi-table joining is a daily pattern in production data infrastructure

**SQL Environment Setup**
- Set up my main SQL environment with TablePlus + Docker + PostgreSQL
- Started a local PostgreSQL container successfully
- Connected to the container through TablePlus
- Imported the Maven course SQL setup into the containerized PostgreSQL database
- Verified that the `create_statements.sql` import worked correctly
- Confirmed that the `students` table exists and contains data

**SQL Learning Insight**
- Ran into an issue when trying to use a `SELECT` alias inside `HAVING`
- Learned that aliases from the `SELECT` clause are not available directly inside `HAVING`
- Fixed the problem by rewriting the query with a CTE
- Understood that the content inside the CTE parentheses is evaluated first
- That made my alias `avg_gpa` available outside the CTE for later filtering
- This made the execution order of SQL much clearer to me

**Why This Matters for My L5 Path**
- PostgreSQL, Docker, TablePlus, advanced querying, and CTEs are all part of building a strong data engineering foundation
- The goal is not just to learn SQL syntax, but to build the ability to query and work with real structured data in a clean, reproducible environment
- This setup is for now more directly aligned with my path toward Data & Feature Infrastructure / ML Platform Engineering

**Next Steps**
- Continue the Maven Advanced SQL course
- Use the Docker + PostgreSQL + TablePlus setup for all exercises
- Import course datasets step by step, only when needed for the current lesson

---

>## Month 2 TIL ⬆️

>*Entries above this line belong to Month 2 starting April 20, 2026.*

---

>## Month 1 TIL ⬇️

>*All entries below this line belong to Month 1.*

---

## April 19, 2026

**Milestone · Month 1 of the L5 Roadmap: COMPLETED ✓**
Month 1 (April 2026) — Python · SQL Basics · Git · Linux — is done.
Month 2 starts tomorrow: SQL Window Functions · Docker · AWS CLF-C02.

---

**Python | Angela Yu Bootcamp — Day 100 · Final Project**

>The final notebook of Angela Yu's 100-Days-of-Code Python Bootcamp was a complete data analysis project using real US education statistics datasets.

**Data Loading & Exploration**
- Loaded multiple CSV files with `pd.read_csv()`
- Inspected structure using `.head()`, `.shape`, `.dtypes`, and `.describe()`
- Renamed columns and reviewed them for relevance

**Data Cleaning — L5 Core Skill**
- Detected missing values with `isna().sum()`
- Applied `fillna()` and `dropna()` based on context rather than blindly
- Checked for and removed duplicates using `duplicated()` and `drop_duplicates()`
- Converted dirty numeric columns using the standard pipeline:
  `astype(str)` → `.str.replace()` → `pd.to_numeric(errors='coerce')`

**Aggregation & Ranking**
- Aggregated data by state with `groupby()` and `.mean()`
- Used `sort_values()` ascending and descending to produce rankings
- Retrieved best and worst performing states using `iloc[0]` and `iloc[-1]`
- Identified the highest and lowest high school completion rates per state

**What I understood**
- The `astype(str)` → `.str.replace()` → `pd.to_numeric()` pattern is the standard approach for messy numeric columns in real-world datasets
- `groupby().mean().sort_values()` is a clean aggregation pipeline for group-level insights
- These patterns apply directly to feature engineering in data pipelines

>**What I deliberately skipped**
>- All visualisations including barplots, scatterplots, and heatmaps — not relevant for Data & Feature Infrastructure work at L5. Time better spent on pipeline logic.

**SQL | Basics Completed ✓**
Today I finished the remaining SQL sections and closed out the full SQL basics chapter.

- Completed Views: `CREATE VIEW`, `ALTER VIEW`, `DROP VIEW`
- Completed `CASE WHEN` practice and challenge exercises
- Completed `COALESCE` — essential for NULL handling in feature pipelines
- Completed `NULLIF` — useful for safe division and NULL conversion patterns
- Completed `SUB-SELECT` / Subqueries — important for complex queries in Spark SQL
- Completed `SELF-JOIN`, `CROSS JOIN`, and `NATURAL JOIN` — full JOIN coverage done
- Reviewed SQL Best Practices section in full
  
>The gap that remains — `ROW_NUMBER()`, `RANK()`, `DENSE_RANK()`,
`PARTITION BY`, `LAG/LEAD`, and CTEs — is exactly what Month 2 is for.
That work begins tomorrow with MODE SQL.

## April 18, 2026

**Python | Auto Feature Pipeline Project Prototype**

Today I built and completed the first working version of my `auto-feature-pipeline` project. It now runs end-to-end: it fetches product data from an external API, validates selected fields against a config-driven schema, generates derived features, and exports the final output to both JSON and CSV. For now, the pipeline uses a fallback feature generation path, which still allowed me to test the full architecture successfully even without a live OpenAI API key.

The project is structured in a modular way with separate files for fetching, validation, feature engineering, registry/export, and orchestration. What matters most to me is that this is not just a random script — it is my first small step toward thinking like a Data & Feature Infrastructure / ML Platform Engineer: modular code, reproducible flow, configuration-driven logic, and outputs that can later evolve into a real feature pipeline.

At this stage, the project is intentionally simple. I am still in Month 1 of my roadmap, so my current focus remains on Python, SQL, Git, and Linux fundamentals. The more advanced infrastructure and ML platform topics are planned for later stages, not ignored. This project is simply the foundation.

>**Disclaimer:**  
>The inspiration for this project came from yesterday’s `jikan-feature-pipeline`, which effectively marked the starting point for this direction. That project has already been published on GitHub. If this `auto-feature-pipeline` continues to meet my expectations as I refine it, it will also be released publicly.

>**What this project currently demonstrates**
>- API data ingestion
>- Config-driven validation
>- Modular Python project structure
>- Fallback-based feature generation
>- JSON and CSV export
>- Basic debugging of environment, import, and request issues

>**What I want to improve next**
>- Expand the pipeline to use more input fields such as `title`, `description`, `brand`, `rating`, and `stock`
>- Improve feature generation quality so derived features reflect more than only price and category patterns
>- Add stronger logging and better exception handling
>- Add unit tests for each module
>- Improve documentation and architecture notes
>- Make the pipeline easier to extend for other APIs and schemas

>**Roadmap-aligned future improvements**
>- Docker for reproducible local execution and environment consistency
>- AWS for storage, deployment, and infrastructure thinking
>- Spark for scaling feature computation beyond small local datasets
>- Kafka and Airflow for streaming and orchestration patterns
>- Feast for feature store concepts
>- MLflow and Metaflow for experiment tracking and ML workflow management
>- CI/CD for automated testing and deployment
>- Better data quality checks, schema evolution handling, and performance optimization

**Python | Data Cleaning, Feature Engineering & Time-Series Analysis**
- Cleaned and explored a real dataset with Pandas by handling missing values, duplicates, datetime parsing, and feature creation
- Built a robust `Year` feature from mixed-format date strings and used it for time-based analysis
- Learned that mixed date formats often require more careful parsing than a single strict datetime format
- Used `groupby()`, `value_counts()`, and `size()` to answer practical analysis questions from the dataset
- Created descriptive statistics for both numeric and categorical columns to understand the data structure before visualisation
- Analysed launch activity by organisation, country, year, month, and mission status
- Compared total launches, successful launches, and failed launches over time
- Calculated failure rates over time and added a rolling average to smooth short-term fluctuations
- Built a country-level feature from messy location data and normalised historical or non-standard place names
- Converted country data into ISO-3 codes to enable choropleth mapping
- Created Plotly visualisations including line charts, bar charts, histograms, sunburst charts, pie charts, and choropleth maps
- Explored seasonal patterns in launch activity by month and identified the most and least active months
- Compared launch dominance across organisations over time, including the leading organisation in each year
- Analysed Cold War-era launch competition between the USA and the USSR
- Included former Soviet launch locations like Kazakhstan when analysing historical USSR totals
    
    **Most Relevant for My L5 Data & Feature Infrastructure ML Path**
    - Data cleaning and feature engineering from messy raw data
    - Building reliable time-based features from inconsistent date formats
    - Aggregation logic with `groupby()` for metrics, trends, and comparisons
    - Country normalisation and categorical mapping for analytical consistency
    - Time-series analysis with rolling averages and year-on-year trends
    - Interpreting data quality issues before building metrics or dashboards
    - Using domain context to define correct grouping logic, especially for historical datasets
    - Creating reusable analysis patterns that can be applied in future data and ML infrastructure work
    
    **Less Relevant for My L5 Data & Feature Infrastructure ML Path**
    - Exact Plotly syntax for every chart type
    - The specific styling details of each visualisation
    - Building a choropleth map mainly as a visualisation exercise
    - Memorising all country-code mappings by hand
    - Notebook-specific formatting details that are useful now but less important long term
    
    **What This Taught Me**
    - Data engineering thinking matters more than just plotting
    - Correct feature definitions are often more important than the chart itself
    - Historical datasets need domain-aware cleaning, not blind automation
    - Reusable analysis patterns are more valuable than one-off notebook tricks

**SQL | DROP TABLE, CHECK Constraints & Views**
- Learned how to use `DROP TABLE` to remove database tables when they are no longer needed
- Understood how `CHECK` constraints enforce data rules directly inside the database
- Practiced `CREATE TABLE` in an exercise to define structure and constraints from the start
- Reviewed import and export workflows for moving data in and out of SQL systems
- Explored the concept of views as reusable virtual tables for simplified querying
- Learned how to create a view with `CREATE VIEW`
- Learned how to update a view with `ALTER VIEW` or `REPLACE VIEW`
- Learned how to remove a view with `DROP VIEW`


---

## April 17, 2026

**Python | Requests & APIs / Jikan Feature Pipeline**
- Built a full Python data pipeline split into three clear layers
- Used `requests.get()`, `raise_for_status()`, and `response.json()` to ingest data from the Jikan REST API, which provides top anime data from MyAnimeList
- Validated the structure of the API response and cleaned individual anime records
- Normalised missing or incorrectly typed fields by converting them to `None` or fallback values
- Built derived features from the cleaned raw data:
  - `is_high_score` → boolean flag for score >= 8
  - `popularity_bucket` → categorisation into `very_popular`, `popular`, `mid_popular`, or `niche` using `if/elif/else`
  - `is_long_running` → boolean flag for episode counts greater than 24
  - `genre_count` → number of genres using `len()`
  - `has_multiple_genres` → boolean flag for more than one genre
- Added `None` protection across all feature logic because external APIs do not always return complete data
- Saved the transformed feature records as `feature_records.json` in the project folder using `Path(__file__).resolve().parent`

**First Public GitHub Project**
- Published a first public project on GitHub for the first time
- Combined API fundamentals, feature engineering, JSON output, and GitHub publishing in one day
- Finished the day with a strong sense of progress and a concrete public artifact

**Python | HTTP Requests, APIs & Environment Management**
- Built a PDF-to-Audio pipeline using `PyPDF2` to extract text and the
  ElevenLabs SDK to convert it to speech
- Managed API keys securely using `python-dotenv` and a `.env` file —
  keeping secrets out of source code
- Used `Path(__file__).parent` to load `.env` relative to the script location,
  making the path independent of the working directory
- Debugged a series of 401 API errors by distinguishing between
  `needs_authorization` (key not received) and `invalid_api_key` (wrong key)
- Resolved a mismatched virtual environment by identifying the active `.venv`
  path via `which python`
- Installed `ffmpeg` via Homebrew to enable audio playback through the
  ElevenLabs `play()` function
- Generated test PDFs programmatically using `fpdf` to validate the full
  pipeline end-to-end
- Configured VS Code workspace settings to correctly inject environment
  variables into the terminal

**NOTE | Relevance to Core Goal:**
> Proper environment isolation (`venv`), secret management (`.env`) and API
> error handling are foundational skills for any cloud or data engineering workflow.
> Understanding the difference between authentication and authorisation errors
> is directly applicable to working with cloud APIs, AWS SDKs and
> infrastructure tooling at scale.

**Python | Image Processing & Color Extraction**
- Loaded images as NumPy arrays using PIL and inspected array dimensions to understand height, width, and RGB channels
- Reshaped 3D image arrays `(height, width, 3)` into 2D pixel tables `(total_pixels, 3)` using `reshape(-1, 3)`
- Applied KMeans clustering with `n_clusters=10` to extract the top 10 dominant colors from pixel data
- Converted RGB cluster centers into HEX color codes using string formatting for web-friendly output
- Treated images as feature matrices where each pixel is a data point with 3 features: R, G, and B

**NOTE | Relevance to Core Goal:**
> This follows a useful feature engineering pattern: raw image → pixel feature extraction → clustering → dominant features.
> That pattern is directly relevant to production ML pipelines for dimensionality reduction and feature compression.

---

## April 16, 2026

**Python | Statistical Analysis & Hypothesis Testing**
- Visualised data distributions using histograms and superimposed multiple histograms
  with different sample sizes on the same chart
- Smoothed histogram data with a Kernel Density Estimate (KDE) to reveal the
  underlying distribution shape
- Improved KDE accuracy by specifying boundary constraints on the estimate
- Tested for statistical significance using `scipy` and interpreted p-values to
  determine whether an observed effect is real or due to chance
- Highlighted specific time periods on a Matplotlib time series chart to draw
  attention to key events in the data
- Added and configured a legend in Matplotlib for multi-series charts
- Used `np.where()` to conditionally process array elements without loops

**Python | Multivariable Regression**
- Used `sns.pairplot()` to quickly scan for relationships and correlations
  across all variable pairs in a dataset
- Split data into training and testing sets to evaluate model performance
  on unseen data
- Ran a multivariable regression to model a target variable using
  multiple input features simultaneously
- Evaluated the model by inspecting the sign and magnitude of its coefficients
  to confirm they match real-world logic
- Analysed residuals to detect patterns that indicate model weaknesses
  or violated assumptions
- Applied a log transformation to skewed data to improve regression
  model performance and linearity
- Made predictions by feeding custom input values into the trained model

**NOTE | Data Visualisation (lower priority for core goal):**
> Plotly, Matplotlib and Seaborn visualisation techniques 
> are not a primary focus for the path toward Data & Feature Infrastructure
> and ML Platform Engineering. Charts and visual tooling play a minor role
> in production data systems compared to pipeline engineering, distributed processing,
> and feature store architecture. Covered out of completeness and general data literacy.

**SQL | Tables & Columns**
- Reviewed the role of primary keys and foreign keys in relational database design
- Defined column-level constraints to enforce data integrity rules at the schema level
- Created new tables from scratch using `CREATE TABLE` with defined columns and types
- Practiced table creation with real examples in `CREATE TABLE — Praxis`
- Inserted new records into tables using `INSERT INTO`
- Updated existing records conditionally using `UPDATE ... SET ... WHERE`
- Deleted specific rows from a table using `DELETE FROM ... WHERE`
- Modified an existing table structure with `ALTER TABLE` — adding, renaming and dropping columns
- Practiced `ALTER TABLE` operations hands-on in `ALTER TABLE — Praxis` ✅

---

## April 15, 2026

**Python | NumPy & N-Dimensional Arrays**
- Created arrays manually with `np.array()`, as a number sequence with `np.arange()`,
  with random values using `np.random()`, and with evenly spaced values using `np.linspace()`
- Read array dimensions with `.shape` to understand structure before operations
- Sliced and subsetted multi-dimensional arrays with `arr[0:2, 1:]`
- Applied broadcasting to perform operations between arrays of different shapes
- Ran scalar operations directly on arrays — `arr * 2`, `arr + 10` — without loops
- Performed matrix multiplication with `np.matmul(a1, b1)` and the shorthand `a1 @ b1`
- Located non-zero elements by index using `np.nonzero()`
- Loaded an image with `Image.open()` from PIL and confirmed every image is a
  3D array with shape `(height, width, 3)` representing RGB channels

**Python | Seaborn & Linear Regression**
- Cleaned currency strings across multiple columns using nested loops with
  `.astype(str)` before `.str.replace()` to avoid `AttributeError`
- Ran quick data quality checks with `data.duplicated().sum()` and `data.dtypes`
- Filtered rows with `.loc[]` using multiple conditions combined with `&` and `|`
- Used `.query()` as a cleaner, more readable alternative to `.loc[]` for filtering
- Derived decade values from years using floor division — `year // 10 * 10`
- Plotted a scatter chart with an automatic regression line using `sns.regplot()`
- Applied a pre-built dark grid style with `sns.axes_style('darkgrid')`
- Added a third dimension to a scatter chart by mapping a numeric column to bubble `size`
- Fitted a linear regression model with `LinearRegression().fit(X, y)` from scikit-learn
- Interpreted the R² score as a measure of model fit — 0 means no explanatory power, 1 means perfect fit
- Read regression coefficients to quantify how much revenue increases per dollar of budget
- Concluded that higher budgets correlate with higher revenue but with significant spread

**Python | Capstone Data Analysis Project**
- Investigated and handled NaN values across a large real-world dataset
- Converted object and string columns to numeric types for analysis
- Applied `.value_counts()`, `.groupby()`, `.merge()`, `.sort_values()` and `.agg()` in a full analysis pipeline
- Created a rolling average to smooth time-series data and surface underlying trends
- Used `sns.lmplot()` with `row`, `hue`, and `lowess` parameters to show best-fit lines across multiple categories
- Visualised data distribution and descriptive statistics using a Seaborn histogram
- Compared box plots vs time-series analysis to understand how the same data tells different stories depending on the view

**NOTE | Data Visualisation (lower priority for core goal):**
> Plotly, Matplotlib and Seaborn visualisation techniques 
> are not a primary focus for the path toward Data & Feature Infrastructure
> and ML Platform Engineering. Charts and visual tooling play a minor role
> in production data systems compared to pipeline engineering, distributed processing,
> and feature store architecture. Covered out of completeness and general data literacy.

**SQL | Date & Time Functions**
- Got an overview of all available date and time functions in SQL

**SQL | Data Types**
- Learned how SQL categorises data into types: numeric, text, date/time, boolean
- Understood why correct data types matter for storage efficiency and query performance

---

## April 14, 2026

**Python | Pandas & Matplotlib**
- Used `.describe()` to get a quick statistical summary of a DataFrame
- Converted string columns to proper datetime with `pd.to_datetime()`
- Resampled two DataFrames to the same monthly frequency with `.resample('ME').sum()` and `.asfreq('ME')` to align them for comparison
- Smoothed noisy time series data with `.rolling(window=6).mean()` to reveal underlying trends
- Checked data quality with `.isna().values.sum()` before analysis
- Formatted a date-based x-axis using `YearLocator` and `DateFormatter` from `matplotlib.dates`
- Built a dual y-axis chart with `ax.twinx()` to overlay two datasets with different scales on one figure
- Differentiated two lines visually using `linestyle='--'` and `linestyle='-.'` combined with `'o'` and `'^'` markers
- Set `dpi=200` to export high-resolution charts and fine-tuned layout with `xlim`, `ylim`, `linewidth` and HEX colour codes
- Added `.grid()` to make seasonal patterns easier to read across a long time range

**Key Insight | Google Trends as a Leading Indicator**
- Noticed that search interest in *"unemployment benefits"* spiked weeks **before** the official unemployment rate appeared in FRED data
- Confirmed by the COVID spike in April 2020 where UNRATE hit ~14.7% — web searches predicted it earlier
- Concluded that search volume can be used as a real-time economic signal ahead of official reporting

**SQL | String Functions**
- Combined first and last name columns into a single field using `CONCATENATE`
- Located the position of a character inside a string with `POSITION` to split or validate data
- Extracted specific parts of a string by position and length using `SUBSTRING`
- Measured string length with `LENGTH` for data validation and cleaning
- Standardised casing across inconsistent text data with `LOWER` and `UPPER`

**SQL | Mathematical Functions & Operators**
- Applied `+`, `-`, `*`, `/` directly inside `SELECT` to compute derived columns on the fly
- Rounded query results to two decimal places with `ROUND()` for cleaner output
- Used `CEILING()` and `FLOOR()` to round values up or down to the nearest integer
- Retrieved absolute values from negative numbers with `ABS()` for distance and deviation calculations
- Calculated remainders with `MOD()` to filter even/odd rows and implement modulo-based logic

---

## April 13, 2026

**Python | Data Exploration with Pandas**
- Exploring DataFrames with `.head()`, `.tail()`, `.shape`, `.columns`, `.dtypes`
- Finding NaN values with `.isnull().sum()` and cleaning with `.dropna()` / `.fillna(0)`
- Selecting columns with `df['col']` and `df[['col1', 'col2']]`
- Accessing individual cells with `df['col'][index]` and `.loc[index]`
- Finding min/max values and their positions with `.min()`, `.max()`, `.idxmin()`, `.idxmax()`
- Sorting data with `.sort_values()` and adding new columns with `.insert()`
- Renaming columns with `.rename(columns={...})`
- Aggregating and grouping with `.groupby()` + `.sum()` / `.mean()` / `.count()`

**Python | Data Visualisation with Matplotlib**
- Cleaning date formats with `pd.to_datetime()`
- Reshaping DataFrames with `.pivot(index=, columns=, values=)`
- Replacing missing values after pivot with `.fillna(0, inplace=True)`
- Checking for NaN across entire DataFrame with `.isna().values.any()`
- Creating line charts with `plt.plot(x, y)`
- Styling charts with `.figure(figsize=)`, `.xlabel()`, `.ylabel()`, `.ylim()`, `.legend()`
- Plotting multiple lines in one chart
- Smoothing time series data with `.rolling(window=6).mean()`

**SQL | Comments & UNION**
- Inline comments with `--` and block comments with `/* */`
- `UNION` removes duplicates · `UNION ALL` keeps all rows
- Practice Test 2 completed ✅

