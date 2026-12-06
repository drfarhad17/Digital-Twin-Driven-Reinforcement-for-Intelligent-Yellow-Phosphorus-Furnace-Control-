# IAC Python research modules
Offline research reconstruction, not original experimental source code. No hardware interfaces.

Install: `pip install -r requirements.txt`
Run Digital Twin: `python digital_twin.py historical.csv --out results`
CSV columns: timestamp,temperature,pressure,power,feed,ratio,emissions,health,action_temperature,action_feed,action_ratio,action_power. One row per minute. Supply actual historical data. The Digital Twin uses the earlier 30-step window/min-max implementation; partition-local interpolation is offline and may use future observations within a partition.

Files:
- configuration.py: experiment settings for reference (not automatically applied to all modules).
- digital_twin.py: preprocessing, training, reward, prediction metrics and uncertainty coverage.
- sac_networks.py: actor and critic architectures.
- sac_training.py: replay buffer and SAC gradient updates; requires external simulation loop.
- explainable_ai.py: SHAP policy attribution for a trained CPU actor.
- predictive_maintenance.py: random forest RUL baseline; requires cycle_id, RUL and user-supplied features.
- evaluation_metrics.py: violation/intervention rates and confidence intervals.
- visualization.py: comparative plots from repeated-run data.

Not implemented: full simulator, Safe-SAC projection, backup control, synchronization recalibration, complete baseline and ablation experiments, proposed maintenance model. No experimental results are included. Syntax checked only; not validated against original data. Do not use for industrial control.
