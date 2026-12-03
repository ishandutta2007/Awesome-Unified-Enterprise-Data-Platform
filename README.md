# Awesome-Unified-Enterprise-Data-Platform

# Top Unified Enterprise Data Platform Tools Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Enterprise Lakehouses, Unified Data Foundations, Federated Query Engines, Data Integration & Governance*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Unified Enterprise Data Platforms**. These platforms consolidate data ingestion, storage, lakehouse table formats, distributed SQL/AI compute, metadata catalogs, and enterprise governance into a single cohesive architecture.

**Examples** include Palantir Unified Data Foundation (Foundry), Databricks Lakehouse, Snowflake, Microsoft Fabric, Google BigQuery, Informatica IDMC, Cloudera, Teradata, Dremio, and Starburst (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for open lakehouse table formats, distributed query engines, unified data catalogs, ETL/ELT orchestration, and open-source data platforms — ideal for data architects, platform engineers, and enterprises building composable, vendor-neutral data foundations.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Palantir Foundry (Unified Data Foundation)](https://palantir.com)**  
  Enterprise data operating system integrating siloed data sources into a semantic Ontology for analytics, operational workflows, and AI applications.

- **[Databricks Data Intelligence Platform](https://databricks.com)**  
  Unified lakehouse platform combining data engineering, SQL warehousing, streaming, governance (Unity Catalog), and generative AI on open formats.

- **[Snowflake AI Data Cloud](https://snowflake.com)**  
  Cloud-native enterprise data platform offering elastic SQL warehousing, data lakes, cross-cloud data sharing, and integrated AI/ML workloads.

- **[Microsoft Fabric](https://microsoft.com)**  
  All-in-one SaaS analytics solution uniting OneLake storage, data engineering, data factory, real-time intelligence, and Power BI.

- **[Google BigQuery](https://google.com)**  
  Serverless, multi-cloud enterprise data warehouse and lakehouse engine with built-in BI, geospatial analytics, and Vertex AI integration.

- **[Informatica Intelligent Data Management Cloud (IDMC)](https://informatica.com)**  
  AI-powered enterprise cloud platform for data integration, API management, data quality, master data management (MDM), and governance.

- **[Cloudera Data Platform (CDP)](https://cloudera.com)**  
  Hybrid and multi-cloud enterprise data platform providing end-to-end data engineering, warehousing, streaming, and operational databases.

- **[Teradata VantageCloud](https://teradata.com)**  
  Connected multi-cloud data platform built for enterprise-scale analytics, complex SQL workloads, and ClearScape AI/ML deployment.

- **[Dremio](https://dremio.com)**  
  Unified lakehouse platform powered by Apache Iceberg and Apache Arrow delivering sub-second SQL queries and self-service semantic layers.

- **[Starburst](https://starburst.io)**  
  Enterprise data lakehouse and federated query platform built on Trino enabling analytics across distributed cloud and on-premise data sources.


## Open-Source GitHub Projects

- **[Apache Iceberg](https://github.com)**  
  Open table format for huge analytic datasets bringing ACID transactions, schema evolution, partition evolution, and time travel to data lakes.

- **[Delta Lake](https://github.com)**  
  Open-source storage framework that enables building a Lakehouse architecture with ACID transactions and scalable metadata handling over object storage.

- **[Apache Hudi](https://github.com)**  
  Open-source data lake platform supporting upserts, incremental processing, streaming ingestion, and transactional table management at scale.

- **[Trino](https://github.com)**  
  Fast distributed SQL query engine designed to query large, federated datasets across object stores, relational databases, and NoSQL systems.

- **[Apache Doris](https://github.com)**  
  High-performance, real-time analytical database and lakehouse query engine capable of unified federation across Iceberg, Hive, and Paimon.

- **[StarRocks](https://github.com)**  
  Next-generation Linux Foundation sub-second MPP analytical database and open lakehouse engine with vectorized execution and materialized views.

- **[Apache Spark](https://github.com)**  
  Unified multi-language analytics engine for large-scale batch data engineering, SQL processing, real-time streaming, and distributed machine learning.

- **[Apache Flink](https://github.com)**  
  Stateful computation framework for unified batch and low-latency stream processing across enterprise data pipelines and lakehouses.

- **[DuckDB](https://github.com)**  
  High-performance in-process analytical database widely used as a lightweight engine for querying Parquet, Iceberg, and Delta Lake datasets.

- **[Unity Catalog (Open Source)](https://github.com)**  
  Open-source, multi-modal catalog providing unified governance, RBAC, and interoperability across tables, files, functions, and AI models.

- **[Apache Polaris](https://github.com)**  
  Open-source catalog implementation for Apache Iceberg offering centralized cross-engine governance, credential vending, and role-based access control.

- **[Apache Gravitino](https://github.com)**  
  High-performance, geo-distributed federated metadata lake managing relational tables, unstructured filesets, and unified security policies.

- **[Project Nessie](https://github.com)**  
  Git-like transactional catalog for Apache Iceberg data lakes enabling branching, tagging, and multi-table atomic commits.

- **[OpenMetadata](https://github.com)**  
  Unified open-source metadata platform for end-to-end data discovery, column-level lineage, data quality profiling, and governance.

- **[DataHub](https://github.com)**  
  Extensible metadata and data governance platform enabling real-time lineage tracking, schema registry sync, and compliance workflows.

- **[Airbyte](https://github.com)**  
  Open-source data integration platform with hundreds of connectors for replicating databases, APIs, and files into data warehouses and lakehouses.

- **[Apache NiFi](https://github.com)**  
  Enterprise dataflow automation and routing system providing real-time ingestion, transformation, and data provenance tracking across hybrid environments.

- **[Apache Airflow](https://github.com)**  
  Industry-standard open-source platform for programmatically authoring, scheduling, and monitoring complex enterprise data pipelines.

- **[Dagster](https://github.com)**  
  Asset-centric cloud-native data orchestrator featuring built-in data lineage, software-defined assets, and declarative pipeline testing.

- **[dbt Core](https://github.com)**  
  Open-source analytics engineering framework enabling modular SQL transformations, automated testing, and documentation inside data platforms.

### Additional Strong Open-Source Options

- **[Apache Superset](https://github.com)** for enterprise-ready open-source business intelligence and interactive visual data exploration.
- **[MinIO](https://github.com)** for high-performance, S3-compatible on-premise or multi-cloud lakehouse object storage.
- **[Apache Kafka](https://github.com)** for distributed event streaming and forming the real-time backbone of unified enterprise data platforms.
- **[Apache Paimon](https://github.com)** for unified streaming and batch lakehouse storage built natively for Apache Flink and Spark.
- **[Cube](https://github.com)** for building a universal open-source semantic layer and metrics API over enterprise data warehouses.

**Frameworks for building custom systems**: Combine **MinIO** (object storage), **Apache Iceberg** (open table format), **Apache Polaris** or **Unity Catalog OSS** (unified governance), **Airbyte + Dagster + dbt Core** (ingestion & transformation), and **Trino** or **StarRocks** (distributed SQL compute) for a complete open-source Unified Enterprise Data Platform.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Enterprise data platforms must comply with organizational data residency, privacy, and regulatory requirements (GDPR, HIPAA, SOC 2, ISO 27001, etc.).
- Self-hosted open-source lakehouse stacks require careful architecture around IAM policies, encryption, compaction jobs, and backup strategies.

---

**Made for enterprise data architects, data engineers, analytics leaders, and platform teams.**  
Let's make unified enterprise data platforms more open, composable, and interoperable.
