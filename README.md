## Filippo Sartori

**Data Engineer** — real-time pipelines, complex event processing, rare-event detection.

M.Sc. Computer Engineering, Politecnico di Milano (2026). Relocating to **Santiago, Chile** in November 2026.

---

### What I build

Data pipelines that process events as they arrive — and the measurements that show
when each design is actually the right one.

For my M.Sc. thesis I built a real-time processing pipeline over **~49.5 million IoT
sensor events** sampled at 200 Hz: three concurrent continuous queries in Esper EPL on
Java 17, implemented three ways — single-threaded, Kafka-backed across 17 topics, and
distributed with one CEP engine per entity.

**What that involved building**

- **Event-time watermarking** for out-of-order streams — adaptive delay estimation over a
  300-sample moving window, monotonic advance — validated by set-equivalence against a
  deterministic total-ordering baseline. Correctness measured, not argued.
- **Idempotent replay** through per-topic/partition offset checkpointing with persisted
  state, so repeated runs produce no duplicates. The precondition that made every
  benchmark comparison valid in the first place.
- **Per-event observability** — structured JSON logs carrying topic, partition, offset,
  event-time, arrival-time and the watermark that authorised each release. Any run is
  reconstructable from its logs alone, which is how a GC-induced throughput drop can be
  told apart from buffer accumulation.
- **Full lifecycle automation** with Docker Compose: build, topic provisioning, stack
  orchestration, benchmark execution, results collection.
- **A benchmarking harness** with memory and garbage-collection profiling under sustained
  load, which is what turned a three-way comparison into an actual decision rule.
- **12 batch and incremental ML models** for rare-event detection on 5:1 imbalanced data,
  and the rebalancing pipeline they need to work at all.

---

### What I found

- **Memory growth, not raw speed, decides production viability.** The distributed variant
  holds ~15 MB per engine at 19,762 ev/s, bounded by window state rather than stream
  length. The single-threaded one reaches 1,308 MB and loses 36% of its throughput to
  garbage-collection pressure.
- **The crossover sits at ~2.5M events.** Below it the single-threaded design wins on
  total cost; above it the distributed one. The output is a selection guide, not a ranking.
- **The class-balancing mechanism matters more than the model architecture.** Every
  incremental model collapses to chance level without rebalancing and recovers to
  0.86–0.98 with it — so the gap between paradigms was removable, not structural.
- **Correctness has to be measured.** I validated the watermarking implementation by
  set-equivalence against a deterministic baseline rather than asserting it worked, and
  the idempotent replay is what made every benchmark comparison valid in the first place.

I report results that go against me: the thesis states a negative result I predicted
before running the experiments, and dismantles one of my own perfect scores as a
single-seed artefact.

---

### Featured

**[debs2013-cep-streaming-ml](https://github.com/sartorifilippo10/debs2013-cep-streaming-ml)**
A real-time CEP pipeline on the ACM DEBS 2013 Grand Challenge, built three ways and
benchmarked on throughput, memory and correctness — plus a batch-vs-incremental ML study
on rare-event detection over imbalanced streams.
`Java 17` `Apache Kafka` `Esper CEP` `EPL` `Docker Compose` `Python` `River` `scikit-learn`

---

### Stack

**Streaming & data engineering** — Apache Kafka · Esper CEP · EPL · event-time processing ·
watermarking · idempotent replay · Spark Structured Streaming
**Languages** — Java 17 · Python · SQL
**ML** — scikit-learn · imbalanced-learn · River · stream-learn · pandas · NumPy · SciPy
**Infrastructure** — Docker · Docker Compose · Maven · Git · JVM profiling · GC analysis

**Currently building** — advanced SQL · AWS data stack · Airflow · Terraform · applied AI on pipelines

---

### Get in touch

Italy → Santiago, Chile (November 2026) · EU citizen
[LinkedIn](https://www.linkedin.com/in/filippo-sartori-de) · sartori.filippo.10@gmail.com
