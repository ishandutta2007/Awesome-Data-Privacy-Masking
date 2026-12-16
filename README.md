# Awesome-Data-Privacy-Masking

## Top Data Privacy & Masking Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Static & Dynamic Data Masking, Database Subsetting, Synthetic Data Generation, Format-Preserving Tokenization & PII Redaction*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Data Privacy & Masking**. These tools de-identify, redact, tokenize, subset, and synthesize sensitive Personal Identifiable Information (PII), Protected Health Information (PHI), and payment card data (PCI) across production databases, analytical warehouses, AI/LLM pipelines, and non-production QA/staging environments while preserving referential integrity and statistical utility.



**Examples** include Oracle Data Masking and Subsetting, Delphix (Perforce), Informatica Persistent Data Masking, Tonic.ai, Gretel.ai, Protegrity, Imperva Data Masking, Skyflow, Privacera, and BigID (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for database anonymization & subsetting (`PostgreSQL Anonymizer`, `Greenmask`, `Anonimatron`, `Neosync`), synthetic data generation & differential privacy (`SDV — Synthetic Data Vault`, `ARX Data Anonymization`, `YData Synthetic`, `OpenDP`), real-time PII detection & LLM redaction (`Microsoft Presidio`, `LLM Guard`, `Piicatcher`), and dynamic column masking & tokenization (`Apache Ranger`, `OpenBao`) — ideal for privacy engineers, DBAs, QA platform teams, and AI builders creating sovereign de-identification pipelines.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Pricing | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| --- | --- | --- | --- | --- |
| **[Oracle Data Masking and Subsetting](https://oracle.com)** | Enterprise database security pack automating sensitive column discovery, irreversible format-preserving masking, and referentially consistent database subsetting for Oracle and heterogeneous stores. | Starts at $230 per Named User Plus (NUP) or $11,500 per processor (plus 22% annual support); included in select OCI database tiers. | No standalone on-prem free tier; free hands-on evaluation via Oracle LiveLabs workshops and Oracle Cloud Free Tier / Data Safe trial. | ~$67.36B annual revenue (Oracle Corp) |
| **[Imperva Data Security Fabric (Data Masking)](https://imperva.com)** | Database activity monitoring and data masking platform discovering sensitive records and obfuscating unauthorized queries across on-premises and cloud databases. | Enterprise quote-based (scales by database volume and deployment; ~26% avg negotiated discount off list). | 30-day free trial for select cloud security modules; free standalone Imperva Classifier & Snapshot assessment tools. | ~$26B annual revenue / ~$59B market cap (Thales Group, parent) |
| **[Informatica Persistent & Dynamic Data Masking](https://informatica.com)** | Enterprise data privacy suite combining automated PII discovery, rule-based persistent masking for non-prod clones, and real-time dynamic masking for production queries. | Consumption-based via IPUs; AWS Marketplace baseline starts at ~$131,760/year (120 IPU/month tier). | 14-day free trial for select IDMC cloud modules; $0 Cloud Data Loader tier for basic ingestion; PoC via sales for masking. | ~$1.64B annual revenue / ~$7.5B–$8B market cap |
| **[BigID](https://bigid.com)** | AI-augmented data intelligence platform specializing in automated PII/PHI discovery, classification, data minimization, and privacy compliance workflows. | Starts at ~$25,000/year for smaller implementations; $75,000–$100,000+/year for multi-cloud enterprise deployments. | No self-serve free trial; offers customized demos, PoCs, and risk assessments via sales. | $100M+ ARR / $1B+ valuation |
| **[Delphix (by Perforce)](https://delphix.com)** | Automated DevOps data virtualization and static data masking platform delivering compliant, referentially intact masked database copies for staging, QA, and AI model training. | Custom enterprise quote based on database volume and modules (test data management, masking, virtualization). | No self-serve free trial; offers sales-coordinated PoCs and evaluation environments. | ~$476M acquisition valuation (acquired by Perforce in 2024) |
| **[Gretel.ai](https://gretel.ai)** | Cloud synthetic data and privacy engineering API enabling teams to transform, anonymize, and synthesize tabular, time-series, and natural-language datasets with differential privacy guarantees. | Free Developer tier; Team tier starts at ~$295/month base + credit-based usage; custom Enterprise plans. | Free-forever Developer tier with up to 2 concurrent jobs and 1-hour runtime limit per job. | $320M–$350M+ valuation (acquired by NVIDIA in 2025) / ~$14M–$15M ARR |
| **[Skyflow](https://skyflow.com)** | Zero-trust Data Privacy Vault API isolating, tokenizing, and governing sensitive PII, PCI, and PHI records with polymorphic encryption and masked data views. | Custom enterprise quote; average contract value (ACV) ~$195,000/year. | No permanent public free tier; offers guided trials/evaluations for engineering teams via sales. | ~$100M–$250M+ valuation / ~$25M+ est. ARR |
| **[Protegrity](https://protegrity.com)** | Enterprise data-centric security platform providing vaultless tokenization, format-preserving encryption (FPE), and fine-grained dynamic masking across cloud warehouses and mainframes. | Custom enterprise quote based on users, data throughput, regions, and modules. | No traditional self-serve free trial; offers Protegrity AI Developer Edition, API Playgrounds, and sales-led PoCs. | ~$50M–$100M est. annual revenue |
| **[Privacera](https://privacera.com)** | Enterprise data governance and privacy platform (built on Apache Ranger) enforcing unified dynamic column masking, row-level filtering, and encryption across multi-cloud lakes. | Custom enterprise quote based on data scale and number of integrated cloud services. | Offers a free trial for businesses evaluating cloud data governance and discovery (contact sales for duration/limits). | ~$22M–$38.5M est. annual revenue ($67M+ total funding) |
| **[Tonic.ai](https://tonic.ai)** | Developer-first data de-identification and synthetic data platform generating realistic, referentially intact staging databases and unstructured text redaction (`Tonic Textual`) for testing and LLMs. | Tonic Fabricate: $0 Free tier, ~$29/month Plus tier; Enterprise Structural/Textual contracts ~$18,000–$180,000+/year. | Free-forever Fabricate tier with ~$10/month in usage credits; guided PoCs for Enterprise Structural. | ~$16M–$18M est. ARR ($45M total funding) |



## Open-Source GitHub Projects



- **[PostgreSQL Anonymizer (`postgresql_anonymizer`)](https://gitlab.com)**  

  Native PostgreSQL extension offering declarative SQL masking rules (`MASKED WITH`), dynamic masking for restricted roles, static in-place anonymization, and anonymous `pg_dump` exports.



- **[Greenmask](https://github.com)**  

  Modern open-source PostgreSQL database anonymization, subsetting, and synthetic data replacement utility written in Go with deterministic consistency across foreign keys.



- **[Neosync](https://github.com)**  

  Open-source developer-first data anonymization and synthetic data orchestration platform (open-source Tonic.ai alternative) for syncing safe, referentially intact data across Postgres, MySQL, and S3.



- **[Microsoft Presidio](https://github.com)**  

  Leading open-source context-aware PII detection and anonymization SDK identifying, redacting, hashing, or masking sensitive entities across structured tables, free text, and images.



- **[SDV (Synthetic Data Vault)](https://github.com)**  

  Comprehensive open-source Python ecosystem for generating statistically faithful, privacy-safe synthetic single-table, multi-table relational, and time-series datasets.



- **[ARX Data Anonymization Tool](https://github.com)**  

  Full-featured open-source software for anonymizing sensitive personal datasets using formal mathematical privacy models including *k*-anonymity, *l*-diversity, *t*-closeness, and differential privacy.



- **[Apache Ranger](https://github.com)**  

  Industry-standard open-source data security framework providing tag-based access control, row-level filtering, and dynamic column masking (`Redact`, `Hash`, `Partial Mask`) across lakehouses.



- **[LLM Guard (Protect AI)](https://github.com)**  

  Open-source security toolkit for LLM pipelines featuring real-time PII/secret detection, vault-backed deanonymization, and prompt-injection protection before prompts reach external models.



- **[Anonimatron](https://github.com)**  

  Cross-platform open-source database anonymizer written in Java supporting deterministic synonym replacement and GDPR-compliant test-data generation across PostgreSQL, MySQL, and Oracle.



- **[YData Synthetic](https://github.com)**  

  Open-source Python library utilizing generative deep-learning architectures (CTGAN, TimeGAN) to synthesize high-utility tabular and time-series data without exposing real PII.



- **[OpenBao](https://github.com)** & **[HashiCorp Vault Transit Engine](https://github.com)**  

  Open-source secrets management and encryption-as-a-service engines supporting convergent encryption, key rotation, and cryptographic tokenization for sensitive fields.



- **[OpenDP](https://github.com)**  

  Open-source suite of vetted differential privacy algorithms built by Harvard researchers for releasing aggregate statistics from sensitive datasets with mathematical privacy guarantees.



- **[Piicatcher (Tokern)](https://github.com)**  

  Open-source sensitive data discovery scanner inspecting relational databases and cloud warehouses to identify and catalog PII/PHI columns automatically before masking.



- **[Fides (Ethyca)](https://github.com)**  

  Open-source privacy engineering platform enabling developers to declare privacy taxonomies as code and automate GDPR/CCPA/DPDP Right-to-Erasure, consent, and data masking pipelines.



- **[Stirling-PDF](https://github.com)**  

  Self-hosted web application offering automated regex/manual redaction, metadata stripping, and sanitization for sensitive financial, legal, and medical PDF documents.



- **[Faker](https://github.com)** & **[Mimesis](https://github.com)**  

  Fast, locale-aware open-source Python synthetic data generators producing realistic fake names, addresses, phone numbers, and tax IDs for custom ETL masking scripts.



- **[Condenser / pg_sample](https://github.com)**  

  Lightweight open-source PostgreSQL database subsetting utility extracting small, referentially intact slices of production databases for fast local development and CI testing.



### Additional Strong Open-Source Options



- **[Trino](https://github.com)** with OPA or Apache Ranger plugins for centralized SQL query-time column masking and row filtering across federated data sources.

- **[DataHub](https://github.com)** and **[OpenMetadata](https://github.com)** for propagating PII classification tags that trigger automated downstream masking rules.

- **[pgcrypto (PostgreSQL)](https://github.com)** for native database-level symmetric/asymmetric encryption, keyed HMAC hashing, and cryptographic digests.

- **[Gitleaks](https://github.com)** and **[TruffleHog](https://github.com)** for scanning data dumps, logs, and notebooks to ensure zero unmasked credentials or API tokens leak.

- Many community **dbt PII Tagging & Dynamic Masking Macros** automatically applying column-level masking policies across Snowflake, BigQuery, Databricks, and PostgreSQL views.
