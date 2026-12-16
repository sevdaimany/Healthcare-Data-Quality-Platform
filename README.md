# Healthcare Data Quality & Analytics Platform

An end-to-end analytics pipeline on **Snowflake** for hospital data (admissions, treatments, insurance claims). Files land in **Google Cloud Storage**, pass through a **Snowpark data-quality gatekeeper**, are loaded into a Bronze layer, and are then cleaned and enriched by **dbt** into a Silver layer, following the Medallion architecture. Infrastructure is provisioned with **Terraform**.

> **Status:** Bronze ingestion and Silver models are implemented. The Gold layer (star schema for BI) and orchestration are planned.

## Architecture

```
 CSV files ──► GCS bucket ──► Snowpark Gatekeeper ──► RAW (Bronze) ──► dbt ──► STAGING (Silver) ──► MARTS (Gold, planned)
              incoming/        12 quality checks        loaded rows      incremental     dedup, typing,        star schema
                               │                        + lineage        merge models    business rules,
                               ├─ PASS ──► processed/                                    DQ flags
                               └─ FAIL ──► quarantine/ + email alert + audit logs
```

| Layer | Snowflake schema | Contents |
|---|---|---|
| Bronze | `RAW` | Validated raw data with lineage columns (`file_name`, `upload_dttm`, `load_dttm`) and reference seeds |
| Silver | `STAGING` | Deduplicated, typed, decoded and quality-flagged tables |
| Gold | `MARTS` | Star schema for BI (planned) |
| History | `SNAPSHOTS` | SCD2 history (planned) |
| Monitoring | `AUDIT` | File processing log, per-check metrics, pipeline errors, alert recipients |

## Key features

### Gatekeeper (Snowpark, `snowpark/gatekeeper.py`)
Every incoming CSV is inspected **before** it reaches the warehouse:
- **12 checks in 3 tiers**
  - `GATE`: file not empty, column count, required columns present (failure stops inspection immediately)
  - `THRESHOLD`: row count, null percentage (max 5%), numeric types, primary key uniqueness, valid categories (failure quarantines the file)
  - `ADVISORY`: fully duplicated rows, dates in allowed range (warning only)
- **Pass**: the file is loaded into RAW with lineage columns, then archived to `processed/`.
- **Fail**: the file is moved to `quarantine/`, an alert email is sent, and the run is flagged as failed.
- **Full audit trail**: one row per file in `FILE_PROCESSING_LOG`, one row per check in `DQ_METRICS_LOG`.
- Supports three feeds out of the box: `patient_admissions`, `treatment_records`, `insurance_claims`. Each feed is described by a small config dictionary.
- Key-pair authentication to Snowflake.

### Silver layer (dbt, `models/silver/`)
Incremental models using the `merge` strategy:
- **`stg_admissions`**: latest-row deduplication, multi-format date parsing, decoded admission types, per-patient visit sequence, **30-day readmission** computation, validity flag and `dq_status`.
- **`stg_treatments`**: deduplication, **cost z-score** and **P99 outlier flag** per procedure, treatment sequence per admission.
- **`stg_claims`**: status decoding, days to settle, approval ratio, unapproved amount, `dq_status`.
- dbt tests: `unique`, `not_null`, `accepted_values` on keys and categorical fields.

### Infrastructure (`terraform/`, `snowflake_setup/`)
- GCS bucket with uniform access and enforced public-access prevention.
- Snowflake GCS storage integration restricted to the `incoming/`, `processed/` and `quarantine/` prefixes, with a least-privilege custom IAM role.
- Ordered SQL scripts for the warehouse, schemas, role and grants, file formats and stages, raw tables, audit tables, email integration and public key.

## Tech stack

Snowflake · Snowpark (Python) · dbt-core / dbt-snowflake · Terraform · Google Cloud Storage · SQL · Python 3.13 · uv

## Repository structure

```
├── analyses/            # ad-hoc check queries (gatekeeper, silver, checkpoints)
├── data/                # sample CSVs, including deliberately malformed "_bad" files
├── macros/              # custom schema naming
├── models/
│   ├── _sources.yml     # Bronze sources
│   └── silver/          # staging models + tests
├── seeds/               # doctors, hospitals, insurers reference data
├── snowflake_setup/     # 01–07 ordered SQL setup scripts
├── snowpark/            # gatekeeper.py
├── src/                 # Python package
├── terraform/           # GCS bucket, storage integration, IAM
├── gen_keys_rsa.py      # generates the key pair for Snowflake auth
└── dbt_project.yml
```

## Getting started

**Prerequisites:** Snowflake account, GCP project, Terraform, [uv](https://docs.astral.sh/uv/), Python 3.13.

1. **Install dependencies**
   ```bash
   uv sync
   ```
2. **Generate the Snowflake key pair**
   ```bash
   uv run python gen_keys_rsa.py
   ```
   Then register the public key with `snowflake_setup/07_public_key.sql`.
3. **Provision the cloud storage and storage integration**
   ```bash
   cd terraform
   terraform init
   terraform apply
   ```
4. **Set up Snowflake** by running the scripts in `snowflake_setup/` in order (`01` to `07`).
5. **Configure the environment** with a `.env` file:
   ```
   SNOWFLAKE_ACCOUNT=...
   SNOWFLAKE_USER=...
   SNOWFLAKE_PRIVATE_KEY_PATH=...
   ```
   and a dbt `profiles.yml` for the `healthcare_analytics` profile.
6. **Load reference data and run the gatekeeper**
   ```bash
   uv run dbt deps
   uv run dbt seed
   # upload CSVs from data/ to the incoming/ prefix of the bucket, then:
   uv run python snowpark/gatekeeper.py
   ```
7. **Build and test the Silver layer**
   ```bash
   uv run dbt run
   uv run dbt test
   ```

Try the `*_bad.csv` files in `data/` to see the quarantine flow and the email alert in action.

## Roadmap

- [ ] Gold layer: dimensions and facts (admissions, treatments, claims)
- [ ] SCD2 snapshots for reference data
- [ ] Airflow DAG orchestrating gatekeeper → dbt
- [ ] BI dashboard on top of the marts
