# Ontology

Version 0.1 · 2026-12-20

This lightweight domain model defines how records connect. It is a project convention, with no formal inference engine yet.

| Entity | Meaning | Key fields |
|---|---|---|
| Provider | Organization offering a model or service | id, name, country |
| Model family | Related model lineage | id, name, provider_id |
| Model | Specific version or artifact | id, family_id, model_id, release_date |
| Endpoint | Deployment serving a model | id, model_id, operator_id, deployment |
| Workflow | Task with inputs, outputs and constraints | id, name, workstream_ids |
| Benchmark | Versioned evaluation design | id, workflow_id, dataset_id, metrics |
| Dataset | Versioned evaluation inputs and references | id, version, license |
| Run | One execution of a benchmark | id, benchmark_id, endpoint_id, timestamp |
| Observation | Evidence-backed claim | id, subject_id, source, observed_at |

## Relationships

- A provider releases model families and models.
- A model belongs to a family and may derive from another model.
- An endpoint serves a model and has an operator.
- A workflow is evaluated by benchmarks.
- A benchmark uses datasets and metrics.
- A run executes a benchmark against an endpoint and produces measurements.
- An observation describes an entity and cites evidence.

Use stable local IDs for records. Preserve exact provider model IDs separately. Unknown values remain null or explicitly unknown. Record provenance and observation dates for mutable facts.
