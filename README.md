<p align="center">
  <img src="assets/banner.svg" alt="Awesome Unified Enterprise Data Platform Banner" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome-Unified-Enterprise-Data-Platform

## 🌐 Top Unified Enterprise Data Platform Tools Ecosystem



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



## 📊 Sector Overview & Market Dynamics

The global Enterprise Data Platform / Enterprise Data Management market is valued at **$135.9B–$162.2B in 2026** (up from ~$122B–$142.5B in 2025), growing at a **10%–13.8% CAGR** driven by enterprise AI readiness, real-time analytics, and cloud/lakehouse modernization. The sector is **moderately concentrated at the core**—dominated by hyperscalers (Microsoft, Google, AWS) and platform leaders (Palantir, Databricks, Snowflake)—while remaining **fragmented at the functional long-tail** across specialized ETL, governance, and observability tools, driving active M&A consolidation (e.g., Salesforce acquiring Informatica, SAP acquiring Dremio).

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Starting Pricing | Free Tier / Trial | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Microsoft Fabric](https://microsoft.com)** | All-in-one SaaS analytics solution uniting OneLake storage, data engineering, data factory, real-time intelligence, and Power BI. | **$0.18/CU-hr** (F2 SKU: ~$262.80/mo 24/7; pausable) | **60-day free trial** (F4/F64 capacity, up to 1 TB OneLake storage) | **~$3T+ market cap** (Microsoft parent) |
| **[Google BigQuery](https://google.com)** | Serverless, multi-cloud enterprise data warehouse and lakehouse engine with built-in BI, geospatial analytics, and Vertex AI integration. | **$6.25/TiB** queried; **$0.02/GiB-mo** active storage | **Forever-free tier**: **1 TiB/mo** queries + **10 GiB/mo** storage | **~$2T+ market cap** (Alphabet parent) |
| **[Palantir Foundry](https://palantir.com)** | Enterprise data operating system integrating siloed data sources into a semantic Ontology for analytics, operational workflows, and AI applications. | **~$1M+/yr** custom enterprise contracts (no public list tier) | **Free developer tier** (`build.palantir.com`) + **AIP Bootcamps** (multi-day guided PoC) | **~$390B–$440B market cap** (~$7.2B–$8.5B 2026E rev) |
| **[Databricks Data Intelligence Platform](https://databricks.com)** | Unified lakehouse platform combining data engineering, SQL warehousing, streaming, governance (Unity Catalog), and generative AI on open formats. | **$0.15/DBU** (Jobs Classic); **$0.22/DBU** (SQL Classic) + cloud VMs | **14-day free trial** (~$400 trial credits; cloud VM costs separate) | **~$190B–$232B valuation** ($7B+ revenue run-rate) |
| **[Snowflake AI Data Cloud](https://snowflake.com)** | Cloud-native enterprise data platform offering elastic SQL warehousing, data lakes, cross-cloud data sharing, and integrated AI/ML workloads. | **$2.00/credit** (Standard Edition) + storage per TB/mo | **30-day free trial** with **$400 in free credits** (no card required) | **~$100B–$116B market cap** (~$4.68B FY26 rev) |
| **[Informatica IDMC](https://informatica.com)** | AI-powered enterprise cloud platform for data integration, API management, data quality, master data management (MDM), and governance. | **~$91.50/IPU-mo** (AWS Marketplace: $131,760/yr for 120 IPUs/mo) | **Cloud Data Integration Free** (limited rows/20 GB mappings) + Free Data Loader | **~$8B acquisition** by Salesforce (~$1.75B–$1.8B rev) |
| **[Cloudera Data Platform (CDP)](https://cloudera.com)** | Hybrid and multi-cloud enterprise data platform providing end-to-end data engineering, warehousing, streaming, and operational databases. | **$0.04/CCU-hr** (Data Hub); **$0.07/CCU-hr** (Data Engineering/DW) | **Sales-led PoC credits** via AWS/Azure/GCP marketplaces (no self-serve trial) | **~$5.3B valuation** (KKR/CD&R; ~$1B TTM rev) |
| **[Teradata VantageCloud](https://teradata.com)** | Connected multi-cloud data platform built for enterprise-scale analytics, complex SQL workloads, and ClearScape AI/ML deployment. | **~$4,800/mo** (VantageCloud Lake, 1-yr commit) + $23/TB-mo storage | **ClearScape Analytics Experience** (free self-service sandbox with sample data) | **~$3.4B–$3.6B market cap** (~$1.67B TTM rev) |
| **[Starburst](https://starburst.io)** | Enterprise data lakehouse and federated query platform built on Trino enabling analytics across distributed cloud and on-premise data sources. | **$0.50/credit** (Pro); **$0.75/credit** (Enterprise) | **30-day Enterprise trial** ($500 credits) + **Forever-free** (up to 3 clusters) | **~$3.4B valuation** ($100M+ ARR) |
| **[Dremio](https://dremio.com)** | Unified lakehouse platform powered by Apache Iceberg and Apache Arrow delivering sub-second SQL queries and self-service semantic layers. | **$0.20/DCU** (Pay-As-You-Go) | **Forever-free Standard Cloud** (up to 10 users, Small/XSmall engines) + **$400/30-day trial** | **~$2B peak valuation** (acquired by SAP in 2026; ~$41.5M–$66M ARR) |





## 🛠️ Open-Source GitHub Projects

- **[Apache Superset](https://github.com/apache/superset)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/superset?style=social&color=white)](https://github.com/apache/superset/stargazers)  
  Enterprise-ready open-source business intelligence and interactive visual data exploration platform.

- **[MinIO](https://github.com/minio/minio)** [![GitHub Repo stars](https://img.shields.io/github/stars/minio/minio?style=social&color=white)](https://github.com/minio/minio/stargazers)  
  High-performance, S3-compatible on-premise or multi-cloud lakehouse object storage.

- **[ClickHouse](https://github.com/ClickHouse/ClickHouse)** [![GitHub Repo stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers)  
  Column-oriented DBMS and real-time analytical engine built for blazing-fast OLAP queries at petabyte scale.

- **[Apache Airflow](https://github.com/apache/airflow)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/airflow?style=social&color=white)](https://github.com/apache/airflow/stargazers)  
  Industry-standard open-source platform for programmatically authoring, scheduling, and monitoring complex enterprise data pipelines.

- **[Apache Spark](https://github.com/apache/spark)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/spark?style=social&color=white)](https://github.com/apache/spark/stargazers)  
  Unified multi-language analytics engine for large-scale batch data engineering, SQL processing, real-time streaming, and distributed machine learning.

- **[DuckDB](https://github.com/duckdb/duckdb)** [![GitHub Repo stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers)  
  High-performance in-process analytical database widely used as a lightweight engine for querying Parquet, Iceberg, and Delta Lake datasets.

- **[Apache Kafka](https://github.com/apache/kafka)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/kafka?style=social&color=white)](https://github.com/apache/kafka/stargazers)  
  Distributed event streaming platform forming the real-time backbone of unified enterprise data platforms.

- **[Apache Flink](https://github.com/apache/flink)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/flink?style=social&color=white)](https://github.com/apache/flink/stargazers)  
  Stateful computation framework for unified batch and low-latency stream processing across enterprise data pipelines and lakehouses.

- **[Prefect](https://github.com/PrefectHQ/prefect)** [![GitHub Repo stars](https://img.shields.io/github/stars/PrefectHQ/prefect?style=social&color=white)](https://github.com/PrefectHQ/prefect/stargazers)  
  Modern Python-native workflow orchestration platform for building, observing, and recovering resilient data pipelines.

- **[Airbyte](https://github.com/airbytehq/airbyte)** [![GitHub Repo stars](https://img.shields.io/github/stars/airbytehq/airbyte?style=social&color=white)](https://github.com/airbytehq/airbyte/stargazers)  
  Open-source data integration platform with hundreds of connectors for replicating databases, APIs, and files into data warehouses and lakehouses.

- **[Cube](https://github.com/cube-js/cube)** [![GitHub Repo stars](https://img.shields.io/github/stars/cube-js/cube?style=social&color=white)](https://github.com/cube-js/cube/stargazers)  
  Universal open-source semantic layer and metrics API over enterprise data warehouses and lakehouses.

- **[Apache Arrow](https://github.com/apache/arrow)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/arrow?style=social&color=white)](https://github.com/apache/arrow/stargazers)  
  Cross-language development platform for in-memory columnar data, zero-copy reads, and high-speed data interchange.

- **[Dagster](https://github.com/dagster-io/dagster)** [![GitHub Repo stars](https://img.shields.io/github/stars/dagster-io/dagster?style=social&color=white)](https://github.com/dagster-io/dagster/stargazers)  
  Asset-centric cloud-native data orchestrator featuring built-in data lineage, software-defined assets, and declarative pipeline testing.

- **[Apache Doris](https://github.com/apache/doris)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/doris?style=social&color=white)](https://github.com/apache/doris/stargazers)  
  High-performance, real-time analytical database and lakehouse query engine capable of unified federation across Iceberg, Hive, and Paimon.

- **[OpenMetadata](https://github.com/open-metadata/OpenMetadata)** [![GitHub Repo stars](https://img.shields.io/github/stars/open-metadata/OpenMetadata?style=social&color=white)](https://github.com/open-metadata/OpenMetadata/stargazers)  
  Unified open-source metadata platform for end-to-end data discovery, column-level lineage, data quality profiling, and governance.

- **[dbt Core](https://github.com/dbt-labs/dbt-core)** [![GitHub Repo stars](https://img.shields.io/github/stars/dbt-labs/dbt-core?style=social&color=white)](https://github.com/dbt-labs/dbt-core/stargazers)  
  Open-source analytics engineering framework enabling modular SQL transformations, automated testing, and documentation inside data platforms.

- **[Trino](https://github.com/trinodb/trino)** [![GitHub Repo stars](https://img.shields.io/github/stars/trinodb/trino?style=social&color=white)](https://github.com/trinodb/trino/stargazers)  
  Fast distributed SQL query engine designed to query large, federated datasets across object stores, relational databases, and NoSQL systems.

- **[DataHub](https://github.com/datahub-project/datahub)** [![GitHub Repo stars](https://img.shields.io/github/stars/datahub-project/datahub?style=social&color=white)](https://github.com/datahub-project/datahub/stargazers)  
  Extensible metadata and data governance platform enabling real-time lineage tracking, schema registry sync, and compliance workflows.

- **[StarRocks](https://github.com/StarRocks/starrocks)** [![GitHub Repo stars](https://img.shields.io/github/stars/StarRocks/starrocks?style=social&color=white)](https://github.com/StarRocks/starrocks/stargazers)  
  Next-generation Linux Foundation sub-second MPP analytical database and open lakehouse engine with vectorized execution and materialized views.

- **[Great Expectations](https://github.com/great-expectations/great_expectations)** [![GitHub Repo stars](https://img.shields.io/github/stars/great-expectations/great_expectations?style=social&color=white)](https://github.com/great-expectations/great_expectations/stargazers)  
  Shared, open standard for data quality testing, documentation, and profiling across enterprise data pipelines.

- **[Apache Iceberg](https://github.com/apache/iceberg)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/iceberg?style=social&color=white)](https://github.com/apache/iceberg/stargazers)  
  Open table format for huge analytic datasets bringing ACID transactions, schema evolution, partition evolution, and time travel to data lakes.

- **[Delta Lake](https://github.com/delta-io/delta)** [![GitHub Repo stars](https://img.shields.io/github/stars/delta-io/delta?style=social&color=white)](https://github.com/delta-io/delta/stargazers)  
  Open-source storage framework that enables building a Lakehouse architecture with ACID transactions and scalable metadata handling over object storage.

- **[Apache Hudi](https://github.com/apache/hudi)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/hudi?style=social&color=white)](https://github.com/apache/hudi/stargazers)  
  Open-source data lake platform supporting upserts, incremental processing, streaming ingestion, and transactional table management at scale.

- **[Apache NiFi](https://github.com/apache/nifi)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/nifi?style=social&color=white)](https://github.com/apache/nifi/stargazers)  
  Enterprise dataflow automation and routing system providing real-time ingestion, transformation, and data provenance tracking across hybrid environments.

- **[Apache Pinot](https://github.com/apache/pinot)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/pinot?style=social&color=white)](https://github.com/apache/pinot/stargazers)  
  Realtime distributed OLAP datastore designed to answer OLAP queries with low latency on streaming and batch data.

- **[lakeFS](https://github.com/treeverse/lakeFS)** [![GitHub Repo stars](https://img.shields.io/github/stars/treeverse/lakeFS?style=social&color=white)](https://github.com/treeverse/lakeFS/stargazers)  
  Git-like data version control for object storage and data lakes enabling isolated branches, atomic commits, and rollbacks.

- **[Unity Catalog (Open Source)](https://github.com/unitycatalog/unitycatalog)** [![GitHub Repo stars](https://img.shields.io/github/stars/unitycatalog/unitycatalog?style=social&color=white)](https://github.com/unitycatalog/unitycatalog/stargazers)  
  Open-source, multi-modal catalog providing unified governance, RBAC, and interoperability across tables, files, functions, and AI models.

- **[Apache Paimon](https://github.com/apache/paimon)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/paimon?style=social&color=white)](https://github.com/apache/paimon/stargazers)  
  Unified streaming and batch lakehouse storage built natively for Apache Flink and Spark.

- **[Apache Gravitino](https://github.com/apache/gravitino)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/gravitino?style=social&color=white)](https://github.com/apache/gravitino/stargazers)  
  High-performance, geo-distributed federated metadata lake managing relational tables, unstructured filesets, and unified security policies.

- **[Apache Polaris](https://github.com/apache/polaris)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/polaris?style=social&color=white)](https://github.com/apache/polaris/stargazers)  
  Open-source catalog implementation for Apache Iceberg offering centralized cross-engine governance, credential vending, and role-based access control.

- **[Project Nessie](https://github.com/projectnessie/nessie)** [![GitHub Repo stars](https://img.shields.io/github/stars/projectnessie/nessie?style=social&color=white)](https://github.com/projectnessie/nessie/stargazers)  
  Git-like transactional catalog for Apache Iceberg data lakes enabling branching, tagging, and multi-table atomic commits.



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



## ⭐ Star History
[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Unified-Enterprise-Data-Platform&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Unified-Enterprise-Data-Platform&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Unified-Enterprise-Data-Platform&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Unified-Enterprise-Data-Platform&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome-Unified-Enterprise-Data-Platform**! 🙏 If you found this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your data engineering and architecture peers
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)** to support ongoing maintenance!

---

**Made for enterprise data architects, data engineers, analytics leaders, and platform teams.**  
Let's make unified enterprise data platforms more open, composable, and interoperable.
