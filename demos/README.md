# Engineering demos

Static, no-auth browser demonstrations for Akhilesh Tandur's eleven portfolio projects.
Each demo identifies whether it is a measured benchmark replay, actual offline-code output,
or a browser simulation. The original repository and supporting implementation/validation
files are linked from each demo.

- pgflight: 20 recorded local Compose trials from docs/benchmarks/local-compose.json.
- Signal: VAST fixtures and metadata/profile logic reconstructed from src/Main.java and tests/debugger.spec.js. signal-demo.mp4 is copied unchanged from public/demo.mp4.
- Hermetic Agent Evaluation: examples/ticket.json with in-memory ticket state and receipt/retry simulation.
- Agent Trajectory Tracer: default baseline and regression from examples/send_demo.py; browser comparison follows trajectory/compare.py.
- Publisher Monetization: original generate, aggregate, forecast, auction and simulate functions run in Python on 42 days x 500 synthetic requests (21,000). The UI explores computed held-out auction curves and forecast outputs. No database deployment.
- Ad Ranking Feature Store: original sample generator and build_features functions run in memory; output writing to Parquet was bypassed, so results are actual computed feature rows, not a distributed Spark run.
- Live Market Anomaly Detection: original score_anomalies function run against a bounded 260-row excerpt of archived repository raw trades, converted to the cleaned schema. No live feed.
- Distributed Performance Monitor: compiled C++17 agent and actual Python collector ran locally; eight samples are selected from the real HTTP collector snapshot. Only anonymous metric values are retained. Buffering/disconnect controls are simulated.
- Real-Time Ad Event Pipeline: deterministic demonstration events and tumbling-window aggregation based on jobs/flink_ctr_job.py and src/common/events.py. No Kafka, Flink or Delta Lake runtime.
- OmniMind: actual deduplicated repository document fixture. Keyword matching is a browser illustration, not embedding retrieval or LLM generation.
- Monetization Analytics Warehouse: original generator run with 90 users, 7 days and seed 20260824. Python implements the user/day fact join from source SQL; browser implements selected reporting formulas. Full-sample gross revenue reconciled with source transactions. No dbt/Snowflake runtime.

The page requires JavaScript only and runs on GitHub Pages. No API keys, paid hosting, external ML calls, or private data.
