## Filippo Sartori

**Real-Time Data Engineer** — streaming pipelines, complex event processing, rare-event detection.

M.Sc. Computer Engineering, Politecnico di Milano (2026). Relocating to **Santiago, Chile** in November 2026.

---

### What I work on

I build data pipelines that process events as they arrive, and I measure them to find out
when each design is actually the right one.

My M.Sc. thesis was two complementary studies over **~49.5 million IoT sensor events** sampled
at 200 Hz: one on stream processing, one on incremental classification. The goal was not to
crown a winner but to establish under which conditions each paradigm — batch or incremental,
centralised or distributed — is the appropriate choice.

**What I found**

- **Memory growth, not raw speed, decides production viability.** The distributed variant holds
  ~15 MB per engine, bounded by window state rather than stream length. The single-threaded one
  reaches 1,308 MB and loses 36% of its throughput to garbage-collection pressure.
- **The message broker is not the bottleneck.** In the Kafka variant, transport accounts for 9%
  of wall-clock time — 45 seconds out of 504. The other 91% is CEP compute, and the real cost
  inside it is JSON deserialisation, not the query logic.
- **The class-balancing mechanism matters more than the model architecture.** Every streaming
  model collapses to chance level without rebalancing and recovers to 0.86–0.98 with it.

**What I built along the way**

- **Event-time watermarking** for out-of-order streams — adaptive delay estimation over a
  300-sample moving window, monotonic advance — validated by set-equivalence against a
  deterministic total-ordering baseline. Correctness measured, not argued.
- **Idempotent replay** through per-topic/partition offset checkpointing with persisted state,
  so repeated runs produce no duplicates. The precondition that made every benchmark comparison
  valid.
- **Per-event observability** — structured JSON logs carrying topic, partition, offset,
  event-time, arrival-time and the watermark that authorised each release. Any run is
  reconstructable from its logs alone, which is how a GC-induced throughput drop can be told
  apart from buffer accumulation.
- **Full lifecycle automation** with Docker Compose: build, topic provisioning, stack
  orchestration, benchmark execution, results collection.

---

### 📌 Featured

**[debs2013-cep-streaming-ml](https://github.com/sartorifilippo10/debs2013-cep-streaming-ml)**
Three CEP architectures compared on the ACM DEBS 2013 Grand Challenge — throughput, memory and
correctness — plus a batch-vs-streaming ML study on rare-event detection over imbalanced data.
`Java 17` `Apache Kafka` `Esper CEP` `EPL` `Docker Compose` `Python` `River` `scikit-learn`

---

### Stack

**Streaming & data engineering** — Apache Kafka · Esper CEP · EPL · event-time processing ·
watermarking · idempotent replay · Spark Structured Streaming
**Languages** — Java 17 · Python · SQL
**ML** — scikit-learn · imbalanced-learn · River · stream-learn · pandas · NumPy · SciPy
**Infrastructure** — Docker · Docker Compose · Maven · Git · JVM profiling · GC analysis

**Currently learning** — dbt · Apache Airflow · BigQuery · Snowflake

---

### Get in touch

📍 Italy → Santiago, Chile (November 2026) · 🇪🇺 EU citizen
✉️ sartori.filippo.10@gmail.com
