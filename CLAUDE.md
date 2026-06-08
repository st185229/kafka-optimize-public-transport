# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Real-time streaming pipeline for the Chicago Transit Authority (CTA) "L" rail network. Simulates train arrivals, turnstile ridership, and weather events through a Kafka ecosystem, displaying live transit status on a Tornado web dashboard.

## Infrastructure

All Kafka services run in Docker Compose (Confluent Platform 5.2.2). The four Python processes run directly on the host, not in containers.

```
docker-compose up   # start all services (takes 3–5 min on first run)
```

Services available after startup:

| Service | Host URL |
|---|---|
| Dashboard | http://localhost:8888 |
| Kafka Connect UI | http://localhost:8084 |
| Kafka Topics UI | http://localhost:8085 |
| Schema Registry UI | http://localhost:8086 |
| Kafka REST Proxy | http://localhost:8082 |
| Schema Registry | http://localhost:8081 |
| Kafka Connect API | http://localhost:8083 |
| KSQL | http://localhost:8088 |
| PostgreSQL | `jdbc:postgresql://localhost:5432/cta` (user: `cta_admin`, password: `chicago`) |

## Running the Application

Each process needs its own virtualenv. All four must run concurrently for end-to-end operation.

**Producers (terminal 1):**
```bash
cd producers && virtualenv venv && . venv/bin/activate
pip install -r requirements.txt
python simulation.py
```

**Faust stream processor (terminal 2) — must start before the dashboard:**
```bash
cd consumers && virtualenv venv && . venv/bin/activate
pip install -r requirements.txt
faust -A faust_stream worker -l info
```

**KSQL setup (run once, before dashboard):**
```bash
cd consumers && . venv/bin/activate
python ksql.py
```

**Dashboard / consumer server (terminal 3) — start last:**
```bash
cd consumers && . venv/bin/activate
python server.py
```

`server.py` performs a hard startup check: it exits immediately if `TURNSTILE_SUMMARY` or `org.chicago.cta.stations.table.v1t001` do not exist in Kafka. Run Faust and KSQL first.

## Architecture

### Data Flow

```
PostgreSQL ──JDBC──► Kafka Connect ──► com.cta.stations.data.rawt001.stations
                                              │
                                         Faust app
                                              │
                                              ▼
                               org.chicago.cta.stations.table.v1t001 (JSON)

simulation.py ──AvroProducer──► org.chicago.cta.station.arrivals.t001 (Avro)
              ──AvroProducer──► com.cta.stations.turnstile.entry (Avro)
              ──REST Proxy────► org.chicago.cta.weather.v1 (Avro)

com.cta.stations.turnstile.entry ──KSQL GROUP BY──► TURNSTILE_SUMMARY (JSON)

All four output topics ──KafkaConsumer × 4──► Tornado server ──► status.html
```

### Kafka Topic Catalogue

| Topic | Producer | Format |
|---|---|---|
| `org.chicago.cta.station.arrivals.t001` | Station (AvroProducer) | Avro / 10 partitions |
| `com.cta.stations.turnstile.entry` | Turnstile (AvroProducer) | Avro / 10 partitions |
| `org.chicago.cta.weather.v1` | Weather (REST Proxy) | Avro / 10 partitions |
| `com.cta.stations.data.rawt001.stations` | Kafka Connect JDBC | JSON |
| `org.chicago.cta.stations.table.v1t001` | Faust | JSON / 1 partition |
| `TURNSTILE_SUMMARY` | KSQL | JSON |

### Producer Side (`producers/`)

- `simulation.py` — entry point; owns the `TimeSimulation` loop. Each 5-second step advances three `Line` objects (Blue, Red, Green), each with 10 bidirectional trains.
- `models/producer.py` — base `Producer` class. Wraps `AvroProducer` and `AdminClient`; auto-creates topics on first use via a class-level `existing_topics` set.
- `models/station.py` — extends `Producer`; emits arrival events. Each station owns one `Turnstile`.
- `models/weather.py` — extends `Producer`; sends events via HTTP POST to the REST Proxy (not AvroProducer) because the scenario simulates legacy hardware.
- `connector.py` — configures the Kafka Connect JDBC Source connector on startup; idempotent (skips if connector already exists).
- `models/schemas/` — Avro schemas (JSON). Loaded at class definition time via `avro.load()`.

### Consumer Side (`consumers/`)

- `server.py` — Tornado web server on `:8888`. Runs four `KafkaConsumer` instances as async coroutines on the single IOLoop. No threads.
- `consumer.py` — `KafkaConsumer` wraps either `AvroConsumer` or plain `Consumer`; `is_avro=False` is used for JSON topics (KSQL output, Faust output).
- `faust_stream.py` — Faust app `stations-stream`; transforms raw station records (boolean `red/blue/green` columns) into `TransformedStation` (string `line` field). Uses `store="memory://"` so state is rebuilt from Kafka on restart.
- `ksql.py` — one-shot script; POSTs two KSQL statements to create the `turnstile` table and the `TURNSTILE_SUMMARY` aggregation. Idempotent (skips if summary topic exists).
- `models/lines.py` → `models/line.py` → `models/station.py` — in-memory state hierarchy; updated by `process_message()` callbacks from each consumer.

### Shared Constants

Both `producers/constants.py` and `consumers/constants.py` define the same `Constants` class with identical topic names and endpoint URLs. All addresses are hard-coded to `localhost`; when configuring Kafka Connect itself (which runs inside Docker), use the Docker-internal URL `kafka0:19092` / `postgres:5432`.

## Debugging Tips

- Delete a misconfigured Kafka Connect connector: `curl -X DELETE localhost:8083/connectors/stations`
- Drop and recreate KSQL tables: enter the KSQL CLI with `ksql`, then `TERMINATE <query_name>` before `DROP TABLE <table>`.
- `topic_check.py` in `consumers/` provides a simple `topic_exists()` helper against the local broker — useful for manual checks.
